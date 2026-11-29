# I/O board: my notes

V102-IO1-0, Rev 000. Changes along the way: a jumper for divide-by-12 or 13 on the baud clock, a jumper to take the baud clock from the bus or the local oscillator, a connector for the top board, and the MTX keyboard reset brought onto the bus as `KBDRST`.

This is the main I/O board, and it works with every CPU board. It adds a serial port (USB or DB9), a CTC, a PIO with a PS/2 keyboard on port A, an output latch, and the strobes for my MTX keyboard. Its ports follow the MTX512 map, so in the MTX machine it provides the MTX's CTC and keyboard ports. It takes 5 V from the stack.

---

## How it works

| Item | What I used |
|---|---|
| Serial | Z80 SIO/0, channel B: USB (FT232RL) or DB9, picked with a jumper |
| Timers | Z80 CTC: channel 0 = VDP interrupt, 1 and 3 on a header, 2 = baud clock |
| Parallel | Z80 PIO: port A = PS/2 keyboard, port B = user port |
| Latch | 74HC574 "port C" at `07h` |
| Keyboard | PS/2 (receive only) and the MTX keyboard strobes |
| Baud clock | 24 MHz ÷ 13 = 1.846 MHz, by a 74LS193, into CTC channel 2 |
| Glue | GAL16V8 for the I/O decode |

### Serial
Only channel B is used. Its transmit goes to the USB chip and the DB9 at the same time, and jumper SW1 picks where it receives from: B–C for USB, B–A for DB9. There's no flow control.

The USB side is the same FT232RL arrangement as on the programmer. USB doesn't power the board; the FTDI chip is held in reset when the cable's out.

The DB9 is logic level (0/5 V, inverted), not true RS-232. It works with my PC's serial port, but see the issues.

### Baud clock
A 74LS193 counts the 24 MHz oscillator down by 13, giving 1.846 MHz into CTC channel 2. Channel 2's output clocks the SIO. With the SIO at ×16:

| CTC constant | Baud | | CTC constant | Baud |
|---|---|---|---|---|
| 1 | 115 385 | | 12 | 9 615 |
| 2 | 57 692 | | 24 | 4 808 |
| 3 | 38 462 | | 48 | 2 404 |
| 6 | 19 231 | | 96 | 1 202 |

All within 0.2 % of the standard rates. The ROM sets up 9600 baud with a constant of 12.

JP1 exists because different logic families of the '193 count differently with `/BO` wired to `/LOAD`: one gives the preset, another the preset plus one. The jumper lets me fit either and still get ÷13. If serial ever fails after changing the chip, the first check is the frequency on the CTC's pin 21. JP2 can take the bus `4M` line instead, but that tops out at 19 200 baud.

### CTC
Channels are at `08h`–`0Bh`. The VDP interrupt drives channel 0's trigger, as on a real MTX: set channel 0 to counter mode, constant 1, interrupt on, and each video frame becomes a CTC interrupt with its own vector. Channels 1 and 3 and output 1 go to J8.

### Interrupt chain
This board heads the chain: CTC, then SIO, then PIO, then out on `IEO1` to the CPU board's own CTC and PIO. Only one board can be at the head.

### PS/2 keyboard
The hardware turns each PS/2 frame into a byte, so the CPU never bit-bangs it. The keyboard clock shifts the data into two 74HC595s. A diode and RC timer notice about 100 µs after the last clock that the frame has ended, latch the byte onto PIO port A, and strobe the PIO about 1 µs later. Port A then reads the scan code directly, and the PIO interrupts. The board can't send to the keyboard, so there are no LED or reset commands.

### MTX keyboard
J6 carries the data bus and three decoded strobes for the MTX keyboard, a 10 × 8 matrix: `OUT (05h)` drives, `IN (05h)` and `IN (06h)` read. It was also meant for an LCD, but that didn't work out, so in practice it's the keyboard connector. `KBDRST` carries the keyboard's reset key to the CPU board.

### Port C
A write-only 8-bit latch at `07h`, out to J9.

---

## I/O map

| Port | Read | Write | Device |
|---|---|---|---|
| `05h` | MTX keyboard sense | MTX keyboard drive | J6 |
| `06h` | MTX keyboard sense (high bits) | — | J6 |
| `07h` | — | Port C latch | J9 |
| `08h`–`0Bh` | CTC 0–3 | CTC 0–3 | CTC |
| `0Ch`–`0Fh` | SIO A/B data, A/B control | same | SIO |
| `10h`–`13h` | PIO A/B data, A/B control | same | PIO |

Decode uses A0–A7 only. No overlap with the Z80 board's CTC (`18h`) and PIO (`20h`).

---

## Connectors

### Stack bus
Every group passes through. This board uses ADDR (A0–A7), DATA, CTRL, and from SPEC: +5 V in, `VDPINT` to the CTC, `IEO1` out, `4M` to JP2 and `KBDRST` to J6. PROG, MTX and AUX only pass through.

| Connector | Pins |
|---|---|
| J5, PS/2 (1×6) | 1 DATA, 2 n/c, 3 GND, 4 +5 V, 5 CLK, 6 n/c |
| J6, MTX keyboard (2×7) | 1 GND, 2 IN6, 3 OUT5, 4 IN5, 5–12 D0/D7/D1/D6/D2/D5/D3/D4, 13 KBDRST, 14 +5 V |
| J7, PIO port B (2×9) | 2 /BSTB, 4–18 PB0–PB7, odd pins GND |
| J8, Timer (1×4) | 1 GND, 2 TRG1, 3 TRG3, 4 TO1 |
| J9, Port C (2×8) | 2–16 Q0–Q7, odd pins GND |
| J12, DB9 female | 2 data out, 3 data in, 5 and shell GND |

| Jumper | Setting | Effect |
|---|---|---|
| SW1 | B–C / B–A | Receive from USB / DB9 |
| JP2 | 1–2 / 2–3 | Baud clock from the 24 MHz can / the bus `4M` |
| JP1 | open or 1–2 / 2–3 | ÷13 / ÷12 |

---

## PLD

```
!PORTCOUT = ADDR:7       & !IORQB & !WRB ;   /* OUT 07h */
!CTCB     = ADDR:[8..B]  & !IORQB ;          /* CTC 08-0B */
!PIOB     = ADDR:[10..13]& !IORQB ;          /* PIO 10-13 */
!SIOB     = ADDR:[C..F]  & !IORQB ;          /* SIO 0C-0F */
!IN5      = ADDR:5       & !IORQB & !RDB ;   /* IN  05h */
!IN6      = ADDR:6       & !IORQB & !RDB ;   /* IN  06h */
!OUT5     = ADDR:5       & !IORQB & !WRB ;   /* OUT 05h */
```

Every pin is used. The Zilog chips handle `/RD` and `/M1` themselves, so their selects only need the address and `/IORQ`.

---

## Issues

1. **The DB9 isn't real RS-232.** There's no level shifter. It works with my PC, but a real RS-232 input swings beyond what the 74LVC2G14 is rated for. Next time a MAX3232; at least a series resistor and clamp, and a "TTL level" label.
2. **Floating inputs.** The SIO receive line with no jumper on SW1, the PIO's `/BSTB`, the PS/2 lines with no keyboard plugged in (noise can latch junk scan codes and interrupts), and the '193's A input with JP1 open. They all want pull-ups, and JP1 should be bridged 1–2.
3. **No PS/2 pull-ups.** My keyboard doesn't need them, but keyboards that rely on the host's pull-ups would.
4. **Serial depends on the bus clock.** The CTC can only count 1.846 MHz if the bus clock is above about 3.7 MHz. A slower CPU clock would stop the serial port.
5. **The baud clock is more complicated than it needs to be.** A 1.8432 MHz oscillator would give exact standard rates and remove the 24 MHz can, the '193 and both jumpers. The LS193 is also close to its limit at 24 MHz.
6. **Too little decoupling.** Five 1 µF caps for eleven ICs and a 24 MHz oscillator.
7. **SIO channel A is wasted.** It could be a second serial port, and RTS/CTS would allow flow control at 115 200.
8. **The data bus goes down the keyboard cable unbuffered.** A 74HCT245 would isolate it. J6 can be renamed from "MTX/LCD" to "MTX KBD".
9. **Port C has no reset**, so its outputs are random until the first write.
10. **Small stuff.** The Timer header pinout differs from the Z80 board's. The head-of-chain position is hard-wired. The upload script finds the programmer by "Z80" in the FTDI serial number, so this board's FT232 mustn't have "Z80" in its serial.

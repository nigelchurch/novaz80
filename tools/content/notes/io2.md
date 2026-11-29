# LCD board: my notes

V102-IO2-0, Rev 000.

A simple front panel for the stack: an 82C55 PPI with ports A and B on an edge connector, eight push buttons on port C, and a 20 × 4 character LCD driven straight from the bus. The LCD covers most of the board, so it's always the top of the stack. It uses no interrupts and needs only `IORQ`, `RD` and `WR`, so it works with any CPU board. It takes 5 V from the stack.

It fits alongside the main I/O board; their ports don't overlap.

---

## How it works

| Item | What I used |
|---|---|
| Parallel I/O | 82C55A: ports A and B to J5, port C reads the buttons |
| Display | 20 × 4 LCD (HD44780-type), 8-bit, `RS` = A0, `R/W` = `WR`, `E` from the PLD |
| Buttons | Eight, to 5 V with 10 k pull-downs: pressed reads 1 |
| Glue | GAL16V8 for the decode; one Schmitt inverter for the 82C55 reset |
| Ports | `24h`–`27h` 82C55, `30h`–`31h` LCD |

### 82C55
Port A is `24h`, B `25h`, C `26h` and control `27h`. Reset sets everything to inputs. Port C is wired to the buttons, so ports A and B can only use mode 0. I set it up with `89h`: A and B out, C in.

### LCD
A0 picks the register and `WR` picks the direction:

| Port | Read | Write |
|---|---|---|
| `30h` | busy flag (bit 7) and address | instruction |
| `31h` | data | data |

`E` is high for as long as `IORQ` is low, about 600 ns at 4 MHz, well over the 230 ns the LCD needs. I poll the busy flag rather than using fixed delays. Line start addresses on a 20 × 4: `00h`, `40h`, `14h`, `54h`.

Start-up: `38h` three times with the data sheet's delays, then `38h`, `0Ch`, `01h`, `06h`. The LCD has no reset line, so I initialise it after every reset. The backlight is always on, and the contrast trimmer is at the top edge so I can reach it with the board assembled.

### Buttons
Each button connects its port C line to 5 V. `IN A,(26h)` reads all eight, SW0 in bit 0. There's no hardware debounce, so I debounce in software.

---

## I/O map

| Port | Read | Write |
|---|---|---|
| `24h` | port A | port A |
| `25h` | port B | port B |
| `26h` | buttons (pressed = 1) | — (keep it as inputs) |
| `27h` | — | mode word |
| `30h` | LCD busy and address | LCD instruction |
| `31h` | LCD data | LCD data |

From the 6502 these are `7F24`–`7F27` and `7F30`–`7F31`.

---

## Connectors

Every stack group passes through. The board uses A0–A7, the data bus, `IORQ`, `RD`, `WR`, the reset and 5 V.

| Connector | Pins |
|---|---|
| J5, ports A and B (2×16, right-angle) | odd pins 1–15 PA0–PA7, 17–31 PB0–PB7; even pins GND |
| M1, LCD | standard 16-pin HD44780 header |

The GAL and the 82C55 sit under the LCD, so the LCD has to come off to reprogram the GAL.

---

## PLD

```
LCD      = ADDR:[30..31] & !IORQB ;   /* E, active high */
!8255CS  = ADDR:[24..27] & !IORQB ;   /* /CS, active low */
```

Seven pins are spare.

---

## Issues

1. **The LCD can answer an interrupt acknowledge.** `E` isn't qualified by `RD`, `WR` or `M1`. In a Z80 machine with interrupts, if the acknowledge happens while the PC's low byte is `30h` or `31h`, the LCD drives the bus on top of the interrupt vector. With a 50 Hz video interrupt that's every few seconds, and in IM 2 it means a jump to a random address. The MTX machine is the most exposed. There are spare PLD pins, so the fix is two wires: only enable `E` when `RD` or `WR` is low.
2. **LCD write timing on the Z80.** R/W comes from `WR`, which changes at the same moment as `IORQ`, so there's almost no set-up or hold around `E`. Most LCDs put up with it. Using A1 for R/W would fix it properly (ports `30h`–`33h`). On the 6502 the timing is fine.
3. **The buttons go to 5 V.** Some makes of 82C55 have bus-hold on the port pins that can beat a 10 k pull-down, so a released button could read as pressed. And if port C were ever set as an output, pressing a button would short it. Next time: buttons to ground with pull-ups, or a series resistor each.
4. **Port C is used up by the buttons**, which loses the 82C55's handshake modes and its interrupt. Buttons on port B would keep them.
5. **The backlight is always on**, with no resistor on this board; it relies on the module's own. It wants a resistor footprint and a transistor so software can turn it off.
6. **The LCD hides the GAL.** It should move out from under the display.
7. **Decoupling.** Five 1 µF caps is enough here, but the 82C55 and GAL should get 100 nF each.

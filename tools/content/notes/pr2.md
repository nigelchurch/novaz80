# Three-pad programmer: my notes

V102-PR2-0, Rev 000.

This was the first in-circuit programmer: the slow one. It does the same job as the fast programmer, writing the CPU board's ROM through the stack bus, with two big differences:

1. **Three pads side by side.** It's a long 310 × 111 mm board with three NOVAZ80 footprints (pads A, B and C) wired in parallel. So it's also a three-wide backplane: boards on different pads share one bus, and each pad can carry its own stack. That's how I lay the machine out flat to get a probe on it.
2. **Slow bus drive.** The ATmega8 reaches the bus through three PCF8574 I²C port expanders, so every bus access is an I²C transaction. A full ROM takes minutes. That's what pushed me to build the fast one.

It also works with the older v101 boards, which used a slightly different connector arrangement.

---

## How it works

| Item | What I used |
|---|---|
| MCU | ATmega8, 16 MHz |
| USB | FT232RL, the same arrangement as on the fast programmer |
| Image buffer | 23LC512 SPI SRAM, usually (some builds have a 23LC1024) |
| Bus drive | Three PCF8574s: data at `0x24`, high address at `0x26`, low address at `0x27` |
| ROM control lines | Driven directly from the MCU |
| Largest image | 32 K |
| Power | 5 V from the bus only |

The PC side is identical: the same batch file, the same `uploadROM.py` and the same serial protocol, so swapping programmers makes no difference to the PC.

### The sequence
1. At start-up it watches `RESX` for 2 seconds. If another programmer is already resetting the target, this one switches itself off and stays off the bus.
2. It receives the image into SRAM until it sees `XXX`, and echoes every tenth byte.
3. On `v` it takes the bus with `BUSRQ`, and writes the ROM one byte at a time, waiting for each byte to finish writing before the next.
4. It reads every byte back, reports pass or fail, lets go of the bus and resets the target.

### Why it's slow
Each byte written costs about six I²C transactions, plus the EEPROM's own write time. Page mode can't work here: the EEPROM needs each byte of a page within 150 µs of the last, and the I²C bus can't feed it that fast. So it's byte mode, and a full 32 K ROM takes several minutes. Moving the bus onto the ATmega64A's own pins on the fast programmer made page mode possible.

### The PCF8574 outputs
They're quasi-bidirectional: a `0` is a strong pull-down, but a `1` is only a weak pull-up of around 100 µA. Fine for the CMOS chips on the Z80 and 6502 boards, which also have data pull-ups to help.

### Lights
The same codes as the fast programmer, plus both off meaning it has switched itself off because another programmer is present.

### Power
5 V comes from the CPU board through the bus; there's no regulator on this card. The barrel jack doesn't power this board directly. It feeds the bus `PWR` line, which is the CPU board's power input, so it's another way to power the whole machine.

---

## Connectors

Each pad is a standard NOVAZ80 footprint, and all three are wired together.

| Corner | Two parallel rows | Third row at 90° |
|---|---|---|
| Top-left | ADDR (A0–A7), ADDR2 (A15…A8) | ADDR again |
| Top-right | SPEC, PROG | SPEC again |
| Bottom-left | DATA, AUX | DATA again |
| Bottom-right | CTRL, MTX | CTRL again |

Each pad also has a 1×15 "ICPP" header: 1 GND, 2 PWR, 3–10 A8–A15, 11 BUSRQ, 12 ROMWEX, 13 ROMCSX, 14 RESX, 15 ROMOEX.

The two parallel rows are the v102 connection. The 90° rows plus the ICPP header are the v101 connection.

Fuses: LF 0xBF, HF 0xC4, LB 0xCF.

---

## Issues

1. **Untested on the MTX board.** The MTX board has data pull-downs, which would hold the expanders' weak `1`s near 0.5 V. I use the fast programmer for the MTX.
2. **The firmware build has to match the SRAM fitted.** Most of mine have a 23LC512, and the build is set for that. A board with a 23LC1024 needs the other build.
3. **Two programmers means two "Z80" ports.** With both programmers plugged into USB, the upload script finds two and stops. Only connect one, or give this one's FT232 a different serial.
4. **A write timeout leaves the bus held.** The firmware exits without releasing the bus, so the target stays stopped until a power cycle.
5. **The I²C clock.** `Wire.setClock(400000)` comes before `Wire.begin()`, which probably resets it to 100 kHz. That's the PCF8574's limit anyway.
6. **The control lines stay driven after release.** Harmless on their own, but a second programmer would fight them.
7. **12 V gets to more places.** `PWR` is on every pad's PROG and ICPP headers, and on ICPP it sits right next to A8. One pin out on a plug puts 12 V on an address line.
8. **ICSP powers the whole stack.** Pin 5 is wired straight to 5 V with no jumper.
9. **Brown-out at 2.7 V with a 16 MHz clock**, same as the fast programmer, and the same `XXX` end-marker and data-protection points.
10. **Small stuff.** A 16-bit `millis()` variable breaks the start-up check after 65 seconds of uptime. The 1 k I²C pull-ups are stronger than the PCF8574 is rated for. There's no decoupling cap right at the MCU.

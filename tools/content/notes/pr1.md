# Fast programmer: my notes

V102-PR1-2, Rev 002. Changes in this revision: an ATmega64A that drives the address and data lines directly, JTAG and a power jack so it can be used as a dev board, and corrected ISP connections.

This card writes the CPU board's ROM in place, from the PC, through the stack bus. It works with the Z80, 6502 and MTX boards, because it only uses the generic programming lines (`BUSRQ`, `ROMCSX`, `ROMWEX`, `ROMOEX`, `RESX`) and each CPU board's PLD decides what they mean.

---

## How it works

1. On the PC, a batch file assembles the source with vasm, then `uploadROM.py` sends the binary over USB.
2. The ATmega64A stores it in a 64 K SPI SRAM and echoes every tenth byte back so the PC can check the transfer.
3. When the PC replies `v`, the programmer pulls `BUSRQ` to take the bus off the CPU, and drives A0–A15, D0–D7 and the ROM control lines itself. It writes the EEPROM 64 bytes at a time.
4. It reads the whole ROM back against the SRAM, reports pass or fail, lets go of the bus and resets the target so the new code runs.

Page mode is what makes it fast: a full 32 K ROM takes about 15 seconds instead of minutes.

| Part | What it does |
|---|---|
| ATmega64A, 16 MHz | the controller; enough pins to drive the bus directly |
| FT232RL | USB to serial |
| 23LC512 | 64 K SPI SRAM holding the image |
| AMS1117-5.0 | 5 V from the barrel jack, for using it on its own |

### USB
The FT232 runs from the board's 5 V, not from USB, and is held in reset when the cable's unplugged. USB doesn't power the card; it gets 5 V from the stack, J12 or the jack. The upload script finds the programmer by "Z80" in the FT232's serial number, which I set with FT_Prog.

SW1 switches the DTR auto-reset. I leave it off for ROM uploads, and switch it on only to update the programmer's own firmware through its bootloader.

### Lights

| Red | Blue | What's happening |
|---|---|---|
| slow flash | off | waiting for the PC |
| off | slow flash | receiving |
| fast | fast | echo check |
| slow | slow | burning the ROM |
| 4 flashes | off | verify failed |
| off | solid | success |
| 6 flashes | off | reset, or a write timed out |

You can see this sequence in the upload video on the story page.

### The PC side
The batch file assembles with `vasmz80_oldstyle` (or `vasm6502_oldstyle` for the 6502), makes a hex dump and a listing, then runs the upload. The binary always goes in from ROM address 0, so the program's `ORG` has to match where the CPU board maps ROM address 0: `0000` on the Z80, `8000` on the 6502.

### Serial protocol (57600 8N1)

| Direction | Bytes | Meaning |
|---|---|---|
| PC → programmer | the binary, then `XXX` | image and end marker |
| programmer → PC | every 10th byte | transfer echo |
| PC → programmer | `v` / `b` | echo good / bad |
| programmer → PC | `u` … `U` | burn progress / done |
| programmer → PC | `g` … then `p` / `f` | verify progress, pass / fail |
| programmer → PC | `T` | write timeout |

---

## Connectors

The bus sockets are doubled in each corner so the programmer can sit anywhere in the stack.

| Group | Pins 1 to 8 | On this board |
|---|---|---|
| ADDR | A0 … A7 | MCU port A |
| ADDR2 | A15 … A8 | MCU port C |
| DATA | D0 … D7 | MCU port D |
| PROG | n/c, ROM7, BUSRQ, ROMWEX, ROMCSX, RESX, ROMOEX, PWR | the programming lines |
| SPEC | GND, +5V, … | power only |
| CTRL, MTX | | pass through |
| AUX | pins 3–5 | the SPI bus |

| Header | Use |
|---|---|
| J6 ICSP (2×3) | AVR programming; pinout mirrored from the standard |
| J8 JTAG (2×5) | AVR debug; not the standard Atmel pinout |
| J5 ICPP (1×15) | upper address and programming lines for a cabled target |
| J12 (2×3) | 5 V and ground |

Fuses: LF 0xBF, HF 0x0E, LB 0xFF.

---

## Issues

1. **The end marker can turn up in real data.** Reception stops at any three `X` bytes in a row, so a binary containing "XXX" would be cut short. Usually the echo check catches it, but a length prefix would be safer.
2. **No bus acknowledge.** The programmer waits a fixed 200 ms and assumes it has the bus. It drives the lines with no series resistors, so if the CPU hadn't let go they'd fight.
3. **USB and ISP share two pins.** Unplug USB while programming the ATmega over ISP. Series resistors would make it tolerant.
4. **Non-standard ICSP and JTAG pinouts.** They need labelling, or adapters.
5. **Brown-out at 2.7 V with a 16 MHz clock.** The chip is only rated for 16 MHz above 4.5 V, so 4.0 V would be the safer setting.
6. **Two supplies on one rail** if the jack and the stack both supply 5 V.
7. **EEPROM software data protection isn't handled.** A chip with it turned on would just time out.
8. **Upload speed on the PC side.** The script sends one byte per write and redraws the progress bar each time. Sending in chunks would be quicker.

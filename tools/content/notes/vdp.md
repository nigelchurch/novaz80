# Video and sound board: my notes

V102-VDP-1, Rev 001. The change in this revision was moving the PLD's off-board pins to the standard positions.

This board gives the stack a picture and sound, using the same chips as the Memotech MTX:

- a TMS9929A (PAL, 50 Hz) or TMS9918A (NTSC, 60 Hz) video chip, with 16 K of static RAM standing in for the eight 4116 DRAMs it was designed for,
- an SN76489 sound chip,
- four RCA sockets,
- the 4 MHz oscillator that drives the bus `4M` line (the MTX board's CPU clock),
- the `OUT0` strobe that loads the MTX board's page register.

Its ports follow the MTX512 map. The video interrupt goes out on `VDPINT` to the I/O board's CTC channel 0. It takes 5 V from the stack.

---

## How it works

| Item | What I used |
|---|---|
| Video | TMS9929A or TMS9918A, 10.7386 MHz crystal |
| VRAM | One 62256 SRAM (16 K used) behind three 74HC574 latches |
| Sound | SN76489, 4 MHz clock |
| Glue | GAL16V8 for the I/O decode, 74HC14 for the VRAM strobes |
| Clock out | 4 MHz can to the bus `4M` line and the sound chip |

### Static RAM instead of DRAM
The video chip expects 4116 DRAM: an address split into row and column on AD0–AD7 with RAS and CAS strobes, a separate read bus, and write data put back on AD0–AD7 late in the cycle. I emulate that with latches and one SRAM:

- **Row latch** (IC3) catches the row address as RAS falls.
- **Column latch** (IC4) catches the column address as CAS falls, plus a delay.
- **Write latch** (IC2) catches the write data and drives it onto the SRAM.
- The SRAM's `/CS` is CAS, `/WE` is R/W and `/OE` is R/W inverted.

The hard part was timing. A 4116 latches its column address a little after CAS falls, and the video chip's timing is built around that. An edge-triggered latch has no such delay, so I added one: CAS goes through three Schmitt inverters on the 74HC14 before it clocks the column latch. That puts the edge where the column address is valid. The delay depends on the exact 74HC14 fitted, so after changing that chip I check the edge on the scope again.

Software must set the 4/16K bit (R1 bit 7) or VRAM aliases. Only 16 K of the 32 K SRAM is used.

### Video outputs
The socket takes either chip, and I've built boards both ways. Three pins change meaning with the chip:

| Socket | TMS9929A | TMS9918A |
|---|---|---|
| J3 "Y" | Y (luma and sync) | composite colour video |
| J2 "R-Y" | R-Y | CPU clock out (not video) |
| J4 "B-Y" | B-Y | external video in (held low) |

I don't have a component display, so I always take the picture from J3. With the 9918A that's colour composite. With the 9929A it's a monochrome picture on a composite monitor. The chip also sets the frame rate (50 Hz on the 9929A, 60 Hz on the 9918A); original MTX software expects 50.

### Sound
`OUT (06h)` latches the byte, then `IN (03h)` fires the strobe. The SN76489 is self-timed: its READY line holds the write going through a diode, and lets go after about 8 µs. So I leave at least 8 µs between `IN (03h)` and the next `OUT (06h)`. The audio goes out through a 100 nF capacitor to J1.

The SN76489 has no reset pin, so it powers up making noise until software silences it.

---

## I/O map

| Port | Read | Write | Device |
|---|---|---|---|
| `00h` | — | `OUT0` pulse | MTX page register |
| `01h` | VRAM data | VRAM data | Video |
| `02h` | Status | Register / address | Video |
| `03h` | Sound strobe | — | Sound |
| `06h` | — | Sound data | Sound latch |

Full 8-bit decode. The I/O board reads `06h` (keyboard) and this board only writes it, so they don't clash.

---

## Connectors

Every stack group passes through. This board drives `VDPINT`, `4M` and `OUT0` on the SPEC group and takes 5 V from it.

| Socket | Signal |
|---|---|
| J1 AUDIO | SN76489 through 100 nF |
| J3 Y | the picture (see the table above) |
| J2 R-Y, J4 B-Y | depend on the chip |

---

## PLD

```
 OUT6  = ADDR:6 & !IORQB & !WRB ;                               /* OUT 06h */
!IN3   = ADDR:3 & !IORQB & !RDB ;                               /* IN  03h */
!VDPRD = ADDR:2 & !IORQB & !RDB  #  ADDR:1 & !IORQB & !RDB ;    /* IN  01h/02h */
!VDPWR = ADDR:2 & !IORQB & !WRB  #  ADDR:1 & !IORQB & !WRB ;    /* OUT 01h/02h */
 OUT0  = ADDR:0 & !IORQB & !WRB ;                               /* OUT 00h */
```

Every select needs `RD` or `WR`, so an interrupt acknowledge can't trigger any of them.

---

## Issues

1. **74HC inputs on NMOS outputs.** The latches and the 74HC14 take their inputs straight from the video chip, whose guaranteed high is 2.4 V; HC wants about 3.5 V. It works, but they should be 74HCT parts.
2. **Sound strobe through ordinary diodes.** The 1N4148 drop leaves `/CE` at about 0.7–1.1 V, right at the SN76489's limit. Schottky diodes would give some margin.
3. **VRAM timing margins.** For a moment at the start of each CAS cycle the SRAM sees the old column address, and at the start of each write the SRAM and the write latch overlap briefly. It works, but I want a scope capture before changing anything.
4. **The audio coupling cap is too small.** 100 nF into a 10 k input cuts everything below about 160 Hz. It wants 1–10 µF and a load resistor.
5. **The video outputs aren't buffered** or matched to 75 Ω. With the 9929A the only usable picture is monochrome; a PAL encoder would give colour at 50 Hz.
6. **Floating bus while the programmer works.** The programmer's ROM addresses like `01h`, `02h` and `06h` can look like I/O cycles here, writing junk into the video chip or the sound chip.
7. **The sound chip powers up noisy.** A mute during reset would help.
8. **Too little decoupling.** Five 1 µF caps for nine ICs, a 4 MHz can and a 10.7 MHz crystal.
9. **The stack clock lives on this board.** The MTX board, and the Z80 board when set to take `4M`, depend on it, and this one can drives the whole stack. It should be buffered, or the CPU clock should live on the CPU board.
10. **Silkscreen.** It says "8kB static VRAM" (it's 16 K) and "VDP sync trimmers" (they're fixed capacitors).

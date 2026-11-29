# MTX board: my notes

V102-MTX-2, Rev 001. The latest change gives the PLD control of the ROM's A13, so the spare third 8 K block in the main ROM (A | B | n | C) can be used.

This is the CPU board that turns the stack into a Memotech MTX512. It's a Z80 with the MTX's paged memory and nothing else: no I/O, no oscillator. Everything at I/O addresses comes from the other boards:

| It needs | From |
|---|---|
| The CPU clock | the video board's 4 MHz oscillator |
| `OUT0`, to load the page register | the video board's PLD |
| Video and sound | the video board |
| CTC (with the VDP interrupt), keyboard, serial | the I/O board |

So the MTX machine needs both the I/O and video boards; without the video board there's no clock. Like the other CPU boards, this one powers the stack.

---

## How it works

| Item | What I used |
|---|---|
| CPU | Z80 CMOS, clocked from the bus at 4 MHz |
| Main ROM | 28C256 holding four 8 K blocks: A, B, n (spare), C |
| Expansion ROM | ROMx, an optional second 28C256 |
| RAM | Two 62256s: 32 K for the MTX500, another 32 K for the MTX512 |
| Paging | 74AHC273 page register at port `00h`, cleared by reset |
| Glue | ATF20V8B PLD for the memory selects and the ROM's A13/A14 |
| Reset | MAX811, reset button, keyboard reset from the bus; the programmer merged by a NOR gate |
| Power | DC jack (7.5–15 V), push switch, buck module to 5 V |

### Page register
`OUT (00h)` loads the 74AHC273, just like the MTX's own page register. Bits 0–3 are the RAM page, bits 4–6 the ROM page, and bit 7 switches to all-RAM (CP/M) mode. It's write-only, as on the MTX, so software keeps a copy. Its outputs go to the PLD and also out on the MTX bus group for any board that wants to follow the paging. Reset clears it: ROM mode, ROM page 0, RAM page 0.

### Main ROM
The PLD drives the ROM's A13 and A14, so it chooses which 8 K block appears at `2000–3FFF`:

| Chip address | Block | Content | Seen at | When |
|---|---|---|---|---|
| `0000–1FFF` | A | MTX OS | `0000–1FFF` | always (ROM mode) |
| `2000–3FFF` | B | BASIC | `2000–3FFF` | ROM page 0 |
| `4000–5FFF` | n | my own additions | `2000–3FFF` | ROM page 3 |
| `6000–7FFF` | C | ROM page 1 | `2000–3FFF` | ROM page 1 |

Block n is where my extensions live, including the code that lets me send Z80 programs from VS Code straight into the MTX's RAM.

For programming, the PLD lets A13 and A14 follow the bus, so the programmer writes the whole chip as one flat 32 K image in that order. Only the programmer can write the ROM.

### Expansion ROM (ROMx)
An optional second 28C256. It appears at `2000–7FFF` on ROM page 6. Jumper J3 enables it, and J4 and J2 connect its A13 and A14 (fit both for the full 24 K). It must be a 28C256, because the programmer uses page-write mode. Slide switch SW3 ("PROG TARGET") picks which ROM the programmer writes.

### ROM 7
ROM page 7 drives `ROM7` onto PROG pin 2: a chip select for an off-board cartridge ROM.

### RAM
Two 62256s. Without the second one it's an MTX500. `/OE` is tied to ground and `/WE` is the CPU's `/WR`.

### Reset
The MAX811 handles power-up, the reset button and the MTX keyboard's reset key (via `KBDRST`). Two NOR gates merge in the programmer's `RESX`. Reset clears the page register too.

---

## Memory map

### ROM mode (bit 7 = 0)

| Address | RAM page 0 | RAM page 1 | Pages 2+ |
|---|---|---|---|
| `0000–1FFF` | ROM A | ROM A | ROM A |
| `2000–3FFF` | paged ROM | paged ROM | paged ROM |
| `4000–7FFF` | RAM2 (ROMx on ROM page 6) | — | — |
| `8000–BFFF` | RAM | RAM2 | — |
| `C000–FFFF` | RAM, common | same | same |

| ROM page | `2000–3FFF` |
|---|---|
| 0 | B (BASIC) |
| 1 | C |
| 3 | n (my additions) |
| 6 | ROMx (also covers `4000–7FFF`) |
| 7 | off-board cartridge |

### CP/M mode (bit 7 = 1)

| Address | RAM page 0 |
|---|---|
| `0000–7FFF` | RAM2 |
| `8000–FFFF` | RAM |

The data bus has pull-downs, so empty addresses read `00h`.

Programs for B, n and C all run at `2000`, so each is assembled with `ORG 2000h` and placed at its offset in the image.

---

## Connectors

Every stack group passes through. The socket numbers on this board don't follow the other boards' scheme, but the corners are the same.

| Socket | Group | On this board |
|---|---|---|
| JA1, JA3 | ADDR, ADDR2 | CPU drives |
| JA2 | DATA | 4k7 pull-downs |
| JA6 | CTRL | Reset driven; clock comes in from `4M` |
| JA5 | SPEC | This board supplies the +5 V; `4M` is the CPU clock; `OUT0` loads the page register |
| JA7 | PROG | Pin 2 = ROM7 out; BUSRQ, ROM /WE, ROM /OE, ROMCSX, RESX; pin 8 is the raw supply |
| JA8 | MTX | Driven by the page register |
| JA4 | AUX | Passes through |

| Jumper / switch | Setting | Effect |
|---|---|---|
| J3 "EN/DIS" | fitted / open | ROMx enabled / disabled |
| J4 "-A13-", J2 "-A14-" | fitted / open | ROMx A13, A14 from the CPU / grounded |
| SW3 "PROG TARGET" | ROM ABC / ROMx | Which ROM the programmer writes |

---

## PLD

```
ROM6    =  R2 & R1 & !R0 ;

ROMA13  = (!ROMCSX & A13 & !R1)  #  (ROMCSX & A13) ;
ROMA14  = (!ROMCSX & A13 &  R0)  #  (ROMCSX & A14) ;

!ROM    = (ADDRESS:[0000..1fff]              & !CPM & !MREQB)
        # (ADDRESS:[2000..3fff] & ROMNO:0    & !CPM & !MREQB)
        # (ADDRESS:[2000..3fff] & ROMNO:1    & !CPM & !MREQB)
        # (ADDRESS:[2000..3fff] & ROMNO:3    & !CPM & !MREQB)
        # (ROMCSX & SELECT) ;

!ROMX   = (ADDRESS:[2000..7fff] & ROMNO:6    & !CPM & !MREQB)
        # (ROMCSX & !SELECT) ;

!RAM    = (ADDRESS:[8000..BFFF] & PAGENO:0          & !MREQB)
        # (ADDRESS:[C000..FFFF]                     & !MREQB) ;

!RAM2   = (ADDRESS:[4000..7fff] & PAGENO:0 & !ROM6 & !MREQB)
        # (ADDRESS:[8000..bfff] & PAGENO:1 & !CPM  & !MREQB)
        # (ADDRESS:[0000..3fff] & PAGENO:0 &  CPM  & !MREQB) ;

!ROM7   = (ADDRESS:[2000..3fff] & ROMNO:7    & !CPM & !MREQB) ;
```

How it got here: in the first version the PLD also made the reset, ROMx was on page 3, and ROM A had to be copied into the chip twice. The second moved the reset to the NOR gates and added SW3. The current one added `ROMA13`, which freed block n and moved ROMx to page 6.

A page switch takes effect at the next opcode fetch, as on a real MTX, so code that switches ROM pages has to run from ROM A or the common RAM at `C000–FFFF`.

---

## Issues

1. **The ROM drives the bus on writes to ROM space**, and the RAM briefly on every write, because the `/OE` pins are always active. PLD pin 11 is spare, so `/RD` can go there and into the ROM terms, and RAM `/OE` can come from `/RD`.
2. **`ROMCSX` has no pull-down.** With the programmer removed, that PLD input floats. If it ever settled high, the ROM would be selected everywhere and the paging would stop. It needs a resistor to ground, as on the Z80 board.
3. **Programming relies on `/MREQ` staying high** while the programmer holds the bus. If it drifted low, writing ROMx could also write the main ROM, and the RAM would fight the programmer. Adding `!ROMCSX` to every address term fixes it.
4. **CP/M mode with ROM page 6 loses 16 K.** The `ROM6` factor isn't qualified by CP/M mode, so `4000–7FFF` goes empty. `ROM6` should include `!CPM`.
5. **The clock comes from the video board.** No video board, no clock, and that one oscillator drives the whole stack. A local oscillator option, or a buffer, would be better.
6. **74AHC273 input levels.** Its clock comes from a GAL whose guaranteed high is 2.4 V, and an AHC input wants 3.5 V. It works, but it should be a 74AHCT273 or 74HCT273.
7. **Power input.** 12 V on PROG pin 8, no reverse-polarity or fuse protection, and the supply return goes through the power switch. The jack's sleeve should be board ground.
8. **ROMx labels.** The silkscreen still says `2000–3FFF`; it's really `2000–7FFF`. With J2 and J4 open, an image bigger than 8 K wraps onto itself.
9. **`/NMI` and `/WAIT` are tied straight to 5 V**, so they can't even be bodged into use.
10. **Pull-downs here, pull-ups on the Z80 board.** Empty addresses read `00h` here and `FFh` there. I should pick one for all the CPU boards.
11. **No bus buffers**, as on the Z80 board.

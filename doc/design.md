# cf68k specification

colorForth on a 68010 with VERA video. Emulator first, hardware later.

As of 2026-12-24.

## Conventions

- Each item has an ID and makes one checkable statement.
- **shall** marks a requirement. Items without it are facts about parts we
  don't control.
- Status tags:
  - `[decided]` agreed
  - `[provisional]` agreed for now, expected to be revisited
  - `[proposed]` suggested, not yet agreed
  - `[met]` decided and verified in this repository
  - `[fact]` read from a source (schematic, Verilog, code)
  - `[unconfirmed]` believed, not checked
- Addresses are hexadecimal with a `$` prefix. Signal names ending in `#` are
  active low.

## 1. Target

- **TGT-1** `[decided]` The CPU shall be an MC68010.
- **TGT-2** `[decided]` The board shall follow the rosco_m68k revision 2 memory
  map and expansion bus.
- **TGT-3** `[decided]` The video device shall be VERA.
- **TGT-4** `[decided]` VERA shall be the only video device.
- **TGT-5** `[decided]` The system shall run in an emulator with an SDL display
  before any hardware is built.
- **TGT-6** `[decided]` The kernel shall be written in 68K assembly; no 68K C
  compiler shall be required.
- **TGT-7** `[decided]` Source tokens shall keep colorForth's 32-bit format
  (4-bit tag, 28-bit packed name).
- **TGT-8** `[decided]` The keyboard shall be PS/2.
- **TGT-9** `[decided]` The system shall have block storage; it is not
  optional.

## 2. Memory map

- **MAP-1** `[fact]` RAM occupies `$000000`-`$0FFFFF`.
- **MAP-2** `[fact]` ROM occupies `$E00000`-`$EFFFFF`.
- **MAP-3** `[fact]` The I/O region is every address with A23-A20 all set:
  `$F00000`-`$FFFFFF`.
- **MAP-4** `[decided]` Devices in the I/O region shall occupy 64-byte slots,
  selected by `address & $0FFFC0`.
- **MAP-5** `[decided]` VERA shall occupy the slot at `$F80000`.
- **MAP-6** `[fact]` The onboard serial chip is at `$F00001` and up, odd
  addresses.
- **MAP-7** `[decided]` The slot at `$F80040` shall be left free (rosco IDE
  convention).
- **MAP-8** `[decided]` The slot at `$F80060` shall be left free (rosco Xosera
  convention).
- **MAP-9** `[proposed]` The keyboard shall occupy the slot at `$F80080`.

## 3. VERA interface

### Addressing

- **VERA-1** `[decided]` VERA register *n* (0-31) shall be at
  `$F80000 + 2n`.
- **VERA-2** `[decided]` VERA shall respond only at even addresses,
  `$F80000`-`$F8003E`.
- **VERA-3** `[decided]` VERA's data shall be on D8-D15.
- **VERA-4** `[decided]` CPU A1-A5 shall drive VERA A0-A4.
- **VERA-5** `[decided]` All VERA register accesses shall be byte-wide or
  `MOVEP`.

### Registers used

| ID | Address | Register |
| --- | --- | --- |
| **VERA-10** | `$F80000` | Video RAM address, low |
| **VERA-11** | `$F80002` | Video RAM address, middle |
| **VERA-12** | `$F80004` | Video RAM address, high; increment in bits 7-4 |
| **VERA-13** | `$F80006` | Data port 0 |
| **VERA-14** | `$F80008` | Data port 1 |
| **VERA-15** | `$F8000A` | Control |
| **VERA-16** | `$F8000C` | Interrupt enable |
| **VERA-17** | `$F8000E` | Interrupt status |

All `[fact]`, from the register numbers in `video.c` under VERA-1.

### Text

- **VERA-20** `[fact]` A text cell is two bytes of video RAM: glyph, then
  colour.
- **VERA-21** `[fact]` The colour byte holds background in bits 7-4 and
  foreground in bits 3-0.
- **VERA-22** `[fact]` VERA has no built-in font.
- **VERA-23** `[decided]` The kernel shall upload its own font to video RAM
  before displaying text.
- **VERA-24** `[decided]` Every token colour the editor uses shall be
  expressible as a per-cell foreground colour.

### Vertical sync

- **VERA-30** `[fact]` Bit 0 of the status register is set at the start of
  each vertical blank regardless of the interrupt enable register.
- **VERA-31** `[fact]` The bit stays set until a 1 is written to it.
- **VERA-32** `[decided]` The kernel shall detect vertical sync by polling the
  status register.
- **VERA-33** `[decided]` The kernel shall not depend on a VERA interrupt.
- **VERA-34** `[decided]` The kernel shall poll at least once per frame.

## 4. Storage

colorForth keeps its source in blocks on disk and writes them back, so the
system cannot be storage-free.

- **STO-1** `[decided]` The kernel shall read source blocks from storage.
- **STO-2** `[decided]` The kernel shall write changed blocks back to storage.
- **STO-3** `[decided]` The storage medium shall be an SD card.
- **STO-4** `[decided]` The SD card shall be reached through VERA's SPI
  port.
- **STO-5** `[fact]` VERA's SPI registers are 30 and 31, at `$F8003C` and
  `$F8003E` under VERA-1.
- **STO-6** `[fact]` The X16 emulator has an emulation of that SPI port and
  of an SD card behind it (`vera_spi.c`, `sdcard.c`).
- **STO-7** `[fact]` The rosco firmware has a second route, not used here: SPI bit-banged
  through the serial chip's general-purpose pins.
- **STO-8** `[decided]` The emulator shall present an SD card backed by a
  host image file.
- **STO-9** `[decided]` Blocks written by the guest shall persist in that
  image across emulator runs.

## 5. Keyboard

### Keys

- **KEY-1** `[fact]` colorForth uses 27 keys: three for each of eight
  fingers, and three for the right thumb.
- **KEY-2** `[fact]` The 24 finger keys are the four outer columns of each
  hand; the two inner index columns are unused.
- **KEY-3** `[fact]` The original's letter map is `PYFI AOEU QKXD` (left) and
  `GCRL HTNS BMWV` (right), with J and Z on the punctuation map.
- **KEY-4** `[decided]` The kernel shall map keys by physical position, from
  scan codes, through a table.
- **KEY-5** `[decided]` The letter map shall be derived from Colemak-DH.
- **KEY-6** `[decided]` Q and Z shall be on the alternate map, not the letter
  map.
- **KEY-7** `[provisional]` The letter map shall be:

  | Row | Left hand | Right hand |
  | --- | --- | --- |
  | Top | B W F P | L U Y J |
  | Home | A R S T | N E I O |
  | Bottom | V X C D | H M G K |

- **KEY-8** `[decided]` Punctuation shall be on the alternate map.
- **KEY-9** `[decided]` The kernel shall discard key-release codes (`F0` and
  the byte after it).

### PS/2

- **KEY-10** `[unconfirmed]` A byte arrives as 11 bits (start, eight data,
  odd parity, stop), clocked by the keyboard at about 10-17 kHz.
- **KEY-11** `[unconfirmed]` Both lines are open-collector at 5 V.
- **KEY-12** `[unconfirmed]` Keyboards default to scan code set 2: a press is
  one byte, a release is `F0` and that byte, and some keys add an `E0`
  prefix.
- **KEY-13** `[unconfirmed]` A keyboard waits, buffering keystrokes, while the
  host holds the clock low.
- **KEY-14** `[fact]` None of the 27 keys in KEY-1 sends an `E0` prefix.

### Interface

- **KEY-20** `[proposed]` The interface shall be receive-only.
- **KEY-21** `[proposed]` Hardware shall shift in one scan-code byte and set a
  ready flag.
- **KEY-22** `[proposed]` While the flag is set, the interface shall hold the
  PS/2 clock low.
- **KEY-23** `[proposed]` Reading the data register shall return the byte,
  clear the flag and release the clock.
- **KEY-24** `[proposed]` The flag shall be readable as a status bit.
- **KEY-25** `[proposed]` The interface shall raise no interrupt.
- **KEY-26** `[proposed]` The keyboard's slot select shall come from the spare
  pin of the VERA glue chip.
- **KEY-27** `[proposed]` The PS/2 clock shall pass through a Schmitt-trigger
  input.
- **KEY-28** `[proposed]` The kernel shall poll the keyboard more than once
  per frame.

### Emulator

- **KEY-30** `[decided]` The emulator shall translate SDL physical key
  positions to scan code set 2 bytes.
- **KEY-31** `[decided]` The emulator shall present those bytes through the
  same registers as the hardware interface.
- **KEY-32** `[fact]` The X16 emulator's keyboard code produces key numbers
  for the X16's own controller, not PS/2 bytes, so it is not reusable here.

## 6. Emulator

### Base

- **EMU-1** `[met]` The emulator shall be derived from r68k (rosco_m68k
  commit `ec229f9`), in `emu/`.
- **EMU-2** `[met]` The CPU core shall be Musashi set to 68010.
- **EMU-3** `[met]` `make` in `emu/` shall build the emulator and the stock
  ROM with `vasm` and the `m68k-linux-gnu-` binutils.
- **EMU-4** `[met]` A vasm-assembled raw binary shall load at `$40000` and
  run.

### VERA code

- **EMU-10** `[met]` VERA emulation shall be `video.c` and `video.h` from the
  X16 emulator (commit `15ebcbb`).
- **EMU-11** `[met]` Those two files shall be byte-identical to upstream.
- **EMU-12** `[decided]` Everything `video.c` needs from the rest of the X16
  emulator shall be supplied by stand-in headers and a stubs file in this
  repository.
- **EMU-13** `[decided]` The repository shall build without any path outside
  it. *Not met: the test's Makefile reads `X16_SRC`.*
- **EMU-14** `[met]` A test shall drive VERA through register writes alone and
  compare every pixel of each written text cell with the font and palette.
- **EMU-15** `[met]` That test shall fail when the font address is wrong.

### Address decoding

- **EMU-20** `[decided]` Every access shall be tested for the I/O region
  (`(address & $F00000) == $F00000`) before the RAM and ROM lookup.
- **EMU-21** `[decided]` Within the I/O region, the device shall be selected
  by `address & $0FFFC0`.
- **EMU-22** `[decided]` A byte access at an even address in the VERA slot
  shall call `video_read` or `video_write` with register
  `(address - $F80000) / 2`.
- **EMU-23** `[decided]` The even-address test shall be inside the VERA case,
  not in the region test.
- **EMU-24** `[decided]` A word or long access to the VERA slot shall be split
  into byte accesses, and only the even ones shall reach VERA.
- **EMU-25** `[decided]` An access to an I/O address with no device shall
  raise a bus error. *Not met: the decoder returns 0 and raises nothing.*
- **EMU-26** `[decided]` The ROM-at-address-0 behaviour of the first read
  after reset shall be unchanged.

### Timing and interrupts

- **EMU-30** `[decided]` The CPU shall run in slices of about 320 cycles, with
  `video_step` called after each.
- **EMU-31** `[decided]` A frame shall be presented when `video_step` reports
  one.
- **EMU-32** `[decided]` Emulation shall be paced to 60 frames per second.
- **EMU-33** `[decided]` The timer tick shall be generated in the main loop,
  not in a separate thread.
- **EMU-34** `[decided]` With more than one interrupt source, the highest
  pending level shall be the one asserted.
- **EMU-35** `[proposed]` If connected, VERA's interrupt shall be
  level-sensitive and autovector at level 2.

### Display and input

- **EMU-40** `[decided]` All SDL calls shall be made on the main thread.
- **EMU-41** `[decided]` The emulator shall be able to run without a window.
- **EMU-42** `[decided]` A windowless run shall be able to save a frame as an
  image.
- **EMU-43** `[decided]` Key events shall reach the guest through a keyboard
  device attached at the `handle_keyboard` hook.

## 7. Expansion bus

Facts about the rosco revision 2 board that any card must respect.

- **BUS-1** `[fact]` JP3 carries the CPU bus on 64 pins, unbuffered.
- **BUS-2** `[fact]` The mainboard does not assert DTACK for I/O-region
  cycles.
- **BUS-3** `[fact]` DTACK is shared between cards.
- **BUS-4** `[fact]` A cycle that nothing acknowledges ends in a bus error.
- **BUS-5** `[fact]` A card that interrupts acknowledges by asserting VPA
  (autovector).
- **BUS-6** `[fact]` JP3 pins used: 2 VCC, 6 GND, 16 I/O select, 36 RESET,
  57 DTACK.

## 8. VERA module

From the official revision 4 board files.

- **MOD-1** `[fact]` The bus header is 2x12.
- **MOD-2** `[fact]` Pinout:

  | Pin | Signal | Pin | Signal |
  | --- | --- | --- | --- |
  | 1 | +5 V | 2 | GND |
  | 3-10 | D7 down to D0 | | |
  | 11 | CS# | 12 | RES# |
  | 13 | WR# | 14 | IRQ# |
  | 15 | A4 | 16 | RD# |
  | 17 | A2 | 18 | A3 |
  | 19 | A0 | 20 | A1 |
  | 21, 22 | GND | 23, 24 | Audio left, right |

- **MOD-3** `[fact]` The bus is 5 V tolerant (level shifters on board).
- **MOD-4** `[fact]` VERA needs no clock from the host.
- **MOD-5** `[fact]` The board is 96.5 x 55 mm with four M3 mounting holes.
- **MOD-6** `[unconfirmed]` The Tindie board (wavicle) uses the MOD-2 pinout
  on its 2x12 option.
- **MOD-7** `[unconfirmed]` The Tindie board's bus is 5 V tolerant.
- **MOD-8** `[unconfirmed]` The Tindie board draws less than the 500 mA JP3
  recommends.
- **MOD-9** `[fact]` The Tindie board has no SD slot, only a header carrying
  the SD signals.

## 9. Breakout board

### Board

- **BRK-1** `[decided]` One board shall connect JP3 to the VERA header.
- **BRK-2** `[decided]` VERA shall be powered from JP3's 5 V.
- **BRK-3** `[decided]` All glue shall fit in one 22V10.
- **BRK-4** `[decided]` The 22V10 shall be socketed.
- **BRK-5** `[decided]` Each chip shall have a decoupling capacitor.
- **BRK-6** `[decided]` VERA's IRQ# shall be brought to a jumper pad and left
  unconnected by default.
- **BRK-7** `[decided]` The board shall have mounting holes matching MOD-5.
- **BRK-8** `[proposed]` JP3 shall be passed through for a stacked card.
- **BRK-9** `[proposed]` VERA's audio pins shall go to a jack.
- **BRK-10** `[decided]` An SD card socket shall be provided, on this board
  unless the VERA module has its own (see MOD-9).
- **BRK-11** `[proposed]` The board shall leave room for the keyboard
  interface.

### Wiring

- **BRK-20** `[decided]` VERA D0-D7 shall connect to JP3 D8-D15.
- **BRK-21** `[decided]` VERA A0-A4 shall connect to JP3 A1-A5.
- **BRK-22** `[decided]` VERA RES# shall connect to JP3 RESET.

### Glue logic

- **GLUE-1** `[decided]` Inputs shall be I/O select, upper data strobe, R/W,
  and A6-A19 (17 pins).
- **GLUE-2** `[decided]` Outputs shall be CS#, RD#, WR# and DTACK (4 pins).
- **GLUE-3** `[decided]` *Selected* shall mean: I/O select asserted, upper
  data strobe asserted, A19 high, A18-A6 low.
- **GLUE-4** `[decided]` CS# shall be asserted exactly when selected.
- **GLUE-5** `[decided]` RD# shall be asserted exactly when selected and R/W
  is high.
- **GLUE-6** `[decided]` WR# shall be asserted exactly when selected and R/W
  is low.
- **GLUE-7** `[decided]` DTACK shall be driven low while selected.
- **GLUE-8** `[decided]` DTACK shall be high-impedance when not selected, and
  shall never be driven high.
- **GLUE-9** `[decided]` The glue shall not take part in interrupt
  acknowledge.
- **GLUE-10** `[proposed]` DTACK shall be delayed by one wait state.

## 10. Toolchain

- **TOOL-1** `[met]` `vasm` (vasm 2.0f, 68K, Motorola syntax) shall be on
  `PATH`.
- **TOOL-2** `[met]` The `m68k-linux-gnu-` binutils shall be installed.
- **TOOL-3** `[met]` The host shall have g++, make, SDL2 and zlib.
- **TOOL-4** `[decided]` Hardware work shall add a GAL assembler and a 22V10
  programmer.

## 11. Open questions

- **OPEN-1** Keyboard interface (KEY-20 to KEY-28): the register layout, and
  whether the receiver is a second 22V10, discrete logic or a
  microcontroller. Preferred: hardware that shifts in a whole
  PS/2 byte and holds it, so the kernel can poll it and no interrupt logic is
  needed.
- **OPEN-2** What a read of the odd byte returns during a word access to the
  VERA slot (emulator and hardware).
- **OPEN-3** Bus timing against the 68010 datasheet. Decides GLUE-10.
- **OPEN-4** Closed: the SD card uses VERA's SPI port (STO-4).
- **OPEN-5** Whether the kernel owns the reset vector or loads under the rosco
  ROM.
- **OPEN-6** Whether VERA's interrupt is ever connected. Decides EMU-35 and
  needs a second chip (GLUE-9).
- **OPEN-7** MOD-6, MOD-7 and MOD-8: ask the seller before ordering.

## 12. Where things stand

Done:

- Emulator base imported and building (EMU-1 to EMU-4).
- VERA emulation proven standalone by a pixel-checked test (EMU-14, EMU-15).
- This specification.

Not committed: `emu/vera/` (`video.c`, `video.h` and `test/`). The X16 headers
the test needs are still outside the repository (EMU-13).

Next, in rough order:

1. Bring the stand-in headers and stubs into the repository (EMU-12, EMU-13)
   and commit `emu/vera/`.
2. Settle the keyboard interface (OPEN-1; KEY-20 to KEY-28).
3. Wire VERA into the emulator (EMU-20 to EMU-42).
4. Add the SD card behind VERA's SPI port (STO-4, STO-8, STO-9).
5. Start the kernel: reset vector, VERA setup, font upload, text output.

Not ordered: confirm the Tindie board's details (OPEN-7) before buying.

## 13. Sources

| Path | Used for |
| --- | --- |
| `~/src/rosco_m68k` | MAP, BUS; STO-7; r68k |
| `~/src/x16-emulator` | `video.c`; VERA-10 to VERA-31; STO-5, STO-6 |
| `~/src/vera-module` | MOD-1 to MOD-5; VERA-30, VERA-31 |
| colorforth.github.io | KEY-1, KEY-2 |
| `COLOR.ASM` (copy in `aiju/jsColorForth`, `orig/`) | KEY-3 |

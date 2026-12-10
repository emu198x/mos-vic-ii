# mos-vic-ii

The MOS VIC-II: the Commodore 64's video chip, and the C128's VIC-IIe, as a
Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-mos-vic-ii`](https://github.com/emu198x/mos-vic-ii/tree/main/crates/emu198x-mos-vic-ii) | [crates.io](https://crates.io/crates/emu198x-mos-vic-ii) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Commodore 64 and 128 machines use it.

## What it models

The chip draws the picture and shares the bus with the CPU. It exposes its
state as public fields and is stepped by the machine on the master clock. It
owns no bus and makes no callbacks: the machine reads and drives its pins
between ticks, the same as every Emu198x chip.

- **Video:** one `phi2` cycle per tick, rendering eight pixels, into an ARGB
  framebuffer. Text, multicolour, extended-colour and bitmap modes.
- **Sprites:** eight sprites, drawn by a shift-register sequencer fed by a
  fetch chain.
- **Raster:** raster lines, badlines, the border, and the raster, collision
  and light-pen interrupts.
- **Bus:** the BA line, the cycles the chip takes from the CPU on badlines and
  for sprite data, and the CPU's `phi2` data byte, which the machine passes in.
- **Registers:** the register file, including the VIC-IIe's two extra
  registers.

The crate knows nothing about the rest of the machine. The caller supplies
the clock and the memory the chip can see.

The crate has seven model variants: the PAL 6569 and 8565, the NTSC 6567 (R8)
and 6567R56A and 8562, and the C128's VIC-IIe in its PAL 8566 and NTSC 8564
forms. They differ in line count, cycles per line and, for the HMOS-II chips,
colour handling. I have not checked how closely each variant follows the
behaviour of its silicon, apart from the sources named below.

## Using it

```rust
use emu198x_mos_vic_ii::{FB_WIDTH, Vic, VicMemory, VicModel, VicPhi2Bus};

/// Everything the chip can see, as zeros.
struct Blank;

impl VicMemory for Blank {
    fn read_vram(&self, _addr: u16) -> u8 {
        0
    }

    fn is_character_rom(&self, _addr: u16) -> bool {
        false
    }

    fn read_colour(&self, _offset: u16) -> u8 {
        0
    }
}

let mut vic = Vic::new(VicModel::Pal6569);

// One tick is one phi2 cycle. The machine passes the CPU's data byte.
for _ in 0..63 {
    vic.tick(&Blank, VicPhi2Bus::default());
}

let first_row = &vic.framebuffer()[..FB_WIDTH as usize];
assert_eq!(first_row.len(), FB_WIDTH as usize);
```

The [API documentation](https://docs.rs/emu198x-mos-vic-ii) is on docs.rs.

## How it is checked

Each row is a group of tests in the crate. "VICE" means behaviour compared
with the VICE emulator (3.10), which is an implementation, not a measurement
of hardware.

| Area | Checked against |
|---|---|
| Per-cycle BA, refresh, c-access and g-access schedule on PAL raster lines ([`tests/vic_oracle.rs`](https://github.com/emu198x/mos-vic-ii/blob/main/crates/emu198x-mos-vic-ii/tests/vic_oracle.rs)) | A schedule in [`src/oracle.rs`](https://github.com/emu198x/mos-vic-ii/blob/main/crates/emu198x-mos-vic-ii/src/oracle.rs), transcribed from VICE's `cycle_tab_pal[]` and `cycle_tab_ntsc[]` |
| The oracle tables themselves | Structural totals, such as 40 c-accesses and five refreshes per line |
| Sprite fetch chain and sprite sequencer | Unit tests of ports of VICE's sprite code; the test comments name no hardware source |
| Unused registers `$D02F`-`$D03F` | Bauer's register map and VICE 3.10, as the test comment says |

The oracle file holds the NTSC 6567R8 schedule too, but the integration test
drives PAL lines only. No test here says it compares the crate with a
recording from a real chip.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Amos-vic-ii),
where this chip's issues carry the `chip:mos-vic-ii` label. This list was
last checked against it on 10 December 2026.

- **HMOS-II sprite multicolour timing.** Sprite multicolour bits update at dot
  6 on the HMOS-II chips and dot 7 on NMOS. Changing that latch alone does
  not fix it: the draw-input, X-expand and priority timing are coupled to it,
  and two smaller attempts were rolled back.
  ([emu198x#1630](https://github.com/emu198x/emu198x/issues/1630))
- **Mid-line sprite X and X-expand writes land at the wrong dot.** A write to
  a sprite's X position or to `$D01D` during a line starts or widens the
  sprite at a different dot from VICE. Collisions are also taken when the cell
  renders, so a `$D011` or `$D016` write in the next two cycles is not
  reflected.
  ([emu198x#1681](https://github.com/emu198x/emu198x/issues/1681))
- **The Phi1 data byte is not tracked on every cycle.** The chip keeps the
  last byte it fetched for matrix and sprite data, but not for graphics or
  idle accesses. A CPU read of colour RAM's upper nibble therefore differs
  from VICE. The issue is filed against the C64.
  ([emu198x#1713](https://github.com/emu198x/emu198x/issues/1713))
- **Graphics fetch and draw are combined.** They run eight pixels at a time,
  with no separate graphics-buffer and colour-resolution ring. The issue
  also lists a lead in the video mode's phase after a badline and an
  incomplete horizontal side-border continuation.
  ([emu198x#2524](https://github.com/emu198x/emu198x/issues/2524))

## Uncertainties

These are places where I don't know that the crate is right.

- **The references are emulators.** The sprite and mode-timing comparisons in
  #1630 and #1681 use native VICE captures. They are not hardware evidence,
  and #1630 says no physical-hardware parity claim is made for the sprite
  stage. In #1681, VICE is itself one dot off the mode-split references at
  some mode edges, and those references come from a different program
  revision from the testbench, so neither side is an oracle.
  ([emu198x#1630](https://github.com/emu198x/emu198x/issues/1630),
  [emu198x#1681](https://github.com/emu198x/emu198x/issues/1681))
- **The Phi1 measurements are not from hardware.** The evidence in #1713 is
  from VICE and is described there as reference-emulator observation, not a
  physical capture. Late sprite DMA ownership, live pointer changes and
  active graphics fetches are listed as separate gates still to qualify.
  ([emu198x#1713](https://github.com/emu198x/emu198x/issues/1713))
- **The CPU-visible bus latch.** A comment in the source calls it
  "simplified". It needs its own evidence before invalid Phi2 activity can
  change it
  ([`src/lib.rs`](https://github.com/emu198x/mos-vic-ii/blob/main/crates/emu198x-mos-vic-ii/src/lib.rs),
  near line 1145).

## Not modelled

- **Cropping to a visible window.** The chip renders every raster line and
  leaves cropping to the caller, because VICE's 247-line NTSC window wraps
  the frame boundary and a single first-to-last range cannot express it
  ([`src/lib.rs`](https://github.com/emu198x/mos-vic-ii/blob/main/crates/emu198x-mos-vic-ii/src/lib.rs),
  near line 124).

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the chip model and revision, include the
program or register sequence, and say what real hardware does and how you
know: a manual page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/mos-vic-ii/blob/main/crates/emu198x-mos-vic-ii/CHANGELOG.md). Releases go
through release-plz: merging its release pull request tags the crate and
publishes it.

Licensed GPL-2.0-or-later.

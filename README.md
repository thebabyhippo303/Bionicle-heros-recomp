# BIONICLE Heroes · GameCube to Linux - Windows & Android coming soon

A native static-recompilation port of **BIONICLE Heroes** (GameCube, USA,
Rev 1, `GVHE4F`) built with the TNRP method: the game's PowerPC code is
lifted ahead of time to C (**[Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter)
commit `70c9e2c`**) and compiled to a native module, and a GPL-3.0 host supplies guest
RAM, the Flipper device registers, timing and interrupts, pads, memory card,
disc and the audio DSP's work. Graphics go only through
**[Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence)
(EoP)**, the TNRP Vulkan renderer, opened as a GX window session. There is no
emulator and no interpreter anywhere in this tree, and no fallback path: an
unlifted guest address, an unknown device register or an unrecognised DSP
command is a loud stop that names itself. You supply your own disc.

[Quick start](#quick-start) · [Launcher](#launcher) · [Controls](#controls) ·
[Save states](#save-states) · [Status](#status) · [Timed development](#timed-development)

## Piraka Bluff gameplay

| | |
|---|---|
| ![The intro: the six Piraka on a white floor with their reflections](docs/screenshots/piraka-intro.png) | ![The title screen: PRESS START over Voya Nui](docs/screenshots/title.png) |
| ![The memory card: the game's file created, three empty slots](docs/screenshots/memory-card.png) | ![Toa Jaller in the hub courtyard, outside the temple gate](docs/screenshots/hub.png) |
| ![The Zone Select hall: the Piraka heads over the zone doors](docs/screenshots/zone-select.png) | ![Vezok's Coastline open: Levels Complete 0/4, the canister counts](docs/screenshots/vezok-coastline.png) |
| ![The level portal: Piraka Bluff, press A](docs/screenshots/portal.png) | ![Piraka Bluff's opening scene: Thok and Vezok on the cliffs](docs/screenshots/piraka-bluff-intro.png) |
| ![Toa Kongu on Piraka Bluff at sunset: health, masks and the radar](docs/screenshots/piraka-bluff.png) | ![Kongu's laser on the first enemy](docs/screenshots/first-enemy.png) |
| ![A blue container shot open, its pieces flying](docs/screenshots/container.png) | ![Firing at the blue objects, 170 pieces collected](docs/screenshots/laser.png) |

Captured directly from the Linux port in the EoP window, at 1× (640 × 480),
with the performance overlay on, played live with the keyboard. The last
three are frames from the live feed of the fight.

**Verified so far** — boot through the health and safety screen, the
license screen, the Piraka and TT Games intros and the title; New Game; an
empty memory card gets the game's file and its first save (slot 1), and the
autosave notice; in control of Toa Jaller in the hub (30 FPS); the Zone
Select hall (Avak's Stronghold, Reidak's Desert and Zaktan's Jungle locked,
Vezok's Coastline open); the Piraka Bluff portal, the level's opening scene,
and the first fight as Toa Kongu (enemies down, containers shot open, 170
pieces, full health). Save states (F5 / F7) in the hub. A second fight on
Piraka Bluff recorded from the level-start save state (Kongu down to his
last heart, then the game switching to the next Toa) and replayed from it
exactly, for the performance numbers below. Not verified yet:
finishing a level, loading the game's save after a restart, a game started
with the launcher's PLAY button (the launcher was checked to show everything
ready; the play above was started with `scripts/run.sh`), mask powers and
the other buttons in play, a controller, speaker output, Windows and
Android.

## No game code or assets are in this repository

You need your own disc of the USA release (`GVHE4F`): a plain ISO, an NKit
ISO, or the 7z/zip archive it came in. Setup checks the game ID and the
SHA-256 of its `main.dol`. Everything made from the disc (the lifted C, the
compiled core, saves, save states, renderer caches) is written to `../work`
next to this checkout and is never committed (see `.gitignore`).

## Requirements

- Linux x86-64 with a Vulkan driver (the renderer needs `libvulkan.so.1`,
  `libpng16` and `libfreetype`; see EoP's `REQUIREMENTS.txt`).
- Clang 20 (or clang), CMake 3.25+, Ninja, Python 3.12+, git, curl, patch,
  binutils (`nm`).
- For the launcher window: `python3-gi` with GTK 3. For archives: `7z`.
- Memory for the lift: this game has 8,008 functions; the core was lifted
  and compiled on a desktop with 32 GB, as a 15 GB laptop ran out on a
  larger game of the same SDK. Plan for at least 32 GB, or a large swap.

On Ubuntu:

```sh
sudo apt-get install build-essential git cmake ninja-build clang-20 python3 python3-gi \
  gir1.2-gtk-3.0 p7zip-full curl libvulkan1 libpng16-16t64 libfreetype6
```

## Quick start

```sh
# 1. Once: download Eye of Providence 0.1.6 (checksum pinned), build the host,
#    unpack and check your disc, lift and compile the game (all into ../work).
scripts/setup.sh "/path/to/your/BIONICLE Heroes disc or archive"

# 2. Play: the graphical launcher ...
scripts/launcher.sh
#    ... or straight from the command line
scripts/run.sh

# optional: a "Play BIONICLE Heroes" desktop entry with your disc's banner as icon
scripts/desktop.py
```

| Script | What it does |
|---|---|
| `scripts/setup.sh [DISC]` | Checks the tools, gets Eye of Providence, builds the host, stages your disc and lifts the game |
| `scripts/build_eop.sh` | Downloads the Eye of Providence 0.1.6 release and checks its SHA-256 (`EOP_FROM_SOURCE=1` builds tag v0.1.6 instead) |
| `scripts/build_host.sh` | Builds `build/bh-gc` |
| `scripts/make_core.sh DISC` | Lifts `main.dol` into one native core at `-O2` with the pinned Nimbus Lifter |
| `scripts/run.sh [DISC] [options]` | Plays: checks the disc, builds what is missing, starts `bh-gc` with the core and the renderer |
| `scripts/launcher.sh` | The GTK launcher |
| `scripts/desktop.py` | A desktop entry with the disc's banner |

The lift makes one native core from `main.dol` (this game has no REL
modules), about 180 MB in `../work/ppc`. `EOP_LIB=/path/to/libsagas_live_graphics.so`
uses a renderer library you already have.

### Launcher

![The launcher: disc GVHE4F verified, Eye of Providence 0.1.4 (release), host built, one core lifted (main.dol); internal resolution, full screen, vertical sync, performance overlay and volume](docs/screenshots/launcher.png)

**Choose disc…** takes an ISO, NKit ISO or an archive (unpacked once into
`../work/disc`); the cover is your disc's own banner. **Set up…** runs
`scripts/setup.sh` with a live log. **PLAY** starts the game with the
settings on the right: internal resolution 1× to 6×, full screen, vertical
sync, the performance overlay (on by default) and volume. These are Eye of
Providence settings: the launcher writes them to the renderer's files in
`../work/eop/user` before each start, and the in-game **F1** menu changes the
same files. **Controls** lists the keys, **Saves folder** opens
`../work/saves`. If the game stops, the launcher shows the last lines of its
log.

## Controls

| Keyboard | GameCube | In BIONICLE Heroes |
|---|---|---|
| Arrow keys | Control stick | Move (the camera follows) |
| `X` | A | Fire; at a level portal, enter |
| `Z` | B | Not verified in play |
| `C` / `S` | X / Y | Not verified in play |
| `D` | Z | Not verified in play |
| `Q` / `W` | L / R | Not verified in play |
| `I` `J` `K` `L` | C-stick | Not verified in play |
| `T` `F` `G` `H` | D-pad | Not verified in play |
| `Return` | Start | Skip an intro or scene; pause (Resume / Options / Quit) |
| `F5` / `F7` | — | Save state / load the newest state |
| `F1` / `F3` / `F11` | — | Renderer menu / performance overlay / full screen |

The first two columns are the port's key table (the launcher's
**Controls**). In menus the highlighted choice pulses; the stick moves it
and A picks it.
A controller works as player 1 through the renderer's SDL3 input; bind
buttons in F1 → Controls.

## Save states

**F5** saves a state and **F7** loads the newest one; the F1 menu's Save and
Load do the same. States are files in `../work/states` (`--state-dir DIR`
puts them elsewhere), and `--load-state FILE` starts the game from one.

A state is taken between two runs of the lifted code, so it holds the whole
machine: CPU registers, main RAM, ARAM, every device the host models, the
Direct GX gather state, and the GX register file the renderer was last
handed. A load resets the renderer's stream and hands it every register
again. The memory card is never part of a state: loading one never takes
your saves back. A state belongs to one lift of the game; another is
refused with the reason, and the game goes on.

![Save states in the hub: F5 in the courtyard (left), walked into the temple corridor (middle), F7 back in the courtyard (right)](docs/screenshots/save-states.png)

## Status

**The first level is playable natively**: Piraka Bluff in Vezok's
Coastline, with the first enemies down and containers shot open, driven
live in the EoP window on Linux; the game's AX audio frames are mixed by the
host; the memory card gets the game's file and its save. `docs/STATUS.md`
has the exact verified list, the stops met and how each was closed.

## Bring-up notes

- **Function boundaries** come from the lifter's own discovery
  (`recomp discover --symbols-out`), and SDK names from signatures matched
  against earlier ports of the same SDK; the GX library was proven against
  Dino Thunder's (`dgx_game.py`, `lift/dgx.json`).
- **A known stop.** The game's exit path calls a callee the linker stripped
  (a zero word at `8022299C`). The lifter stops on such a word by design; the lift profile names
  it in `known_stops`, an option of the pinned Nimbus Lifter (`70c9e2c`), which
  checks the word and emits the console's own stop there.
- **Display lists recorded at run time** go into guest RAM at the PI FIFO
  write pointer in 32-byte bursts while the CP link is off, as on the
  console; playback is the renderer's typed display-list call.
- **The AX microcode** of this game's SDK (April 2004) is accepted by its
  fingerprint (0x1F00 bytes, fnv `7708bdfa41638a48`), the same as Battalion
  Wars'.
- **Draw-done behind a token.** The first boot hung on a black screen in
  `GXWaitDrawDone`: the host raised a PE token and a draw-done in the same
  slice, and the game's token handler writes the interrupt register back as
  it read it, which cleared the draw-done unseen. A draw-done that meets a
  pending token is now raised once the game has acknowledged the token, the
  order the GPU reaches them in.
- **The game's own file lookups.** `DVDOpen` warnings for
  `gui/fonts/*_ngc.fnt` and a `level.bur` are the game trying a file first
  and falling back to the one the disc has (`FRANKLIN.CQF` and so on); the
  fonts draw correctly.

## Performance

**Not a clean measurement; to be redone.** Every number below was taken
while the same laptop also encoded the live stream (the encoder used about a
full core) and showed the stream's pages, so it understates the port and is
kept only until a clean run replaces it: an idle machine, the CPU clocks
checked before the run, the conditions written beside the numbers.

Measured 2026-12-19 on the laptop (Intel Core Ultra 7 155H, Arc graphics,
Linux, 15 GB) with the Eye of Providence **0.1.4 release** and the `-O2`
core, renderer at 1× (640 × 480), the performance overlay on, while the
laptop also encoded a live stream. The route is a fight: started from the
save state at Piraka Bluff's start (`--load-state`, field 36457, with the
memory card as it was), about 80 s of fighting played live with the
keyboard (Kongu's laser, enemies and a crab-like creature down, the
score 0 → 780, Kongu down to his last heart, then the next Toa), recorded
with `BH_PAD_RECORD`; 5,487 video fields = 91 guest seconds. Every replay
below reproduced the live run exactly: the same 2,743 game pictures, each
at the same field with the same number of draws (the first picture after a
load is left out of that check: its draw count starts from the load).
FPS counts game pictures, timed from `BH_FRAME_LOG`, with the release
tools' `timing_stats` (1% low = the FPS of the slowest 1% of frame times).

**At real speed** (what you play): the game makes a picture every second
video field, 30 a second, in all of the fight.

| Stretch | Avg FPS | 1% low | Lowest second | Frame ms p50 / p99 / max |
|---|---|---|---|---|
| Fight on Piraka Bluff (78 s) | **30.0** | **24.4** | 29 | 33.1 / 41.0 / 53.9 |
| Whole route (91 s) | 30.0 | 24.2 | 29 | 33.1 / 41.2 / 53.9 |

13 of the fight's 2,339 pictures (0.6%) came late, at 42–54 ms where 33.4
was due; that is the port's delivery, and it is what the 1% low shows.

![The fight, replayed at real speed: Kongu's laser on a creature by a rock, the overlay at 30 FPS, Speed 100%, Max 186%](docs/screenshots/fight-replay-overlay.png)

**Uncapped** (`--uncapped`, how much headroom there is; two runs):

| Stretch | Avg FPS | 1% low | Lowest second | Frame ms p50 / p99 / max |
|---|---|---|---|---|
| Fight on Piraka Bluff | **80.2 / 77.5** | **43.8 / 43.1** | 67 / 38 | 11.5 / 22.8 / 30.7 · 11.7 / 23.2 / 346.9 |
| Whole route | 78.9 / 76.7 | 43.3 / 43.0 | 61 / 51 | 11.7 / 23.1 / 34.7 · 11.8 / 23.3 / 346.9 |

The route ran in 35 s and 36 s instead of 91 s (2.6× real time): the fight
has about 2.6 times the work this laptop needs for 30 FPS on average, and
1.4 times in its slowest 1%. The 347 ms frame of the second run is a single
stall of the laptop (it is not in the first run). In play the overlay showed
the CPU thread at 40–55% and GX and GPU under 20%.

## Replay and diagnostics

Run options: `--frames N`, `--seconds N`, `--uncapped`, `--status-every N`,
`--trace-{mmio,spr,di,si,dsp,exi} N`, `--save-dir DIR`, `--card-a FILE`,
`--eop-dir DIR`, `--state-dir DIR`, `--load-state FILE`; see
`build/bh-gc --help`. `--frames` and `--seconds` only stop a run; only
`--uncapped` lifts the real-speed pacing.

The pad of channel 1 can be recorded and replayed by video field:
`BH_PAD_RECORD=FILE` writes `FIELD BUTTONS X Y` lines, `BH_PAD_REPLAY=FILE`
plays them back and then hands the pad back to live input. GPU sync is
deterministic, so a recorded route replays exactly; give each replay its own
empty `--save-dir`. Other switches: `BH_TRACE_PAD`, `BH_TRACE_MC`,
`BH_TRACE_PERF`, `BH_TRACE_FIN=LO:HI` (GPU sync state per field: how the
draw-done hang was found), `BH_TRACE_DL`, `BH_TRACE_IRQ`, `BH_THREADS` (the
guest threads at the stop: where `GXWaitDrawDone` showed), `BH_DUMP_RAM=FILE`,
`BH_FRAME_LOG=FILE`. `BH_DET_SYNC=0` raises GPU interrupts when the renderer
reports instead of at the emulated point (faster, not exact).

A route can also start from a save state: record and replay with the same
`--load-state FILE` and a copy of the memory card as it was. The fight
above was measured that way; the recorded route is game input only and is
not in this repository yet.

## Smoke test

```sh
tests/smoke.sh ../work/ppc/native/*.so /path/to/disc.iso /path/to/libsagas_live_graphics.so 120
ctest --test-dir build --output-on-failure   # Hashi gc-dev contract test
scripts/gate.sh                               # source rules (EoP required, no FIFO path)
```

## Source layout

| Path | What |
|---|---|
| `host/gc_host.cpp` | The host: DOL/disc loader, Flipper device model (CP/PE/VI/PI/MI/DSP+ARAM+AI/DI/SI/EXI/GP), timing and interrupts, the EoP session (Direct GX records, audio, pads, overlay numbers), memory card, IPL RTC/SRAM/font, save states |
| `host/gc_ax.cpp` | The AX DSP microcode's frame work: command lists, voice decode (ADPCM/PCM), resampling, mixing, AI-DMA output |
| `lift/` | The lift profile (with its known stop) and the Direct GX descriptor |
| `launcher/launcher.py` | The GTK launcher (`--check` prints what is ready without a window) |
| `scripts/` | Setup, play, launcher, desktop entry, renderer, host and core builds, disc check (`bhdisc.py`), source gate |
| `third_party/hashi/` | Vendored Hashi components (GPL-3.0): `gc-dev` (DTK, memory card, SRAM) and `gc-cheats` |
| `docs/STATUS.md` | What is verified, the stops met and how each was closed |

## Timed development

Clock started with the first commit, 2026-12-18 22:26 CST. Times are from
then.

- **T+0** — Start: the Power Rangers: Dino Thunder host and scripts,
  renamed for this game (`bh-gc`, `BH_*`), disc ID and `main.dol` digest.
- **T+15 min** — The known stop at `8022299C` (a stripped callee) named in
  the profile through the private kit patch. Lifted on the desktop: 8,008
  functions.
- **T+47 min** — The host gets run-time display lists into guest RAM and
  the April 2004 AX microcode, as found in Battalion Wars.
- **T+1 h 36 min** — Save states: F5 / F7, the F1 menu, `--load-state`.
- **T+1 h 37 min** — First boot: a black screen, the game waiting in
  `GXWaitDrawDone`.
- **T+1 h 41 min** — The draw-done held behind a pending token: first
  picture, the health and safety screen at 30 FPS; then the license screen,
  the Piraka and TT Games intros, the title, New Game, the memory card's
  file and first save, and Toa Jaller in the hub.
- **T+1 h 44 min** — Save states proven in the hub.
- **T+1 h 45–1 h 54 min** — The Zone Select hall: three zones locked,
  Vezok's Coastline open; through its tunnel to the level portals; Piraka
  Bluff entered.
- **T+1 h 54–1 h 57 min** — First fight as Toa Kongu: enemies down,
  containers shot open, 170 pieces, full health.
- **T+2 h 15 min** — The Eye of Providence 0.1.4 release in place of a local
  build; the launcher's lift line corrected (no REL modules); this README in
  the template's structure, with pictures from the live play.
- **T+2 h 53 min–3 h 01 min** — Performance: a fight on Piraka Bluff
  recorded from the level-start state, replayed from it exactly at real
  speed (30.0 FPS, 1% low 24.4) and twice uncapped (about 80 FPS, 2.6× real
  time).

## Changes made to Eye of Providence

None: this port uses the unmodified Eye of Providence **0.1.6** release
(tag commit `d5b8fdf`), which `scripts/build_eop.sh` downloads and checks. 0.1.6's one change, a texture copy sampled through a larger descriptor placed at its top-left, was made for the Budokai shadows; this game was not re-run on 0.1.6.
The play and measurements above were on 0.1.4. 0.1.5's one change, the
CPU-written XFB, was made for the movie ports (Dino Thunder, Finding Nemo,
Cars); this game's boot was checked on 0.1.5 off screen (2,312 frames, no
flashed frame).

## License and provenance

The host, scripts, launcher and documents are **GPL-3.0-only** (`LICENSE`).
The vendored Hashi components are GPL-3.0, as upstream Hashi now is
(`third_party/hashi/LICENSE`). Nimbus Lifter (pinned commit `70c9e2c`),
Eye of Providence (0.1.6 release) and the game disc are not bundled and stay
under their own terms. The host started from the Power Rangers: Dino Thunder
port, whose lineage goes back through Yu-Gi-Oh! The Falsebound Kingdom,
Harvest Moon: A Wonderful Life and Super Mario Sunshine to Beyblade VForce;
no emulator code is used and no decompilation of this game. Exact revisions
and borrowed components are in `PROVENANCE.md`.

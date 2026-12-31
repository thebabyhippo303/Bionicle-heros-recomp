<div align="center">

# BIONICLE Heroes

**Native static recompilation of *BIONICLE Heroes* (GameCube, USA · `GVHE4F`) for Linux x86-64, Windows x64, and Android arm64**

[![License: GPL-3.0-only](https://img.shields.io/badge/license-GPL--3.0--only-blue.svg)](LICENSE)
[![Release: v0.1.3](https://img.shields.io/badge/Release-v0.1.3%20(Linux%20%2B%20Windows%20%2B%20Android)-brightgreen)](https://github.com/thebabyhippo303/Bionicle-heros-recomp/releases/tag/v0.1.3)
[![Platform](https://img.shields.io/badge/platform-Linux%20x86--64%20%7C%20Windows%20x64%20%7C%20Android%20arm64-2f81f7.svg)](#prebuilt-launchers-v010)
[![Host: Kami-No-Shinden](https://img.shields.io/badge/host-Kami--No--Shinden%206d4b543-8957e5.svg)](https://github.com/thebabyhippo303/Kami-No-Shinden)
[![Lifter: Nimbus Lifter](https://img.shields.io/badge/lifter-Nimbus%20Lifter%2066c75eb-d29922.svg)](https://github.com/thebabyhippo303/Nimbus-Lifter)
[![Renderer: Eye of Providence](https://img.shields.io/badge/renderer-Eye%20of%20Providence%20v0.1.26-0e8a16.svg)](https://github.com/thebabyhippo303/eye-of-providence)
[![Visit nimbusrecomp.org](https://img.shields.io/badge/web-nimbusrecomp.org-ff69b4.svg)](https://nimbusrecomp.org)

</div>

---

> **Playability Status:** Mostly playable according to DecompBuddy standards. A finished playthrough has not been completed yet.

> **Android Touch Controls:** On-screen touch controls are available in every game on Android — and always have been — alongside Bluetooth/USB controllers and handheld rumble (`F1` / on-screen Eye button → **Controls**). Any source reporting on a week-old `v0.1.x` build as an official release or claiming touch controls are missing is fake news; nothing has been publicly announced outside our personal subreddit (~12 weekly visitors).

## Standalone Single-File Releases

This standalone release was built as a streamlined single-file port packaging system for **Linux x86-64 (`.run`)**, **Windows x64 (`.exe`)**, and **Android arm64 (`.apk`)**.

- **More efficient & lightweight:** each game ships as one self-contained standalone launcher instead of a full multi-console hub, with direct intake for `.iso`, `.gcm`, `.nkit.iso`, `.rvz`, `.wia`, `.ciso`, `.gcz`, `.zip`, `.7z`, and `.rar` discs.
- **Pre-built Aurora shader warmup:** ships with a verified initial Aurora shader pipeline table (`initial_pipeline_cache.db`, **132 pipelines**) precompiled at startup so shaders warm up before gameplay begins, while any unseen shaders still compile seamlessly on demand.
- **Same-day upgrades across every port:** because every title shares the same open packaging pipeline, once shader tooling or any new host, renderer, or launcher feature is integrated, **all ports can be updated together quickly** so every game receives the update together.

**Related standalone GameCube ports:**
[Beyblade VForce: Super Tournament Battle](https://github.com/thebabyhippo303/BeyBlade-VForce-GameCube-Recomp) (`GBTE70`) · [Darkened Skye](https://github.com/thebabyhippo303/Darkened-Sky-Recomp) (`GDQE7L`) · [Finding Nemo](https://github.com/thebabyhippo303/Finding-Nemo-Recomp) (`GNEE78`) · [Disney-Pixar Cars](https://github.com/thebabyhippo303/Cars-Recomp-GC-Bringup) (`GKJE78`) · [Hello Kitty Roller Rescue](https://github.com/thebabyhippo303/Hello-Kitty-Roller-Rescue-GC-Recomp) (`GH6EAF`) · [TMNT 3: Mutant Nightmare](https://github.com/thebabyhippo303/TMNT3-GC-RECOMP) (`G3QEA4`) · [Samurai Jack: The Shadow of Aku](https://github.com/thebabyhippo303/Samurai-Jack-The-Shadow-of-Aku-GC-Recomp) (`GJCE8P`) · [BIONICLE Heroes](https://github.com/thebabyhippo303/Bionicle-heros-recomp) (`GVHE4F`) · [Power Rangers: Dino Thunder](https://github.com/thebabyhippo303/Power-Rangers-Dino-Thunder-Recomp) (`GRUE78`) · [BIONICLE](https://github.com/thebabyhippo303/Bionicle-GC-Recomp) (`GVOE69`) · [Teenage Mutant Ninja Turtles (2003)](https://github.com/thebabyhippo303/TMNT-GC-RECOMP) (`GTFEA4`) · [Battalion Wars](https://github.com/thebabyhippo303/Batallion-Wars-recomp) (`G8WE01`) · [Army Men: RTS](https://github.com/thebabyhippo303/Army-Men-RTS-Recomp-) (`GARE5H`) · [Godzilla: Destroy All Monsters Melee](https://github.com/thebabyhippo303/Godzilla-KOAM-GC-Recomp) (`GZDE70`) · [Harvest Moon: A Wonderful Life](https://github.com/thebabyhippo303/Harvest-Moon-AWL-GC-RECOMP) (`GYWEE9`) · [TMNT 2: Battle Nexus](https://github.com/thebabyhippo303/TMNT2-GC-RECOMP) (`GNIEA4`) · [Dragon Ball Z: Sagas, Budokai & Budokai 2](https://github.com/thebabyhippo303/SAGAS-BK-BK2-RECOMP-Rebuilt-on-the-new-Dev-Stack-to-feed-the-other-ports-made-with-it-) (`GZEE70`/`GD7E70`/`GZ3E70`) · **[TNRP GameCube Vault](https://github.com/thebabyhippo303/TNRP-GameCube-Vault)** (all 19 games in one package)

---

## Prebuilt Launchers ([`v0.1.3` on Releases](https://github.com/thebabyhippo303/Bionicle-heros-recomp/releases/tag/v0.1.3))

Download the standalone launcher for your platform, open it, pick your legally dumped USA `GVHE4F` disc, and press **Play** — no coding or build toolchain required.

| Platform | Download (`v0.1.3`) | Size | How to run |
| :--- | :--- | ---: | :--- |
| **Linux x86-64** | [`bionicle-heroes-gvhe4f-linux-x86_64.run`](https://github.com/thebabyhippo303/Bionicle-heros-recomp/releases/download/v0.1.3/bionicle-heroes-gvhe4f-linux-x86_64.run) | 87.8 MiB | `chmod +x bionicle-heroes-gvhe4f-linux-x86_64.run && ./bionicle-heroes-gvhe4f-linux-x86_64.run` |
| **Windows x64** | [`bionicle-heroes-gvhe4f-windows-x86_64.exe`](https://github.com/thebabyhippo303/Bionicle-heros-recomp/releases/download/v0.1.3/bionicle-heroes-gvhe4f-windows-x86_64.exe) | 73.2 MiB | Double-click to launch |
| **Android arm64** | [`bionicle-heroes-gvhe4f-android-arm64.apk`](https://github.com/thebabyhippo303/Bionicle-heros-recomp/releases/download/v0.1.3/bionicle-heroes-gvhe4f-android-arm64.apk) | 118.7 MiB | Install APK, choose your disc, and tap **Play** |
| **Checksums** | [`SHA256SUMS`](https://github.com/thebabyhippo303/Bionicle-heros-recomp/releases/download/v0.1.3/SHA256SUMS) | — | Verify download integrity |

**Supported disc formats:** `.iso`, `.gcm`, `.nkit.iso`, `.rvz`, `.wia`, `.ciso`, `.gcz`, `.zip`, `.7z`, and `.rar` (including multi-part `.rar` archives on desktop).

### Real-Time AI (A.P.I.S)

Eye of Providence `v0.1.26` integrates **[A.P.I.S — Asynchronous Pyramid Inference Shaders](https://github.com/thebabyhippo303/A.P.I.S-Asynchronous-Pyramid-Inference-Shaders)** for zero-stall real-time 4× texture upscaling directly on the GPU:

- **APIS Scout V2.1 (4×):** lightweight embedded real-time upscaler (~380K folded FP16 parameters) tailored for handhelds, iGPUs, and everyday GPUs.
- **APIS Worker V2 (4×):** higher-quality embedded real-time upscaler (~4.09M folded FP16 parameters) tailored for discrete GPUs.
- **Async off-thread compute & HD-pack lock:** runs on a dedicated worker thread and secondary GPU device so gameplay holds target frame rate without stalls. Press **`F9`** (or open **`F1` → AI**) to cycle **Off → Scout V2.1 → Worker V2 → Off**. When an HD texture pack is loaded, live AI locks off automatically (`Off (HD pack loaded)`).
- **Alpha & format accuracy:** preserves specular/matte alpha masks, dual-IA8 alpha pairing, tiled Wrap/Mirror borders, and skips streaming FMV frames cleanly. See the [A.P.I.S repository](https://github.com/thebabyhippo303/A.P.I.S-Asynchronous-Pyramid-Inference-Shaders) for architecture details, visual comparisons, the technical write-up, and Pack Forge releases.

## What's in `v0.1.3`

- **Three platforms out of the box:** standalone launchers for **Linux x86-64**, **Windows x64**, and **Android arm64**.
- **Rumble:** game vibration on controllers and Android handhelds at 33% strength by default; `F1` → Controls → Rumble switches it off or changes the strength.
- **Vulkan rendering (1×–6×):** Powered by [Eye of Providence `v0.1.26`](https://github.com/thebabyhippo303/eye-of-providence) with configurable internal resolution scaling, VSync, fullscreen, performance overlay (`F3`), and in-game menu (`F1`).
- **Controller upgrades (Eye of Providence `v0.1.26`):** Full-range smooth radial sticks, per-axis stick inversion and stick swap, 1–10 C-stick sensitivity, fixed controller rebinding, and a live dual-stick monitor in `F1 -> Controls`.
- **Saves, save states & HD texture packs:** Memory card saves, full-state save/load (`F5` / `F7` and `F1` menu), and custom HD texture pack support.

| Component | Source | Revision |
| :--- | :--- | :--- |
| Host | [Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden) | `main @ 6d4b543` |
| Renderer | [Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence) | `v0.1.26` |
| Translator | [Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter) | `main @ 66c75eb` |

---

A native static-recompilation port of **BIONICLE Heroes** (GameCube, USA,
Rev 1, `GVHE4F`) built with the TNRP method and part of **[nimbusrecomp.org](https://nimbusrecomp.org)**: the game's PowerPC code is
lifted ahead of time to C (**[Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter)**) and compiled natively, and a GPL-3.0 host supplies guest
RAM, the Flipper device registers, timing and interrupts, pads, memory card,
disc and the audio DSP's work. Graphics go only through
**[Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence)
(EoP)**, the TNRP Vulkan renderer, opened as a GX window session. There is no
emulator and no interpreter anywhere in this tree, and no fallback path: an
unlifted guest address, an unknown device register or an unrecognised DSP
command is a loud stop that names itself. You supply your own disc.

[Prebuilt Launchers](#prebuilt-launchers-v010) · [Quick start (source)](#quick-start) · [Launcher](#launcher) · [Controls](#controls) ·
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
autosave notice; in control of Toa Jaller in the hub; the Zone
Select hall (Avak's Stronghold, Reidak's Desert and Zaktan's Jungle locked,
Vezok's Coastline open); the Piraka Bluff portal, the level's opening scene,
and the first fight as Toa Kongu (enemies down, containers shot open, 170
pieces, full health). Save states (F5 / F7) in the hub. A second fight on
Piraka Bluff recorded from the level-start save state (Kongu down to his
last heart, then the game switching to the next Toa) and replayed from it
exactly. Not verified yet:
finishing a level, loading the game's save after a restart, a game started
with the launcher's PLAY button (the launcher was checked to show everything
ready; the play above was started with `scripts/run.sh`), a controller,
speaker output, Windows and Android.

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
| Arrow keys | Control stick | Move; sidestep while firing or while Z is held |
| `X` | A | Fire (locks onto a target); choose in menus; enter a level portal |
| `Z` | B | Not used by the game |
| `C` | X | The Toa's elemental ability: hold it at a marked spot to build or act; golden constructions |
| `S` | Y | Next Toa; back in menus |
| `D` | Z | Hold to sidestep; shows the canisters and the Hero bar |
| `Q` / `W` | L / R | Previous / next Toa |
| `I` `J` `K` `L` | C-stick | Look around |
| `T` `F` `G` `H` | D-pad | Menus, the shop and the Trophy Cave |
| `Return` | Start | Skip an intro or scene; pause (Resume / Options / Quit) |
| `F5` / `F7` | — | Save state / load the newest state |
| `F1` / `F3` / `F11` | — | Renderer menu / performance overlay / full screen |

The first two columns are the port's key table (the launcher's
**Controls**). Moving, firing, the ability, changing Toa, sidestep, looking
around and pause were tried in play; the shop and the Trophy Cave were not. In menus the highlighted choice pulses; the stick moves it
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

Not measured yet. The numbers will be uncapped throughput on one and the same
scene, taken on an idle machine, with the hardware and conditions beside them.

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
above was recorded that way; the recorded route is game input only and is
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
  the profile. Lifted on a desktop: 8,008
  functions.
- **T+47 min** — The host gets run-time display lists into guest RAM and
  the April 2004 AX microcode, as found in Battalion Wars.
- **T+1 h 36 min** — Save states: F5 / F7, the F1 menu, `--load-state`.
- **T+1 h 37 min** — First boot: a black screen, the game waiting in
  `GXWaitDrawDone`.
- **T+1 h 41 min** — The draw-done held behind a pending token: first
  picture, the health and safety screen; then the license screen,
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
- **T+2 h 53 min–3 h 01 min** — A fight on Piraka Bluff recorded from the
  level-start state and replayed from it exactly.

## Changes made to Eye of Providence

None: this port uses the unmodified Eye of Providence **0.1.6** release
(tag commit `d5b8fdf`), which `scripts/build_eop.sh` downloads and checks. 0.1.6's one change, a texture copy sampled through a larger descriptor placed at its top-left, was made for the Budokai shadows; this game was not re-run on 0.1.6.
The play above was on 0.1.4. 0.1.5's one change, the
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

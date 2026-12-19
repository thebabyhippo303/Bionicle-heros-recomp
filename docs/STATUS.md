# Status

## Timeline (2026-12-18, CST)

- 22:12 disc staged from the user's archive (a 7z archive named `.zip`):
  `GVHE4F` "BIONICLE Heroes" (USA, revision 1), NKit ISO 922,900,480 bytes,
  6,637 files. `main.dol` 2,862,688 bytes, SHA-256 `cbb7c8fb…28ea`.
  No REL modules. SDK built April and May 2004 (OS May 21 2004, GX and AX
  Apr 5 2004): AX audio library present; 725 DSP-ADPCM sounds; 4 `.h4m`
  movies, decoded by the game's own code.
- Function boundaries found and the SDK named by code signature against the
  earlier GameCube ports.
- Direct GX profile (`lift/dgx.json`): this game's GXBegin (`80249A74`,
  header store `80249B20`, `__GXData` at `r13-12928`, GX library
  `80246250..8024DE88`) and its matrix loads proven word for word against
  Dino Thunder's, though this GX library was built in 2004.
- The Power Rangers: Dino Thunder host, scripts, launcher and tests copied
  and renamed (`bh-gc`, `BH_*`, `scripts/bhdisc.py`), with that host's
  per-core lock (`69f0acf`). The launcher links this port's own repository,
  https://github.com/thebabyhippo303/Bionicle-heros-recomp.
- The lift stopped on a reachable zero word at `8022299C` (after a
  function's return, called by `bl` from `8021D350`): the linker stripped
  that callee; on a GameCube the word raises an illegal-instruction
  exception. The profile names it as a known stop
  (`"known_stops": ["8022299C:00000000"]`): the lift checks the word, ends
  that path there and emits a trap, and stays strict everywhere else
  (`lift/kit07-known-stops.patch` on a private copy of the pinned kit,
  `scripts/patch_kit.sh`, the OutRun 2006 pattern). Lifted: 8,008 guest
  functions in one native core.

## Save states (2026-12-19)

- F5 / F7, the F1 menu's Save / Load and `--load-state FILE`, the same code as
  the Battalion Wars host (proven there in a 3D scene).
- 00:10 proven here: saved with Toa Jaller in the hub courtyard, walked into
  the temple corridor, loaded; back in the courtyard, drawn correctly.
- 00:20 first boot past the GX init: the game waited forever in GXWaitDrawDone.
  The draw-done and a token were raised in the same slice; the token's handler
  writes PE 0x0A back as it read it (0xF), which acknowledged the finish too,
  so the finish handler never ran. Now a draw-done that meets a pending token
  is raised once the game has acknowledged the token, as the GPU's order
  would have it. First picture: the health and safety screen, 30 FPS.
- 00:03-00:10 the menus to the game: the license screen, the Piraka and TT
  Games intros (Start skips), the title (Press Start, the copyright text),
  New Game, the memory card file created and the first save written to
  slot 1 (`saves/GVHE4F-A.raw`), the autosave notice, then in control of
  Toa Jaller in the hub, 30 FPS.
- 00:11-00:20 the hub's Zone Select hall: Avak's Stronghold, Reidak's Desert
  and Zaktan's Jungle locked; Vezok's Coastline open (0/4 levels). Through
  its tunnel to the level portals; "Piraka Bluff" entered with A at the
  portal. The level's opening scene (Thok and Vezok), then in control of
  Toa Kongu on the bluff, 30 FPS.
- 00:20-00:23 first fight: Kongu's laser (A) took out the first enemies
  (the counter 0 -> 50 -> 150), shot open the blue containers (170), health
  full. Save states made in the hub, at the zone, at the portal and at the
  level's start (`../work/states`).
- 2026-12-19 01:19-01:27 performance pass. Route: a fight on Piraka Bluff
  from the level-start state (`--load-state`, field 36457; card copied as it
  was), played live, recorded with `BH_PAD_RECORD` (116 pad changes, fields
  36457-41944). Kongu fought to his last heart and fell; the game switched to
  the next Toa (white armour, ice shots). Replays from the same state, real
  speed once and uncapped twice, all identical to the live run (2,743
  pictures by field and draw count; the first picture after a load has a
  draw count from the load and is left out). Real speed: 30.0 FPS, 1% low
  24.4, every picture two fields apart, 13 late (42-54 ms). Uncapped: 80.2 /
  77.5 FPS, 1% low 43.8 / 43.1, 2.6x real time; one 347 ms stall in the
  second run only. EoP 0.1.4 release, renderer 1x.
- 2026-12-19 02:35 Eye of Providence 0.1.5 (tag commit `2da1430`, the CPU-written XFB) pinned in `scripts/build_eop.sh`. This game's boot checked on the published 0.1.5 library off screen: no flashed frame.
- 2026-12-19 02:35 Lifter pin: the public Nimbus Lifter `70c9e2c` (known_stops is in it), replacing Kit 07 `c88fc71` plus this port's patch (`lift/kit07-known-stops.patch`, `scripts/patch_kit.sh`, both removed). Proven on Finding Nemo: relifted on the desktop with the unpatched `70c9e2c`, the core is byte-identical (`842b102c...`).
- 2026-12-19 02:52 Performance numbers marked not clean (taken while the laptop also encoded the live stream); Owner rule: no measurement unless the run is clean. To be redone on an idle machine.
- 2026-12-19 08:35 Eye of Providence 0.1.6 (tag commit `d5b8fdf`: a texture copy sampled through a larger texture descriptor sits at its top-left, which puts Budokai's projected shadows back under the fighters) pinned in `scripts/build_eop.sh`. This game was not re-run on 0.1.6.

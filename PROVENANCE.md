# Provenance

Everything in this repository is GPL-3.0-only unless a file says otherwise.

## Started from

- **Power Rangers: Dino Thunder GameCube port** (same owner, GPL-3.0-only)
  at `69f0acf`: the host (`host/`), scripts, launcher, tests and build files,
  renamed (`bh-gc`, `BH_*` switches) and adapted to this game (disc ID,
  `main.dol` digest). Its own provenance carries over with the files: it
  started from the Yu-Gi-Oh! The Falsebound Kingdom port
  (https://github.com/thebabyhippo303/Yu-Gi-Oh-The-Falsebound-Kingdom-Timed-Bring-Up
  at `c73687c`), which started from the Harvest Moon: A Wonderful Life port,
  which started from the
  Super Mario Sunshine port, which started from the Beyblade VForce port
  (Hashi components in `third_party/hashi`, the DejaVu font for the
  IPL ROM font).
- Not used: any decompilation of this game.

- **Lifter:** the public Nimbus Lifter at commit `70c9e2c` (pinned in
  `scripts/make_core.sh`). It has the `known_stops` profile option inside it;
  until 2026-12-19 this port carried that option as a patch to a private copy
  of Kit 07 (`c88fc71`).

## Hashi

`third_party/hashi` holds Hashi components (`gc-dev`: memory card, DTK, SRAM;
`gc-cheats`). Upstream, https://github.com/thebabyhippo303/hashi-lib, is now
licensed GPL-3.0 (its `LICENSE` at `5759a7031c9cbeef36b8af0333ca1bca4ca06981`,
copied to `third_party/hashi/LICENSE`); its source files still carry the MIT SPDX
header they had, as the copies here do.

## Finished programs, version 0.1.1

| System | File | SHA-256 |
| :--- | :--- | :--- |
| Linux x86-64 | `bionicle-heroes-gvhe4f-linux-x86_64.run` | `dd729818558f77335866169f6051b0218a22d344d24ecbfca77e329ae75067ea` |
| Windows x64 | `bionicle-heroes-gvhe4f-windows-x86_64.exe` | `66302b34097ad4b795b211b5009baed0e43dbb4d5b7faf9f154db4cb43dd3760` |
| Android arm64 | `bionicle-heroes-gvhe4f-android-arm64.apk` | `4d92f617986658d9a92032bd1d8a9169289fca4437880dfef171b396a24dbd10` |

- **Host:** https://github.com/thebabyhippo303/Kami-No-Shinden (`5edcd97a8040bb4d02544514998df20b15785244`)
- **Renderer:** https://github.com/thebabyhippo303/eye-of-providence (`v0.1.21`)
- **Lifter:** https://github.com/thebabyhippo303/Nimbus-Lifter (`3afce85e80091062fe991789825548c9d95c1408`)
- **Bundled shader seed:** `initial_pipeline_cache.db` (132 verified Aurora pipelines precompiled at startup)

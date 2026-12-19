# BIONICLE Heroes · GameCube to Linux

A native static-recompilation port of **BIONICLE Heroes**
(GameCube, USA, `GVHE4F`) built with the TNRP method: the game's PowerPC
code is lifted ahead of time to C (**Nimbus Lifter Kit 07**) and compiled to
a native module, and a host supplies guest RAM, the Flipper device
registers, timing and interrupts, pads, memory card, disc and the audio
DSP's work. Graphics go only through **Eye of Providence (EoP)**, the TNRP
Vulkan renderer. There is no emulator and no interpreter, and no fallback
path: an unlifted guest address, an unknown device register or an
unrecognised DSP command is a loud stop that names itself.

A timed bring-up, built live on stream. `docs/STATUS.md` has the exact state.

## No game code or assets are in this repository

You need your own disc of the USA release, revision 1 (`GVHE4F`). Everything made from
the disc is written to `../work` next to this checkout and never committed.

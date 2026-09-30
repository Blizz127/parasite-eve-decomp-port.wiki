# Credits and Notice

The source documents below are reproduced verbatim except for wiki-safe link targets.

## CREDITS.md

# Credits

## Parasite Eve decompilation by khasinski

Part of the decompiled code in `src/` was imported from
**khasinski (Chris Hasinski)**'s decompilation of the same retail binary:
[khasinski/parasite-eve-decomp](https://github.com/khasinski/parasite-eve-decomp),
at commit `3067919e`. Each imported function keeps a header naming the
source, and every file is listed in [UPSTREAM_FILES.md](https://github.com/Blizz127/parasite-eve-decomp-port/blob/main/UPSTREAM_FILES.md).
That project has not chosen a license, so its code is **not** relicensed
here. It remains its authors' work and is included with attribution. The
owner is re-deriving those functions independently from the retail binary.
The prebuilt release is compiled from the full tree and so contains that
code.

## Structural reference

The [Parasite Eve 2 decompilation](https://github.com/GabeRealB/parasite-eve-2-decomp)
(GabeRealB) was studied as a reference for project layout and tooling. No
source or configuration was copied from it.

## Decompilation, port, tools and documentation

Written by [Blizz127](https://github.com/Blizz127), with AI coding
assistants (Claude, Codex and others) under the owner's direction.

## Tools

| Tool | Use | License |
|---|---|---|
| [splat](https://github.com/ethteck/splat) | Splitting the binaries | MIT |
| [spimdisasm](https://github.com/Decompollaborate/spimdisasm) | Disassembly | MIT |
| [maspsx](https://github.com/mkst/maspsx) (Mark Street) | PSX assembler wrapper. A patched copy is in `tools/era/maspsx/`, with its MIT `LICENSE` | MIT |
| [decompals/old-gcc](https://github.com/decompals/old-gcc) | GCC 2.7.2 / 2.8.1 era compilers for the matching build (fetched by `scripts/setup_era.sh`, not included) | GPL |
| [objdiff](https://github.com/encounter/objdiff) | Object diffing | Apache-2.0 / MIT |
| GNU binutils (mipsel) | Assembler and linker | GPL |

None of these tools is redistributed here, except the patched maspsx copy
named above.

## Libraries

| Component | Use | License |
|---|---|---|
| [PsyCross](https://github.com/OpenDriver2/PsyCross) | Fetched by `scripts/fetch_psycross.sh` for later integration; not linked yet | MIT |
| libX11, libpulse-simple | Window and sound, loaded at runtime from the system | MIT, LGPL-2.1 |

See [pc_port/THIRD_PARTY.md](https://github.com/Blizz127/parasite-eve-decomp-port/blob/main/pc_port/THIRD_PARTY.md) for details.


## NOTICE.md

# Notice

## Ownership

Parasite Eve, and all of its code, data, artwork, music, text and
trademarks, are owned by Square Enix. This project is not affiliated with,
endorsed by or sponsored by Square Enix or Sony Interactive Entertainment.
"PlayStation" is a trademark of Sony Interactive Entertainment.

## What this repository contains

- A matching decompilation of Parasite Eve (USA, SLUS-00662): C source that
  compiles back to the retail code, plus the splat configuration and build
  tools.
- A native PC port layer (`pc_port/`) that runs the decompiled game code on
  Linux, and its tests.
- Analysis tools, scripts and documentation.

The MIT license in [LICENSE](https://github.com/Blizz127/parasite-eve-decomp-port/blob/main/LICENSE) applies to this project's original
work only. Function bodies imported from another decompilation are listed
in [UPSTREAM_FILES.md](https://github.com/Blizz127/parasite-eve-decomp-port/blob/main/UPSTREAM_FILES.md). They keep their authors'
copyright.

## What this repository does not contain

- Any game content: no disc images, no files extracted from the disc, and
  no audio, textures, movies, text or other assets.
- Any retail assembly or retail byte tables. The build generates them from
  your own disc.
- Any BIOS image, or bytes from one.
- Any Sony Psy-Q SDK headers, libraries, compiler binaries or decompiled SDK
  code. The SDK functions of the game are left out of `src/`, along with
  the port files that define or translate them.
- Prebuilt binaries, other than the release build on the Releases page.

Every file was checked before publishing:
- the retail-data guard `tools/analysis/retail_data_guard.py --strict`, run
  against the retail EXE, PE.IMG and the known-table signatures, found no
  retail byte runs;
- the Psy-Q guard `tools/analysis/psyq_port_guard.py --strict` found no
  Psy-Q code or tables;
- a scan for secrets and credentials found none.

The one documented exception is `pc_port/platform/pe_spu_gauss.inc`. It holds
the PlayStation SPU's 4-point Gaussian interpolation table, transcribed from
the public [psx-spx](https://psx-spx.consoledev.net/) hardware documentation.
It is a hardware constant, not game data. Its low-entropy 40-byte head happens
to equal a run of unrelated bytes on the disc, so it is listed in
`tools/analysis/retail_data_guard_allow.txt` with that reason.

## Your own disc

To run anything built from this code you need your own legally obtained
copy of Parasite Eve (USA) Disc 1. The port reads all game data from your
disc image at runtime. Nothing here lets you play the game without it.

## Purpose

The decompilation and port are made for preservation, research and
interoperability: keeping the game playable on current hardware for people
who own it.

## Third-party components

Third-party components keep their own licenses. See
[CREDITS.md](https://github.com/Blizz127/parasite-eve-decomp-port/blob/main/CREDITS.md) and [pc_port/THIRD_PARTY.md](https://github.com/Blizz127/parasite-eve-decomp-port/blob/main/pc_port/THIRD_PARTY.md).


Source checked: 2026-09-30, [README snapshot](https://github.com/Blizz127/parasite-eve-decomp-port/blob/72c204266416e46c6e661ac3825d4cc4a528b9da/README.md).

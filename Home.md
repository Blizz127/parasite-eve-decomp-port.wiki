# Parasite Eve

A native Linux x86-64 port built on a matching decompilation of Parasite Eve (USA, SLUS-00662). This is a free, non-commercial fan passion project for everyone’s enjoyment.

The published Day 1 r5 plays the opera, Carnegie Hall, sewers and alligator boss with movies. Days 2–6 and Disc 2 remain in progress. You need your own USA Disc 1; no BIOS is required.

**Experimental: native-only build.** As of 2026-10-10, an experimental native-only checkpoint release is available: [`native-only-e26d98fd`](https://github.com/Blizz127/parasite-eve-decomp-port/releases/tag/native-only-e26d98fd), which supersedes `native-only-72b2325d`, `native-only-ab6de50b` and earlier checkpoint builds. It runs only native C with no MIPS interpreter or CPU emulation. In automated continuous route regressions it plays Day 4 through in one continuous run (story 0x1B8 -> 0x220); supports disc swap staging via `--disc2-image`; and adds SDL2 GameController controller/window updates. However, Steam Game Mode controller support, borderless fullscreen black borders, and on-screen keyboard support remain pending hardware verification on the Alienware. Three room_m0156i functions are non-matching functional equivalents, and any unported functions or rooms stop execution with a `CPU_BOUNDARY/REFUSED` message. If you want a proven build, use r5. Advanced users testing development builds should check [NATIVE_ONLY_STATUS.md](https://github.com/Blizz127/parasite-eve-decomp-port/blob/main/docs/port/NATIVE_ONLY_STATUS.md) for detailed status.

Release disclosure: r5 contains about 445 Psy-Q SDK-derived functions and unlicensed upstream-authored code, plus the SPU’s 40-byte sound-interpolation table. Replacement is planned for later releases. This wiki redistributes none of that code or data.

Source checked: 2026-10-10, [README snapshot](https://github.com/Blizz127/parasite-eve-decomp-port/blob/66b94550b6d7e3ec914d819ca707119bf1052c9a/README.md).

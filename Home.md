# Parasite Eve

A native Linux x86-64 port built on a matching decompilation of Parasite Eve (USA, SLUS-00662). This is a free, non-commercial fan passion project for everyone’s enjoyment.

The published Day 1 r5 plays the opera, Carnegie Hall, sewers and alligator boss with movies. Days 2–6 and Disc 2 remain in progress. You need your own USA Disc 1; no BIOS is required.

**Experimental: native-only build.** As of 2026-10-08, an experimental native-only checkpoint release is available: [`native-only-ab6de50b`](https://github.com/Blizz127/parasite-eve-decomp-port/releases/tag/native-only-ab6de50b), which supersedes `native-only-328511c8`. It runs only native C with no MIPS interpreter or CPU emulation. On a real disc image it plays Day 1 through to the opening of Day 2, and 377 of 402 Day 2 room slots ran clean in a warp sweep; however, it is untested by hand past Day 1 and has not been tested on real hardware yet. Day 2 and later are only probed, not played. Functions and rooms not yet ported stop the game with a `CPU_BOUNDARY/REFUSED` message. If you want a proven build, use r5. Advanced users testing the native-only development builds should check [NATIVE_ONLY_STATUS.md](https://github.com/Blizz127/parasite-eve-decomp-port/blob/main/docs/port/NATIVE_ONLY_STATUS.md) for what works and what is still missing.

Release disclosure: r5 contains about 445 Psy-Q SDK-derived functions and unlicensed upstream-authored code, plus the SPU’s 40-byte sound-interpolation table. Replacement is planned for later releases. This wiki redistributes none of that code or data.

Source checked: 2026-10-09, [README snapshot](https://github.com/Blizz127/parasite-eve-decomp-port/blob/66b94550b6d7e3ec914d819ca707119bf1052c9a/README.md).

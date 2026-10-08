# Parasite Eve

A native Linux x86-64 port built on a matching decompilation of Parasite Eve (USA, SLUS-00662). This is a free, non-commercial fan passion project for everyone’s enjoyment.

The published Day 1 r5 plays the opera, Carnegie Hall, sewers and alligator boss with movies. Days 2–6 and Disc 2 remain in progress. You need your own USA Disc 1; no BIOS is required.

**Experimental: native-only build.** As of 2026-10-07, an experimental native-only checkpoint release is available: [`native-only-328511c8`](https://github.com/Blizz127/parasite-eve-decomp-port/releases/tag/native-only-328511c8). It runs only native C with no MIPS interpreter or CPU emulation. On a real disc image it plays Day 1 through to the opening of Day 2; however, it has not been tested on real hardware yet, and Day 2 onward is unverified. Functions not yet ported stop the game with a `CPU_BOUNDARY/REFUSED` message. If you want a proven build, use r5. Advanced users testing the native-only development builds should check [NATIVE_ONLY_STATUS.md](https://github.com/Blizz127/parasite-eve-decomp-port/blob/main/docs/port/NATIVE_ONLY_STATUS.md) for what works and what is still missing.

Release disclosure: r5 contains about 445 Psy-Q SDK-derived functions and unlicensed upstream-authored code, plus the SPU’s 40-byte sound-interpolation table. Replacement is planned for later releases. This wiki redistributes none of that code or data.

Source checked: 2026-10-08, [README snapshot](https://github.com/Blizz127/parasite-eve-decomp-port/blob/d996021ff50b9a06833eded23f7001fea5ef3d21/README.md).

# FAQ

- **Is the game or BIOS included?** No disc image, music, movies or other game assets are supplied. No BIOS is needed. Bring your own USA Disc 1. See Home for r5’s code and interpolation-table disclosures.
- **Why is the disc needed?** The port checks and reads your own game data directly from it.
- **How far can I play?** Day 1 end to end with r5. The experimental native-only-328511c8 checkpoint plays Day 1 through to the opening of Day 2 on a real disc but is untested on hardware. Days 2–6 and Disc 2 are in progress on the development line.
- **What’s the native-only build?** As of 2026-10-07 an experimental checkpoint runs only native C with no MIPS interpreter or CPU emulation. See [[Installation and Setup]] for testing instructions and [NATIVE_ONLY_STATUS.md](https://github.com/Blizz127/parasite-eve-decomp-port/blob/main/docs/port/NATIVE_ONLY_STATUS.md) for details.
- **Windows or macOS?** No shipped Windows or macOS release appears in the checked release list. Older Windows developer instructions do not make the current public native source buildable.
- **Is everything MIT?** Only this project’s original work is MIT. Upstream code has no chosen license; the release contains SDK-derived code. [[Credits]] preserves the source notices. This wiki does not grant permission to distribute game data.
- **How do I report a bug?** Use [Issues](https://github.com/Blizz127/parasite-eve-decomp-port/issues); include release version, time/room, reproducible steps, newest application run log and a screenshot if useful. Remove personal paths and private information. Never attach disc data.


Source checked: 2026-10-08, [README snapshot](https://github.com/Blizz127/parasite-eve-decomp-port/blob/d996021ff50b9a06833eded23f7001fea5ef3d21/README.md).

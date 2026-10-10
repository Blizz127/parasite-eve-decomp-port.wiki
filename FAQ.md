# FAQ

- **Is the game or BIOS included?** No disc image, music, movies or other game assets are supplied. No BIOS is needed. Bring your own USA Disc 1. See Home for r5’s code and interpolation-table disclosures.
- **Why is the disc needed?** The port checks and reads your own game data directly from it.
- **How far can I play?** Day 1 end to end with r5. The experimental `native-only-e26d98fd` checkpoint (superseding `native-only-72b2325d` and `native-only-ab6de50b`) plays Day 4 through in one continuous run in automated route regressions (story 0x1B8 -> 0x220, gated by Day 1–4 route regressions) and supports `--disc2-image` for disc swap staging. However, handheld hardware checks (Steam Game Mode controls, borderless black borders and on-screen keyboard on Alienware) remain pending and unobserved on hardware. Days 5–6 and full public native source buildability remain in progress.
- **What’s the native-only build?** As of 2026-10-10 an experimental checkpoint (`native-only-e26d98fd`) runs only native C with no MIPS interpreter or CPU emulation. See [[Installation and Setup]] for testing instructions and [NATIVE_ONLY_STATUS.md](https://github.com/Blizz127/parasite-eve-decomp-port/blob/main/docs/port/NATIVE_ONLY_STATUS.md) for details.
- **Windows or macOS?** No shipped Windows or macOS release appears in the checked release list. Older Windows developer instructions do not make the current public native source buildable.
- **Is everything MIT?** Only this project’s original work is MIT. Upstream code has no chosen license; the release contains SDK-derived code. [[Credits]] preserves the source notices. This wiki does not grant permission to distribute game data.
- **How do I report a bug?** Use [Issues](https://github.com/Blizz127/parasite-eve-decomp-port/issues); include release version, time/room, reproducible steps, newest application run log and a screenshot if useful. Remove personal paths and private information. Never attach disc data.

Source checked: 2026-10-10, [README snapshot](https://github.com/Blizz127/parasite-eve-decomp-port/blob/66b94550b6d7e3ec914d819ca707119bf1052c9a/README.md).

# Known Issues

These are the published day1-r5 issues; later development fixes are not claimed as shipped.

- Using some equipment or tool items from the field menu may stop the game. Healing items are fine.
- Loading screens are shorter than on a real PlayStation.
- Aya’s gun model may be missing when she readies it.
- The date doesn’t walk to the door with Aya in the plaza.

[Release notes](https://github.com/Blizz127/parasite-eve-decomp-port/releases/tag/day1-r5). Further preservation differences are tracked in the repository’s port documentation.

## Native-only checkpoint builds (experimental)

The native-only-ab6de50b checkpoint (superseding native-only-328511c8) extends past r5 but is experimental, untested by hand past Day 1 and untested on hardware. Day 2 and later are only probed, not played, and four Day 2 rooms (m0159i, m0256i, m0349i, m0432i) still stop. If you are testing it, see [NATIVE_ONLY_STATUS.md](https://github.com/Blizz127/parasite-eve-decomp-port/blob/main/docs/port/NATIVE_ONLY_STATUS.md) for the list of functions and rooms that will cause the game to stop with `CPU_BOUNDARY/REFUSED` messages, and [[Installation and Setup]] for how to test.

Source checked: 2026-10-09, [README snapshot](https://github.com/Blizz127/parasite-eve-decomp-port/blob/66b94550b6d7e3ec914d819ca707119bf1052c9a/README.md).

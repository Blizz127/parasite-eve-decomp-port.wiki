# Known Issues

These are the published day1-r5 issues; later development fixes are not claimed as shipped.

- Using some equipment or tool items from the field menu may stop the game. Healing items are fine.
- Loading screens are shorter than on a real PlayStation.
- Aya’s gun model may be missing when she readies it.
- The date doesn’t walk to the door with Aya in the plaza.

[Release notes](https://github.com/Blizz127/parasite-eve-decomp-port/releases/tag/day1-r5). Further preservation differences are tracked in the repository’s port documentation.

## Native-only checkpoint builds (experimental)

The `native-only-e26d98fd` checkpoint (superseding `native-only-72b2325d`, `native-only-ab6de50b` and earlier checkpoints) extends continuous automated route regression through Day 4, but handheld hardware verification (Alienware Steam Game Mode controller, borderless window black border, and Steam on-screen keyboard) is pending check on hardware and unobserved. Three `room_m0156i` functions (8018F058, 80192208, 80191B94; also in m0380i) are non-matching functional equivalents differential-tested against retail code. Any unported function or room stops execution with a `CPU_BOUNDARY/REFUSED` message naming the missing code. If you are testing development checkpoints, see [NATIVE_ONLY_STATUS.md](https://github.com/Blizz127/parasite-eve-decomp-port/blob/main/docs/port/NATIVE_ONLY_STATUS.md) and [[Installation and Setup]].

Source checked: 2026-10-10, [README snapshot](https://github.com/Blizz127/parasite-eve-decomp-port/blob/66b94550b6d7e3ec914d819ca707119bf1052c9a/README.md).

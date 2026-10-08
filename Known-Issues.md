# Known Issues

These are the published day1-r5 issues; later development fixes are not claimed as shipped.

- Using some equipment or tool items from the field menu may stop the game. Healing items are fine.
- Loading screens are shorter than on a real PlayStation.
- Aya’s gun model may be missing when she readies it.
- The date doesn’t walk to the door with Aya in the plaza.

[Release notes](https://github.com/Blizz127/parasite-eve-decomp-port/releases/tag/day1-r5). Further preservation differences are tracked in the repository’s port documentation.

## Native-only checkpoint builds (experimental)

The native-only-328511c8 checkpoint extends past r5 but is experimental and untested on hardware. If you are testing it, see [NATIVE_ONLY_STATUS.md](https://github.com/Blizz127/parasite-eve-decomp-port/blob/main/docs/port/NATIVE_ONLY_STATUS.md) for the list of functions that will cause the game to stop with `CPU_BOUNDARY/REFUSED` messages, and [[Installation and Setup]] for how to test.

Source checked: 2026-10-08, [README snapshot](https://github.com/Blizz127/parasite-eve-decomp-port/blob/d996021ff50b9a06833eded23f7001fea5ef3d21/README.md).

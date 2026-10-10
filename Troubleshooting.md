# Troubleshooting

- **Nothing happens when I double-click it.** The launcher didn't find your
  disc. Run it from a terminal with the disc path (step 4) and read the
  message.
- **"not a raw 2352-byte/sector BIN".** You gave it an `.iso` or a converted
  image. Use the `.bin` from a BIN/CUE dump (or convert the `.chd`, step 3).
- **The disc is rejected at start.** The port checks for USA Disc 1
  (SLUS-00662). A different region, Disc 2, or a modified image is refused,
  with a message saying why.
- **"no X display".** Run it from a desktop session or Game Mode.
  Wayland desktops provide one through XWayland.
- **`GLIBC_2.34' not found`.** Your Linux is too old. The build needs
  glibc 2.34 or newer: a 2021-or-later distribution, including SteamOS 3
  and Bazzite.
- **No sound.** Sound needs `libpulse-simple.so.0`, which PipeWire provides
  on current distributions. If sound crackles, try
  `PE_AUDIO_LATENCY_MS=150`.
- **The controller does nothing.** Check that `ls -l /dev/input/js*` lists a
  device your user can read. If Square and Triangle are swapped, set
  `PE_PAD_SWAP_XY=1`.
- **`CPU_BOUNDARY/REFUSED` stop (native-only checkpoint builds).** The game
  encountered an unported function or room script not yet ported to native C.
  The message identifies `pc=0x...` and `ra=...` of the unported routine.
  Testing with `PE_BOUNDARY_POLICY=record` logs the call for diagnosis only;
  see [NATIVE_ONLY_STATUS.md](https://github.com/Blizz127/parasite-eve-decomp-port/blob/main/docs/port/NATIVE_ONLY_STATUS.md).
- **Logs:** every run writes the application’s per-user logs (`run-<time>.log`)
  (the last 10 are kept). Include the newest one, with the time and room and
  a screenshot, when you report a bug.

A black screen or executable permission error has no release-specific user fix documented here. Include the exact terminal output in a bug report. Some older developer notes describe bootstrap black-screen stages; those are not instructions for the shipped Day 1 r5.

Source checked: 2026-10-10, [README snapshot](https://github.com/Blizz127/parasite-eve-decomp-port/blob/66b94550b6d7e3ec914d819ca707119bf1052c9a/README.md).

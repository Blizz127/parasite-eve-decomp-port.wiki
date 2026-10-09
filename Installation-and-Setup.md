# Installation and Setup

Use Linux x86-64 with glibc 2.34 or newer, libX11 and optionally libpulse-simple for sound. SteamOS 3 and Bazzite are covered by the README.

1. Download `parasite-eve-day1-day1-r5-16a267b1-linux-x64.tar.gz` and optionally `SHA256SUMS` from [Releases](https://github.com/Blizz127/parasite-eve-decomp-port/releases/tag/day1-r5). Read its binary provenance disclosure before downloading.
2. Unpack: `tar xzf parasite-eve-day1-day1-r5-16a267b1-linux-x64.tar.gz`. Enter `parasite-eve-day1-day1-r5-16a267b1`.
3. Put your own USA Disc 1 BIN and CUE together in a separate disc folder. The raw BIN is 495,531,120 bytes. ISO and CHD do not work directly. For your owned CHD, use `chdman extractcd -i "Parasite Eve (USA) (Disc 1).chd" -o "Parasite Eve (USA) (Disc 1).cue" -ob "Parasite Eve (USA) (Disc 1).bin"`. No file extraction is required.
4. Run `./parasite-eve /path/to/disc`. A folder, BIN or CUE is accepted. Use `PE_WINDOWED=1 ./parasite-eve /path/to/disc` for a window.

For Steam Deck/Bazzite Game Mode, save the disc path using the [README configuration procedure](https://github.com/Blizz127/parasite-eve-decomp-port#4-run-it), then choose **Steam → Games → Add a Non-Steam Game → Browse** and select the `parasite-eve` launcher. Use Steam’s default Gamepad layout. No launch options are needed once configured.

Memory-card saves use the application’s per-user data directory and survive installation updates.

## Experimental native-only build (advanced users)

As of 2026-10-08, an experimental native-only checkpoint release is available for testing: [`native-only-ab6de50b`](https://github.com/Blizz127/parasite-eve-decomp-port/releases/tag/native-only-ab6de50b), which supersedes `native-only-328511c8`. It runs only native C with no MIPS interpreter or CPU emulation. It plays Day 1 through to the opening of Day 2 on a real disc image, but it is untested by hand past Day 1 and has not been tested on real hardware. Functions and rooms not yet ported cause the game to stop with a `CPU_BOUNDARY/REFUSED` message.

If you want to test this checkpoint:

1. Download `parasite-eve-native-only-ab6de50b-linux-x64.tar.gz` (and optionally `SHA256SUMS`) from the [releases page](https://github.com/Blizz127/parasite-eve-decomp-port/releases/tag/native-only-ab6de50b).
2. Unpack it: `mkdir -p ~/Games && tar xzf parasite-eve-native-only-ab6de50b-linux-x64.tar.gz -C ~/Games`.
3. Run `~/Games/parasite-eve-day1-preview/parasite-eve-preview "/path/to/Parasite Eve (USA) (Disc 1).bin"`. The argument can be the `.bin`, the `.cue` or their folder. Controls and options are in `README-PREVIEW.txt` inside the archive.
4. Check [NATIVE_ONLY_STATUS.md](https://github.com/Blizz127/parasite-eve-decomp-port/blob/main/docs/port/NATIVE_ONLY_STATUS.md) for what works and what stops the game. Report any new `CPU_BOUNDARY` stops as bugs.

Source checked: 2026-10-09, [README snapshot](https://github.com/Blizz127/parasite-eve-decomp-port/blob/66b94550b6d7e3ec914d819ca707119bf1052c9a/README.md).

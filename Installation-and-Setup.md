# Installation and Setup

Use Linux x86-64 with glibc 2.34 or newer, libX11 and optionally libpulse-simple for sound. SteamOS 3 and Bazzite are covered by the README.

1. Download `parasite-eve-day1-day1-r5-16a267b1-linux-x64.tar.gz` and optionally `SHA256SUMS` from [Releases](https://github.com/Blizz127/parasite-eve-decomp-port/releases/tag/day1-r5). Read its binary provenance disclosure before downloading.
2. Unpack: `tar xzf parasite-eve-day1-day1-r5-16a267b1-linux-x64.tar.gz`. Enter `parasite-eve-day1-day1-r5-16a267b1`.
3. Put your own USA Disc 1 BIN and CUE together in a separate disc folder. The raw BIN is 495,531,120 bytes. ISO and CHD do not work directly. For your owned CHD, use `chdman extractcd -i "Parasite Eve (USA) (Disc 1).chd" -o "Parasite Eve (USA) (Disc 1).cue" -ob "Parasite Eve (USA) (Disc 1).bin"`. No file extraction is required.
4. Run `./parasite-eve /path/to/disc`. A folder, BIN or CUE is accepted. Use `PE_WINDOWED=1 ./parasite-eve /path/to/disc` for a window.

For Steam Deck/Bazzite Game Mode, save the disc path using the [README configuration procedure](https://github.com/Blizz127/parasite-eve-decomp-port#4-run-it), then choose **Steam → Games → Add a Non-Steam Game → Browse** and select the `parasite-eve` launcher. Use Steam’s default Gamepad layout. No launch options are needed once configured.

Memory-card saves use the application’s per-user data directory and survive installation updates.

**Build from source:** the public matching decompilation build is documented with Git, Docker and your own disc at [Build from source](https://github.com/Blizz127/parasite-eve-decomp-port#build-from-source). It sets up the toolchain, extracts, splits, builds and verifies the retail executable. The native `pc_port/` cannot yet be built from this public snapshot because replacement of the withheld SDK-derived port layer is incomplete; use the prebuilt release to play.

Source checked: 2026-09-30, [README snapshot](https://github.com/Blizz127/parasite-eve-decomp-port/blob/72c204266416e46c6e661ac3825d4cc4a528b9da/README.md).

# The Story of Thor — PC Port

This repository is the development home for a PC port targeting Windows 10/11, with Linux portability as a secondary goal.

## Current development stage

Stage 28 is the current local engineering snapshot. The source archive is maintained separately during development; this initial repository commit establishes project metadata and the build hand-off point.

## Goals

- Faithful Mega Drive game execution through a compatible emulator core.
- Windows 10/11 primary target; Linux portability.
- Keyboard and gamepad input, including configurable mappings.
- Original 4:3 presentation with high-quality GPU scaling.
- Selectable display modes and frame presentation caps up to 240 FPS where the display hardware supports them.
- Preserve the original game's approximately 60 Hz simulation cadence; higher presentation rates repeat the latest simulated frame and do not create extra game simulation frames.

## Build status

No Windows executable is claimed by this commit. A successful CI build, runtime dependency packaging, and actual Windows testing are still required.

## ROM policy

The commercial game ROM is not included in this repository or CI artifacts. Users must supply a legally obtained ROM locally.

## Next steps

1. Import the reviewed Stage 28 source tree (excluding generated caches and all ROM data).
2. Verify the pinned emulator-core build on GitHub Actions.
3. Build and package the Windows x64 executable and runtime DLLs.
4. Run tests and inspect the resulting workflow artifact.
5. Validate on Windows hardware, including display-mode behavior and controller configuration.

## License

Licensing for the original game and third-party emulator components remains separate. Do not assume this repository grants rights to the commercial game or ROM.

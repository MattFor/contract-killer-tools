# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 23:06 CET 19-12-2026

### Added

- `./install` gives each menu entry the game's own icon, taken from the game.

## [1.0.0] - 21:48 CET 19-12-2026

### Added

- `contract-killer` runs the community PC ports of Contract Killer and Contract Killer: Zombies 1 and 2 under Wine, fullscreen on one monitor or in a window.
- Each game runs in firejail: no network, none of the home folder, a `/tmp` of its own.
- Fullscreen Contract Killer uses the port's original 3D engine, so its missions show their textures.
- The games share one Wine prefix that has no `Z:` drive. A lock lets one game run at a time.
- POSIX `install` script.

[1.1.0]: https://github.com/MattFor/contract-killer-tools/releases/tag/v1.1.0
[1.0.0]: https://github.com/MattFor/contract-killer-tools/releases/tag/v1.0.0

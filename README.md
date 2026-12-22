# Contract Killer Tools

[![CI](https://github.com/MattFor/contract-killer-tools/actions/workflows/ci.yml/badge.svg)](https://github.com/MattFor/contract-killer-tools/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Launcher that runs the community PC ports of Contract Killer and Contract Killer: Zombies on Linux under Wine, offline in a jail.

![Four game windows: Contract Killer without textures in a plain fullscreen start, the same street with textures from this launcher, a zombie in Contract Killer: Zombies, and a street fight in Contract Killer: Zombies 2](docs/images/showcase.png)

## Features

- Play Contract Killer and Contract Killer: Zombies 1 and 2 on Linux. `contract-killer` runs the community PC ports under Wine.
- The ports are unsigned programs, so each game runs in firejail: no network, none of your home folder, a `/tmp` of its own.
- The three games share one Wine prefix that has no `Z:` drive and no links into your home folder.
- A lock lets one game run at a time, which keeps the prefix whole.
- The guide lists the cheat codes of each port for cash and gold, since the ports leave the store's packs empty.
- The repository holds no game files. The guide links to the three projects to download from.

## Requirements

- Linux with `bash` and the GNU tools
- `wine`, `firejail` and `flock`, and for fullscreen `gamescope` and `xrandr`
- The game builds, from the projects that [docs/details.md](docs/details.md) links to

## Install

```sh
git clone https://github.com/MattFor/contract-killer-tools
cd contract-killer-tools
./install
```

`./install` links `contract-killer` into `~/.local/bin` and writes a menu entry for each game. Keep the clone: the link points into it. Then put the games in place as the guide says, and run `./install` again: it gives each menu entry the game's own icon. That needs `7z` and ImageMagick.

## Usage

```sh
contract-killer               # list the installed games
contract-killer 1             # start Contract Killer, fullscreen through gamescope
contract-killer -w zombies    # start Contract Killer: Zombies in a window
contract-killer zombies2      # Zombies 2 asks for a window or fullscreen in its own dialog
```

[docs/details.md](docs/details.md) has the game folders, the saves, and what the jail hides and does not hide.

## Removal

```sh
./install --remove
```

This removes the link and the menu entries. The games and their saves stay.

## License

MIT, see [LICENSE](LICENSE). By [MattFor](https://github.com/MattFor).

# Details

`contract-killer` starts the community PC ports of Contract Killer and Contract Killer: Zombies 1 and 2 under Wine, in a jail with no network.

## Get the games

| Game                       | Name       | Folder     | Program            | Project                                                                                                     |
|----------------------------|------------|------------|--------------------|-------------------------------------------------------------------------------------------------------------|
| Contract Killer            | `1`        | `ck1`      | `BountyHunter.exe` | [Feiyang0102sso/contract-killer-re](https://github.com/Feiyang0102sso/contract-killer-re)                   |
| Contract Killer: Zombies   | `zombies`  | `zombies`  | `zombsniper.exe`   | [Feiyang0102sso/contract-killer-zombie-re](https://github.com/Feiyang0102sso/contract-killer-zombie-re)     |
| Contract Killer: Zombies 2 | `zombies2` | `zombies2` | `ckz2.exe`         | [Feiyang0102sso/contract-killer-zombie-2-re](https://github.com/Feiyang0102sso/contract-killer-zombie-2-re) |

1. Download the Windows build from the releases page of each project that you want.
2. Unpack it into its folder in `~/games/contract-killer`, so that the program is directly in that folder.
3. Run `contract-killer`. It lists the games that it found.

Set `CONTRACT_KILLER_ROOT` to use a different game folder.

## How the games run

- The first start makes a Wine prefix in the game folder, as `prefix`. The three games use it.
- The prefix has no `Z:` drive and no links into the home folder. Drive `G:` is the game folder.
- `contract-killer GAME` starts the game fullscreen through gamescope, at the size of the primary monitor. Without gamescope, Wine treats several monitors as one screen and the game covers them all.
- `contract-killer -w GAME` starts the game in a window, without gamescope.
- In gamescope, Wine gets software OpenGL. Contract Killer's default 3D engine, `m3g`, draws its missions without textures there. So the fullscreen start sets `Engine=swerve` in `ck1/BountyHunter.cfg`, the port's emulated original engine, which draws them right.
- Contract Killer: Zombies can lose textures in the same way. Set `Engine=swerve` in the `.cfg` file in `zombies/` yourself: it draws the textures, but turns a loading picture upside down.
- Zombies 2 asks for a window or fullscreen in its own start dialog.
- One game runs at a time. Each jail has its own Wine server, and two of them on one prefix would damage it.

## The jail

The ports are unsigned programs from release pages. The launcher runs each one in firejail.

`CONTRACT_KILLER_NO_JAIL=1 contract-killer GAME` starts a game without the jail, for a game that does not run in it. The game can then use the network and read all your files.

What the jail hides:

- The network. Only the loopback interface is left.
- Your home folder. For a game folder inside your home folder, the game sees an empty home that shows only the game folder. For a game folder in a different place, its home is the folder `home` in the game folder.
- The `/tmp` of the other programs, with their sockets.
- `/run/user`, with your ssh-agent and keyring. Only the PipeWire and PulseAudio sockets stay, for sound.
- The desktop's X server, in fullscreen. The game sees only the X server that gamescope starts for it.

What the jail does not hide:

- The desktop's X server, with `-w`. Under X11 a program that has a window can read the screen and the keys, and type into a terminal, which runs outside the jail. Use `-w` only for a build that you trust.
- The sound sockets. A game can also record the microphone.
- The files outside your home folder that your user can read.

## Saves

Each save is in the folder of its game, so it stays when the jail ends.

| Game       | Folder          |
|------------|-----------------|
| `1`        | `ck1/saves`     |
| `zombies`  | `zombies/saves` |
| `zombies2` | `zombies2/Save` |

## Purchases and cheat codes

The ports leave the store's real-money packs empty, so a pack does nothing. Each port has cheat codes for cash and gold instead. Type the letters once the game has loaded: there is no input box. In Contract Killer, `C` and `H` are also mission keys, so type the codes on the map.

| Game       | Code     | Effect                              |
|------------|----------|-------------------------------------|
| `1`        | `chm`    | cash +9,999,999, gold set to 99,999 |
| `1`        | `chxp`   | level +1                            |
| `1`        | `chxxp`  | level +10                           |
| `1`        | `chxxxp` | top level, 70                       |
| `zombies`  | `chm`    | cash and gold +9,999,999            |
| `zombies`  | `chxp`   | level +1                            |
| `zombies`  | `chxxp`  | level +10                           |
| `zombies2` | `chxp`   | level +1                            |

Zombies 2 starts with 999,999 cash and 999,999 gold. The codes come from the README of each port, and each one works. A code typed before the first mission has loaded does nothing.

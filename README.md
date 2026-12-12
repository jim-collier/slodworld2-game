<!-- markdownlint-disable MD007 -- Unordered list indentation -->
<!-- markdownlint-disable MD010 -- No hard tabs -->
<!-- markdownlint-disable MD033 -- No inline html -->
<!-- markdownlint-disable MD055 -- Table pipe style [Expected: leading_and_trailing; Actual: leading_only; Missing trailing pipe] -->
<!-- markdownlint-disable MD041 -- First line in a file should be a top-level heading -->
<div align="center">

<img src="assets/logo.png" alt="" width="150">

<!-- TOC ignore:true -->
# SlödWorld II

**Walk around an entire planet, then fly off it into space. No two worlds are the same.**

SlödWorld II is an open-world exploration game on planets at their real size, and it runs on its own engine.

![Latest release](https://img.shields.io/github/v/release/jim-collier/slodworld2-game?include_prereleases&label=Latest%20release)

![Screenshots](assets/screenshots.gif)

</div>

Pick a planet the size of the Moon, Mercury, Earth, or Jupiter - or a comet that's only 4 kilometers across. Walk or fly. On smaller planets, you can see the curve from a hill, and the sky fades into space as you fly into orbit. Clouds drift and build into storms. There's no map edge. Everything in the solar system is generated from a single random seed that can be saved and reloaded.

The newest build is on the [releases page](https://github.com/jim-collier/slodworld2-game/releases). You can also install it with one command, which is shown under [Installation](#installation).

> *The source code isn't public. These prerelease executables are freely downloadable here, but the final stable builds will only be available on app stores.*

<!-- TOC ignore:true -->
## Table of contents

<!-- TOC -->

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
	- [Packages and installers](#packages-and-installers)
	- [Install scripts](#install-scripts)
- [Running](#running)
- [Controls](#controls)
- [Settings and saved worlds](#settings-and-saved-worlds)
- [Bug reports and support](#bug-reports-and-support)
- [License](#license)

<!-- /TOC -->

## Features

- **Whole planets at their real size**. The preset worlds include a tiny comet, small moons like Deimos and Mimas, the Moon, Mercury, Earth, and Jupiter. Each one has its true radius, and you can walk all the way around it.

- **Every world is different**. The terrain, biomes, and weather are all generated from a seed, so the same seed always makes the same world. A new world gets a random seed, or you can paste one in. You can also copy the seed of any saved world as a short code. A friend who pastes that code gets the same planet.

- There are continents, coastlines, rolling hills, and mountain ranges. The biome in each place depends on the local temperature and humidity, so one planet can have prairie, forest, jungle, desert, tundra, and snow.

- **A living sky**. The day and night cycle is based on real physics, so the colors at sunrise and sunset come from real light scattering. Clouds gather into storms, and rain and snow only fall under the clouds you can see. Thunder from a distant lightning strike takes a few seconds to arrive. Fog fills the valleys at dawn, and it burns off as the sun climbs.

- **Real oceans**. The ocean looks right from the beach and from orbit. It has reflections, sun glint, and foam along the shore, and you can see the bottom in shallow water.

- Grass covers the prairies, and it waves in the wind.

- **Sound without any sample files**. Wind, rain, surf, and footsteps are all synthesized as you play, and they follow the physics of the world. Sounds are faint in thin air and muffled underwater, and a vacuum is silent.

- **Music that never repeats**. The game composes its own soundtrack as you play. The songs are about 4 minutes long. During a chase or a storm, the chords change faster and the swells get bigger. When things settle down, so does the music.

- **On foot**. You can walk, run, and double jump. Gravity depends on the size of the planet. A jump on a comet takes you 30 meters up, and on Jupiter the gravity is so strong that you can only walk.

- **Fly to orbit and back**. Your craft has real physics-based lift and drag in the air, and it uses thrusters in space. In auto mode, the craft coordinates every turn for you, and it levels out when you let go of the mouse. In manual mode, you control every flight surface yourself. If you pull too hard, your view grays out or the wings come off. Time warp speeds up a long coast or orbit.

- You can fly with the mouse, a joystick, or a game pad. The instruments can be an F-18 style head-up display, a simple game layout, or a cartoon dashboard.

- **As many saved worlds as you want**. You can create, name, search, rename, and delete them. Each world is saved as one small file that you can edit by hand.

- **Small by design**. The whole game is one executable of about 10 MB. It doesn't use an off-the-shelf game engine, and it doesn't have any closed source dependencies.

The game doesn't have goals, combat, building, or multiplayer yet. For now it's a place to explore - mainly the game engine itself. Inhabitants, cities, inventory, crafting, vehicles, and digging underground are all on the roadmap.

## Requirements

To run the game, you need:

- Windows 10+, macOS, or Linux. BSD coming soon.

- A GPU that supports Vulkan, with current drivers. The game is developed for a discrete card - with the Nvidia RTX 3060 as the target. Older hardware can work at lower automatic settings.

- 16 GB of RAM, although 32 GB is recommended. The game itself uses about 300 MB at most. That's on Jupiter, which is the largest world.

## Installation

This is a beta. There are whole worlds to explore, but there isn't anything to do in them yet. Saved worlds should still open in later betas, but that isn't guaranteed until 1.0.0. The changes in each build are listed in [changelog.md](changelog.md).

### Packages and installers

Each [release](https://github.com/jim-collier/slodworld2-game/releases) has a .deb and an .rpm package for Linux, a setup .exe for Windows, and a .dmg and a .zip for macOS. The Linux and Windows files come in x86_64 and ARM64 versions, and the macOS ones run on both Intel and Apple silicon. The bare program is there too, if you'd rather not install anything. The checksums for all of the files are in `SHA256SUMS`.

### Install scripts

The install script downloads the newest release, checks its sha256 checksum, and installs it. By default it installs under your home folder, so it doesn't need root. The script shows what it's going to do, and then it waits for you to confirm before it changes anything. If you already have the newest version, it doesn't do anything. Run it with `--help`, or `-Help` in PowerShell, to see the options.

Linux, macOS, and WSL:

~~~bash
bash <(curl -fsSL https://raw.githubusercontent.com/jim-collier/slodworld2-game/main/install.bash)
~~~

Windows, in PowerShell:

~~~powershell
& ([scriptblock]::Create((irm 'https://raw.githubusercontent.com/jim-collier/slodworld2-game/main/install.ps1')))
~~~

Install locations:

| OS      | Default, no root needed    | Launcher                                | With `--target system` | Launcher
| :---    | :---                       | :---                                    | :---                   | :---
| Linux   | `~/.local/bin/`            | `~/.local/share/applications/`          | `/usr/local/bin/`      | `/usr/local/share/applications/`
| macOS   | `~/.local/bin/`            | None                                    | `/usr/local/bin/`      | None
| Windows | `%LOCALAPPDATA%\Programs\` | Start Menu, and the install dir on PATH | `%ProgramFiles%\`      | Start Menu, for all users

## Running

Start the game from the launcher, or run `slodworld2`. It opens in a borderless window, at the screen's own resolution. `slodworld2 --help` lists all of the flags, and these are the most useful ones:

~~~text
--windowed            run in a normal window with a title bar
--width / --height    set the window size, in windowed mode
--vsync / --no-vsync  force vsync on or off
--planet <name>       pick a preset planet to start on
--play                skip the menu, and start in an unsaved world on that planet
--version             show the version and build number, for a bug report
~~~

## Controls

| Action                     | Default
| :---                       | :---
| Walk and strafe            | E S D F, or the arrow keys
| Look, or steer in flight   | Mouse. Click in the window first to capture the cursor.
| Jump / double jump         | Space
| Run                        | E with Left Shift, or tap E, then tap it again and hold
| Crouch and walk quietly    | Hold Left Ctrl
| Take off                   | T, or tap jump 3 times quickly
| Throttle / brake in flight | E / D. Double tap E to hold full throttle.
| Side thrusters in flight   | A / G
| Rudder                     | S / F
| Roll                       | W / R, in the Scooty Puff Jr. craft or in manual mode
| Cut engine and glide       | Left Ctrl. Press it again to restart the engine.
| Leave flight               | B
| Level the craft in flight  | X
| Boost the thrusters        | Hold Left Shift in flight
| Zoom the view              | Mouse wheel. Click the wheel to reset the zoom.
| Look around while flying   | Hold the right mouse button
| Screenshot                 | F12 or Print Screen
| Menu / pause / back        | Esc
| Toggle FPS counter         | F1
| Toggle song info           | F2
| Pause the music            | Play/Pause media key
| Previous / next song       | Previous / Next track media keys
| Toggle debug readout       | F3

- Everything in the table except Esc, F1, and F3 can be rebound in Settings. An action can be bound to a key, a mouse button, the mouse wheel, a game pad button, or a joystick button.

- Settings has a column for each device. There are 3 sets of keys, which are named Righty, Southpaw, and Alternate. The mouse, a game pad, and a joystick each have a column too.

- The Southpaw keys are I, J, K, L and the keys around them, so the mouse can go in either hand.

- The mouse, the keyboard, a joystick, and a game pad all work at the same time. In flight, a joystick or a game pad takes over when its stick is pushed well off center. A click of the mouse look button gives control back to the mouse.

- The game pad buttons start on the layout that most flight and walking games use for an Xbox pad. A is jump, Y is fly, X cuts the engine, and Start is pause.

- Screenshots are saved in a `SlodWorld2` folder, inside your pictures folder.

## Settings and saved worlds

- Settings are saved in `~/.config/slodworld/config.shcl`. The file is written in [SHCL](https://github.com/yottacore/shcl), which has one `key: value` setting per line. The game only writes a setting to the file when it's different from the default, so the file only lists what you changed. Any comments that you add are still there after the game writes the file again.

- Saved worlds are in the `worlds/` folder next to the settings file. Each world is one file, in the same format.

- The first time you open a world, the game builds its terrain from the seed, which takes a few seconds on the biggest planets. The result is cached in `~/.cache/slodworld/grids/`, or in the local app data folder on Windows, so the world opens faster after that. The cache is limited to about 160 MB, and you can delete it at any time.

## Bug reports and support

Bug reports and ideas are welcome as [issues](https://github.com/jim-collier/slodworld2-game/issues). A good report includes your OS, your GPU, and the output of `slodworld2 --version`. A screenshot helps a lot if the problem is something you can see.

If you enjoy SlödWorld II and you'd like to help it keep growing, you can sponsor it on [GitHub](https://github.com/sponsors/jim-collier) or [Ko-fi](https://ko-fi.com/jimcollier). A star on the repo also helps other people find it.

## License

> Copyright © 2026 Jim Collier [ID: 2უNაɘ«҂թȹɤξπ๙¿ձϖ]<br />
> Proprietary. See [license.md](license.md).

The UI uses the [Ubuntu font](https://design.ubuntu.com/font), which is © Canonical Ltd. It's included under the Ubuntu Font Licence 1.0.

A world with a real name, such as Earth or Mercury, has the real stars in its sky. The stars come from the public domain [Yale Bright Star Catalogue](https://cdsarc.cds.unistra.fr/viz-bin/cat/V/50), fifth revised edition, by Hoffleit and Warren, 1991.

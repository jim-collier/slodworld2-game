<!-- markdownlint-disable MD007 -- Unordered list indentation -->
<!-- markdownlint-disable MD010 -- No hard tabs -->
<!-- markdownlint-disable MD033 -- No inline html -->
<!-- markdownlint-disable MD055 -- Table pipe style [Expected: leading_and_trailing; Actual: leading_only; Missing trailing pipe] -->
<!-- markdownlint-disable MD041 -- First line in a file should be a top-level heading -->
<div align="center">

<img src="assets/logo.png" alt="" width="150">

<!-- TOC ignore:true -->
# SlödWorld II

**Walk an entire planet, then fly off it. Every world is a fresh seed.**

An open-world exploration game on real-scale planets, built on its own engine.

![Latest release](https://img.shields.io/github/v/release/jim-collier/slodworld2-game?include_prereleases&label=Latest%20release)

![Screenshots](assets/screenshots.gif)

</div>

Pick a planet the size of the Moon, or Mercury, or Jupiter, or a comet 4 kilometers across, and start walking. The ground curves away under you, the sky fades to space as you climb, clouds drift and build into storms, and the sea meets a real horizon. There's no edge to the map and no loading screen at a border, because the world doesn't have one. All of it grows from a single seed.

The newest build is on the [releases page](https://github.com/jim-collier/slodworld2-game/releases), and one command installs it, as shown under [Installation](#installation).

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

- **Whole planets at real scale**. The presets run from a tiny comet and small moons like Deimos and Mimas up through the Moon, Mercury, Earth, and Jupiter, each at its true radius. You can walk all the way around any of them.

- **Every world is different**. Terrain, biomes, and weather grow from a seed, so a world is endless and still the same every time it's opened. A new world rolls a fresh seed, or you can paste one in. Any saved world's seed can be copied out as a short code, and a friend who opens it gets the same planet.

- There are continents and coastlines, rolling hills, and clustered mountain ranges. The biome underfoot comes from the local temperature and humidity, from prairie and forest to jungle, desert, tundra, and snow.

- **A living sky**. Sunrise and sunset colors come from real light scattering. Clouds gather into storms, and rain and snow fall only under the clouds you can see. Thunder arrives late from a distant strike. Fog pools in the valleys at dawn and burns off as the sun climbs.

- **Real oceans**. The sea meets the horizon correctly from the ground and from orbit, with reflections, a sun glint, shallows you can see the bottom of, and shoreline foam.

- Dense grassland waves in the wind and fades into the distance.

- **Sound with no sample files**. Wind, rain, surf, and footsteps are synthesized live and follow the physics of the world. Thin air is a whisper, vacuum is silent, and going underwater muffles everything.

- **Endless generated music**. A bowed string orchestra composes its own soundtrack as you play, in songs of about 4 minutes that run into each other and never repeat. Now and then a song plays on soft synth pads instead. A chase or a storm brings faster chord changes and bigger swells, and settling down eases it back.

- **On foot**. Walk, run, and double jump. Gravity comes from the planet's size, so a jump on a comet floats 30 meters up and Jupiter slows you to a walk.

- **Fly to orbit and back**. The craft has real lift and drag in the air and thrusters in space. Auto mode coordinates every turn and levels the craft when the mouse is let go. Manual mode hands over every surface, and pulled too hard the view grays out or the wings come off. Time warp speeds up long arcs.

- Fly with the mouse, a joystick, or a game pad, and pick an F-18 style head-up display, a simple game layout, or a cartoon dashboard.

- **Unlimited saved worlds**. Create, name, search, rename, and delete as many as you like. Each one is a small file you can edit by hand.

- **Lean by design**. The whole game is one executable of about 10 MB. There's no game engine underneath it and no closed-source dependency.

It doesn't have goals, combat, building, or multiplayer yet. For now it's a place to explore. Inhabitants and cities, inventory and crafting, vehicles, and digging underground are on the roadmap.

## Requirements

- 64-bit Linux or Windows 10 and newer. Debian and Ubuntu are the tested distributions. macOS is planned.

- A GPU that supports Vulkan, with current drivers. Development targets a discrete card in the class of an NVIDIA RTX 3060. Older hardware may work at lower settings.

- 16 GB of RAM, or 32 GB recommended. The game itself peaks at about 300 MB on Jupiter, the largest world.

## Installation

This is a beta. There's a whole world to explore, but nothing to do in it yet. Saved worlds keep their format on a best-effort basis until 1.0.0. What's in each build is listed in [changelog.md](changelog.md).

### Packages and installers

Each [release](https://github.com/jim-collier/slodworld2-game/releases) has a .deb and an .rpm for Linux and a setup .exe for Windows, each for x86_64 and ARM64. The bare program is there too, for anyone who would rather not install anything. Checksums are in `SHA256SUMS` beside them.

### Install scripts

One command downloads the newest release, checks its sha256, and installs it. It installs under your home folder and doesn't need root. It says what it's about to do and asks first, and it does nothing when the copy you have is already current. Add `--help`, or `-Help` in PowerShell, for the few things you can change.

Linux and WSL:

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
| Windows | `%LOCALAPPDATA%\Programs\` | Start Menu, and the install dir on PATH | `%ProgramFiles%\`      | Start Menu, for all users

## Running

Start it from the launcher, or run `slodworld2`. It opens in a borderless window at the screen's own resolution. `slodworld2 --help` lists the flags, and these are the most useful:

~~~text
--windowed           decorated window instead of borderless
--width / --height   window size in windowed mode
--vsync / --no-vsync force vsync on or off
--planet <name>      spawn a preset planet, skipping straight in with --play
--version            the version and build number, for a bug report
~~~

## Controls

| Action                     | Default
| :---                       | :---
| Walk and strafe            | E S D F, or the arrows
| Look, or steer in flight   | Mouse, after a click to take the cursor
| Jump / double jump         | Space
| Run                        | E with Left Shift, or tap E, then tap again and hold
| Crouch, a slow quiet walk  | Hold Left Ctrl
| Take off                   | T, or 3 quick jump taps
| Throttle / brake in flight | E / D, double tap E to hold full throttle
| Thrusters in flight        | A and G sideways
| Rudder                     | S / F
| Roll, in the Jr. or manual | W / R
| Cut engine and glide       | Left Ctrl, again to resume
| Leave flight               | B
| Level the craft in flight  | X
| Boost the thrusters        | Hold Left Shift in flight
| Zoom the view              | Wheel, click it to reset
| Look around while flying   | Hold right mouse
| Screenshot                 | F12 or Print Screen
| Menu / pause / back        | Esc
| Toggle FPS counter         | F1
| Toggle song info           | F2
| Pause the music            | Play/Pause media key
| Previous / next song       | Previous / Next track media keys
| Toggle debug readout       | F3

- Everything above except Esc, F1, and F3 can be rebound in Settings, to a key, a mouse button, the wheel, a pad button, or a joystick button.

- Each action has a column for each device. There are Righty, Southpaw, and Alternate keys, the mouse, a game pad, and a joystick. The Southpaw keys start on I, J, K, L and the keys around them, so either hand can take the mouse.

- The mouse, a joystick, a game pad, and the keys all work at once. A joystick or pad takes over the flying when its stick is pushed well off center, and a click of the mouse look button gives it back to the mouse.

- A game pad starts on the layout most flight and walking games give an Xbox pad. A jumps, Y flies, X cuts the engine, and Start pauses.

- Screenshots go in a `SlodWorld2` folder in your pictures folder.

## Settings and saved worlds

- Settings are saved in `~/.config/slodworld/config.shcl`, as `key: value` lines in [SHCL](https://github.com/yottacore/shcl). The game writes a setting there only when it differs from the default, so the file lists only what you changed. Comments you add are kept.

- Saved worlds are in `worlds/` beside it, one file each, in the same format.

- The first time a world opens, its terrain is built from the seed, which takes a few seconds on the biggest planets. A copy is kept in `~/.cache/slodworld/grids/`, or the local app data folder on Windows, so later opens skip that step. It's capped at about 160 MB and can be deleted at any time.

## Bug reports and support

Bug reports and ideas are welcome as [issues](https://github.com/jim-collier/slodworld2-game/issues). A good report has your OS, your GPU, and what `slodworld2 --version` prints, and a screenshot helps a lot for anything visual.

If SlödWorld II is fun to explore and you'd like to help it keep growing, you can sponsor it on [GitHub](https://github.com/sponsors/jim-collier) or [Ko-fi](https://ko-fi.com/jimcollier). A star on the repo helps people find it too.

## License

> Copyright © 2026 Jim Collier [ID: 2უNაɘ«҂թȹɤξπ๙¿ձϖ]<br />
> Proprietary. See [license.md](license.md).

The UI uses the [Ubuntu font](https://design.ubuntu.com/font) (© Canonical Ltd), under the Ubuntu Font Licence 1.0.

The stars on worlds with real names come from the public domain [Yale Bright Star Catalogue](https://cdsarc.cds.unistra.fr/viz-bin/cat/V/50), fifth revised edition (Hoffleit and Warren, 1991).

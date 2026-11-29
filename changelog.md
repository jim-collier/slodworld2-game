<!-- markdownlint-disable MD007 -- Unordered list indentation -->
<!-- markdownlint-disable MD010 -- No hard tabs -->
<!-- markdownlint-disable MD041 -- First line in a file should be a top-level heading -->
# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v1.0.0-beta.1 - 2026-11-08

### Notes

- This is the first beta. Whole worlds can be explored, and the flight and orbit model works and follows the physics. The game doesn't have any goals yet, so for now it's mostly a game engine. Flight, weather, terrain, and sound have changed a lot since the second alpha.

- Until 1.0.0, the format of saved worlds and the settings file may still change, and old files are read where possible.

- Builds are for Linux and Windows, on x86_64 and ARM64. On macOS and BSD the game can be built from source.

### Added

- The flight model is new. Lift, drag, and thrust follow the physics, and a turn holds the nose and pulls as hard as the air allows. A craft is unstable below flying speed, can stall and spin, and gets steadier in thick air. The rudder works in auto mode too, and rocket thrusters take over in a vacuum. A key cuts the engines so the craft can glide.

- The display lists orbit and escape speed only once the craft has reached it. An orbit that dips into the air decays, and the game counts the laps. A line ahead of the craft shows its path, and it stays solid until the last lap. While the craft climbs, a warning counts down to the orbit or the escape.

- Crashing is fatal. When the craft hits the ground or a mountain at speed, the screen says what happened to it and the gory details of why the pilot didn't survive. Then the game starts over.

- The 3 cockpit styles were redone. They're an F-18 style glass cockpit, a plain game layout, and a cartoon dashboard. All of them have a round compass, a 24 hour clock, a colored globe, and readouts that stay in place as the numbers change. The F-18 cockpit is tinted by the light outside.

- Joysticks and game pads are supported. Mouse buttons and the wheel can be bound, and so can a time warp key and a capture key.

- Time warp speeds up long arcs and orbits, and it has a sound of its own.

- Walking and jumping follow the physics. The ground is sticky, and tapping forward and then holding it runs. A jump chains into a double jump, and a triple jump takes off into flight. The player can crouch too. After an accidental launch, the suit eases a runner back down.

- Each player has their own time. A day on a fast planet is a real day, and each player has their own sun. The Meringue Line is the point where a planet's turn lets go of the player.

- The sky has stars from a catalog, the Milky Way, faint nebulae, and Andromeda. On worlds with real names, the other planets are where they'd be on that date. All of it fades into haze near the horizon, and it stays fixed while the planet turns under it.

- The aurora is shaped by the planet's magnetic field, and light shafts show through gaps in the clouds.

- The weather is global. A prevailing wind changes across the world, storm systems drift across it, and the clouds are drawn from a weather map. Clouds cast shadows, and the haze follows the weather.

- Worlds have lakes, rivers, and a water cycle. Water runs downhill into lakes and the sea. Ice forms where the climate is cold, and it gets thicker through a cold spell. Snow drifts and blows in the wind.

- There are more kinds of land. Big worlds have taller and more varied mountains, and there are jagged crests, rolling hills, high plains, and salt flats.

- Grass reacts to what's around it. The blades bend in the wind, which follows the shape of the ground, and they part around anything that walks through. Walking the same way over and over wears a dirt trail into it. Grass is drawn in blocks now, which costs far less.

- The sound mix was reworked. Rain, wind, thunder, surf, and footsteps are softer and darker, and a test keeps them that way.

- Rain and snow look more real, rainbows show up where the rain is, and lightning comes only from the kinds of cloud that make it.

- Exposure adjusts between dark ground at night and a sunlit salt flat, and the ground's colors match real surfaces.

- The list of worlds can be sorted, and deleting a world asks first. The game can clean up old worlds on its own, and it remembers the settings for that.

- The settings have tabs for Display, Movement, and Controls. The new settings are the window width and height, cloud shadow quality with an Automatic choice, ground bumps, and a vertical exaggeration scale.

- `--version` prints the version, a build number, and the copyright line. The main menu shows the same version and build in its corner. The build number counts the minutes from the start of 2000 to the commit, so 2 builds of the same source always agree.

- A build made between releases shows its date after the build number, in the local time of whoever's looking. Release builds don't show it.

- Windows builds have the usual file properties, which are the product name, version, publisher, and copyright. They already had an icon.

### Changed

- Earth is the default world. The game waits until the ground nearby is built before it drops the player in, so a new game no longer starts underwater, in rain, or in fog.

- Settings and saved worlds use SHCL 3 now. On the first start, the old settings file is kept as a backup, and then it's written again with every setting that can still be read. Each saved world is converted the next time it saves.

- The install scripts are now `install.bash` and `install.ps1` at the top of the repo. There's one per shell, and each one works out the operating system itself. By default they install under the home directory and don't need root. They do nothing when the installed copy is already current. They take `--release`, `--target`, `--yes`, `--help`, and `--version`, and the README's one-liners were changed to match.

- Each release now has the bare program for each platform beside the .deb, .rpm, and setup .exe, and the install scripts download that program. The packages are still the recommended way to install.

- The Windows installer and program are named `x86_64` instead of `x64`.

- Settings and world files are written to a temporary file first, so a crash during a save can't leave a half-written file.

## v1.0.0-alpha.2 - 2026-08-04

### Notes

- The game is the same as in the first alpha. This build was made so that prerelease builds install properly, which the first one couldn't do.

### Changed

- Prerelease builds are now marked as prereleases on the releases page, so an alpha won't be shown as the newest stable download once there's a stable one.

- The install scripts find the newest release themselves instead of following GitHub's "latest release" link. That link skips any release marked as a prerelease, so it pointed at nothing while an alpha was the only build.

- A release's notes are now the matching section of this file, instead of a line that points to it.

## v1.0.0-alpha.1 - 2026-08-04

### Notes

- This is the first public build. It's an alpha, so the world is there to explore and everything listed below works, but there's nothing to do in it yet. There aren't any inhabitants, inventory, crafting, or vehicles, and there are rough edges.

- Until 1.0.0, the format of saved worlds and the settings file may still change, and old files are read where possible.

- Builds are for Linux and Windows, on x86_64 and ARM64. On macOS and BSD the game can be built from source.

### Added

- Planets are full size, from a comet 2 km across up to Jupiter, and each one can be walked all the way around.

- The terrain is generated, with continents, hills, and clusters of mountain ranges, plus desert canyons and terraced ice cliffs. Biomes are picked by the local temperature and humidity.

- The sky is physically based. It has a day and night cycle, sunrise and sunset colors, and a fade from the ground to space.

- Clouds are volumetric, and the weather changes. Rain and snow fall only under the clouds overhead. Thunderstorms have lightning, and the thunder from a far strike comes late. A sunlit shower makes a rainbow, and valley fog pools at dawn and then burns off. During a storm spell, snow settles over cold country, and it melts in the calm afterward.

- Oceans meet the horizon correctly from the ground and from orbit. They have reflections, a sun glint, shallows that can be seen into, foam along the shore, and an underwater view. A world's sea starts as liquid, ice, or vapor, depending on its pressure and temperature.

- Dense, tufted grass waves in the wind and thins into the distance without popping.

- All of the sound is synthesized, and there aren't any sample files. Wind, rain, surf, thunder, and footsteps follow the world's physics. Thin air is a whisper, a vacuum is silent, and everything is muffled underwater.

- The music is generated without end. It drifts between eras of key, scale, tempo, and timbre, and it follows the action.

- First-person movement has walking, sprinting, a double jump, tapping to run, and ramp launches. Free flight works like an aircraft's, with lift, drag, and orbits, and a glowing trail shows the speed.

- The flight bar has a round compass, a grid reference, and an altitude readout.

- There's a main menu, a pause menu, and a settings dialog. Named worlds can be created, searched, renamed, and deleted, and there's no limit on how many. A world's seed shows as a short code that can be copied and shared.

- The configuration is layered [SHCL](https://github.com/jim-collier/shcl), which keeps comments, and the movement keys can be remapped.

- There are install scripts and packages. Linux gets `.deb` and `.rpm` packages, and Windows gets a self-contained installer that upgrades in place. Each one comes in both architectures, with checksums.

- The build, test, lint, profile, and release pipeline runs locally.

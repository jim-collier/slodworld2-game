<!-- markdownlint-disable MD007 -- Unordered list indentation -->
<!-- markdownlint-disable MD010 -- No hard tabs -->
<!-- markdownlint-disable MD041 -- First line in a file should be a top-level heading -->
# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
## vNEXT - DATE

### Notes

### Added

### Changed

### Removed

### Other work

-->

## v1.0.0-beta.2 - 2026-12-11

### Added

- The game can update itself. Under Settings, Updates, Check for updates makes the game look for a newer version each time it starts. It's off by default. Next major versions and Pre-release versions say which versions it takes, and both start off, so a beta player turns on Pre-release versions to get the next beta. With Prompt before installing on, the game asks first. Then it downloads the update, installs it, and restarts, and Resume playing puts you back where you left off. When the game was installed from a .deb, an .rpm, or the setup program, it only says that an update is out, since the OS would ask an admin to allow the install.

- The game can run on Linux as a headless server for one world, with `--server`. It has no window, graphics, or sound. `--world` names the saved world to serve, and `--new-world` makes a new one, with `--planet` and `--seed` if wanted. `--list-worlds` lists the saved worlds. By default the server listens on port 27260 and only takes players on its own machine, and `--port` and `--bind` change that. Only a copy of the game with the same build as the server can join.

- The server updates itself. It looks once a day at 03:00 by default, and the config file's `server-update-every` and `server-update-at` lines change that. When it's run with `--service` under a service manager, it exits once an update is installed, so the manager starts the new version on the same world. `--service-unit` prints a systemd unit that serves the world with the same flags.

- Players can join a server's world, from Join server on the main menu or with `--join` and the server's address. The world isn't saved on the player's machine. Other players on the server show up as figures in a suit, where they stand and facing the way they face.

- Advertise location, under Settings, Worlds, sets how closely players far away on a server can tell where you are, or Off for not at all. Players near enough to see you see you anyway.

- The menus and the settings screen work with a game pad. The d-pad or the left stick moves around, A presses or toggles, B goes back, and the bumpers step through the Settings tabs.

- F7, F8, and F9 go to the previous song, pause the music, and go to the next song, and so do the keyboard's media keys. They work in the menus too. On Linux and Windows the game is listed as a media player while its window has the focus, so a desktop that sends media keys only to media players sends them to the game as well.

- There's a Song info box, opened from the Sound tab or with F2, which shows what the music is playing. The song's name is on top. Under it the section, the chord with its numeral, and the key and mode each scroll from right to left in a row of their own. What's playing is a quarter of the way across, with what's been played to its left and what's coming to its right. Then the box shows the last and the next key change, the tuning, the tempo, the instruments, the vibrato, and the song's tradition, era, and mood. It has the same rows as the music player's small song info box.

- Every song has a made-up name, such as "The Heron Folds the Lantern", which is shown first in the Song info box. A song you go back to keeps its name.

- Flight has keys of its own, for a player whose mouse aims the nose. In flight E and D are forward and backward thrust, A and G are the side thrusters, S and F are the rudder, W and R are the roll, Left Ctrl is the engine cut, and B leaves flight. The Southpaw set is I, K, H, ;, J, L, U, O, Right Ctrl, and N. The up and down thrusters have rows with no keys yet.

- Left Shift boosts in flight, or Right Shift in the Southpaw set. While it's held, the thrusters push twice as hard and the engines heat up. From cold, 7 seconds of boost heat the engines up full, and 1 more second shuts them down for 5 seconds. Then they come back on by themselves. An Overheat bar shows the heat while the boost is held and while the engines cool. Through a shutdown the mode reads Glide or Drift, as it does with the engine cut.

- Settings, Controls has an Alternate column of keys after Southpaw, for a keypad or spare keys. The arrow keys start there. They walk and strafe on foot, and in flight they're forward and backward thrust and the rudder. C levels the craft.

- X levels the craft in flight, or the comma in the Southpaw set. A press rolls and pitches the craft level with the center of the planet without changing its heading, in space too. Moving the stick or pressing a rudder or roll key stops it.

- A game pad's 2 sticks and a joystick's stick can each be set to walk, look, fly, or push as the thrust keys do in flight. Picking a stick that another row has swaps the 2 rows. The rows are Move and Look on foot, and Stick, Push, and Look in flight, above the key rows on the Controls screen. To set one, pick a cell and then move the stick you want. Invert joystick, Invert gamepad flight, and Invert gamepad look flip up and down for a joystick flying, a pad flying, and a pad looking. Invert joystick starts on, so pulling a joystick back raises the nose. Invert up/down is now Invert mouse, and it flips only the mouse in flight.

- A pad's d-pad and a joystick's hat can be set on those rows too, and a joystick's hat looks around by default. A d-pad set on a row does only that row's job on its side, rather than its button jobs as well. On Windows a joystick's hat is read now, and on Linux it doesn't press the pad's d-pad anymore.

- The mouse can be set on the Look rows and the flight Stick row as well, in their Mouse cells. By default it looks around on foot and flies in flight. Set on the flight Look row, it looks around all the time. With its cell emptied on one side, it does nothing there.

- Cold coasts have fjords. A glacial valley runs down under the sea, and the sea fills it between steep walls. Saved worlds' ground changes near those coasts.

- Parts of the polar ice country have crevasses, which are narrow cracks tens of meters deep. Saved worlds' ground changes there.

- In canyon country on Earth-sized worlds, buttes and spires of rock stand on the canyon floors. Saved worlds' ground changes there.

- On Earth-sized worlds, old and worn mountain belts are ranges of rounded summits where the country is rugged. Saved worlds' ground changes there.

- The settings screen has a search box. Type part of a setting's name, or a word for it such as "fullscreen", and pick a match to go to it. Ctrl+F goes to the box from anywhere.

- Ctrl+F goes to the search field on the worlds screen too.

- The Display tab has a Borderless maximized window mode. It fills the desktop the way a maximized window does, so the taskbar or panels stay in view, and it takes effect at the next launch like the other modes.

- Joystick buttons can be bound to any action, in the joystick column of the Controls screen.

- On Windows a joystick that isn't an Xbox-style pad can fly the craft, as on Linux. Before, only its buttons were read.

- On Windows a PlayStation pad, either a DualShock 4 or a DualSense, works as a game pad, as on Linux. Each button does what the Xbox button in the same spot does. Before, Windows didn't see it as a pad.

- The Graphics tab has a Grass density setting. Lower picks draw fewer, wider blades, for a faster frame over grassland.

- The Graphics tab has a Cloud quality setting. Lower picks take fewer steps through the cloud deck, for a faster frame in flight and at large window sizes.

- The Graphics tab has a Render scale setting. Below 100%, the world is drawn smaller and scaled up to fill the window, for a faster frame at 4K or on a slow card. The HUD and menus stay sharp.

- The Graphics tab has an FPS target setting, which is 60 by default. The FPS counter turns green at or above it and red below it.

- The Graphics tab has a Frame rate cap setting, which is off by default. It limits the frame rate to the number you pick. When it's turned on, it starts a few frames under your display's refresh rate, so a variable refresh display, such as G-Sync or FreeSync, stays inside its range. Under a cap lower than the FPS target, the FPS counter and the automatic step-down judge frames by the cap.

- The Graphics tab has a Performance profile, with Highest, High, Medium, Low, and Custom. A profile sets Cloud shadows, Grass density, Cloud quality, and Render scale together. A row that's changed under a profile is saved with that profile and marked with a `*`, and your Custom values don't change. The Automatic switch is on by default. It picks the profile for your machine, and it steps the profile down for the session when frames can't keep up with the FPS target.

- With a profile picked by hand, the game offers at launch to move it down a level after a slow run, or up a level after a run with plenty to spare.

- The game has anti-aliasing now, so the edges of the ground, the grass, and the hills against the sky don't stair-step or crawl anymore. Grass at dusk looks a little lighter, since the dark gaps that flickered between blades are smoothed over. The smoothing follows each blade as it sways in the wind, as well as the camera's motion.

- The sun has a lens flare. Looking toward the sun brings out a glow and a starburst around it, and a string of faint colored ghosts across the view. A sun dimmed by haze flares less, and terrain or thick cloud in front of it puts the flare out.

- There's a third craft, the Scooty Puff Sr. It hovers like the Jr., pushes twice as hard, and goes twice as fast through the air. On Automatic it's the craft on worlds heavier than the Moon, up to Mercury.

- Settings rows have tips. Rest the pointer or the keyboard focus on a row, and a tip says what the row does where its name can't. While the value differs from the default, the tip gives both.

- The cleanup screen and the Worlds tab's launch cleanup have a Worlds with legacy seeds switch. When it's on, the cleanup also deletes every world made before the game last changed how it builds a world from its seed, since that world's ground doesn't come out the way it did anymore. Each world now records how it was built, and every world so far counts as current.

- Settings has a Sound tab, with Volume and the Music, Environment, and Sound effects sliders under it. Volume moved there from Display. Environment is the weather, the surf, and the sound under water. Sound effects are your steps, flight, the craft, and the time warp. Before, the music could only be set by the config file's `music-volume` line. It now starts at 70%.

### Changed

- When Settings is opened again within 3 minutes of closing it, it goes back to the tab, the scroll position, and the control it was left on. After longer than that, it opens on the first tab.

- The Meringue Line shows an arrow after the unit, pointing down under the line and up past it, in place of a minus or plus before the number.

- With Nose target everywhere on, a sharp turn rolls toward the nose target. It rolls to 90 degrees while the target is above the horizon, and on over as the target goes below. Before, only the stick set the bank, and a target below the horizon only pushed the nose down.

- The roll keys roll the fighter in auto mode too. Before, they rolled it only in manual mode.

- A Scooty Puff's roll keys build the roll up over about a second, and letting go brakes it over about as long, so the roll runs on a little before it stops. Before, the roll started and stopped at once.

- On foot a click of a pad's left stick flies, as Y does. Before, it ran until the stick was let go. The right bumper still runs.

- In flight a pad's left stick turns the craft less for a small push, and as much as before at a full push.

- Cloud shadows doesn't have an Automatic pick anymore, and it defaults to Normal. Stepping down while frames run slow moved to the performance profile's Automatic switch, which steps down Grass density and Cloud quality too.

- The music plays at full volume while the game is paused and in the menus and settings. The other sounds are still quieter there.

- The config file has a line for every setting. A setting you haven't changed is a comment that shows its default, and the game updates those comments when a new version adds a setting or changes a default. A setting set back to its default goes back to a comment. Before, its line was taken out, and an empty file was deleted. The bindings block lists every binding the same way, and a key you changed is written in place. Before, the block showed only what you changed, and any change wrote every right-hand key.

- On a game pad in flight, a click of the left stick levels the craft, as X does. The d-pad's left leaves flight onto a ballistic arc, and its right cuts the engine. Holding Y looks straight back, and so does holding Q, or P in the Southpaw set. Before, the click and Y left flight, X cut the engine, and the d-pad's left and right were the side thrusters. On an arc, a click still flies again.

- In flight a double tap on any thrust key runs it at full until the next press of a thrust key or an engine cut. Before, only forward thrust did that. A press of the d-pad's up or down fires its thruster without ending a double tap's full throttle, forward or back.

- A takeoff points the nose a little over the horizon, in the direction you're looking, and the view comes around onto the nose over about 2 seconds, so full throttle right away climbs clear of the ground. Before, the nose went where you looked, so looking down flew into the ground and looking up stalled.

- Off the throttle, a takeoff lifts the fighter slowly to about 20 feet, and in auto mode it hovers there, rocking a little as the wind pushes it along. Before, it hung where it started, and then the nose sagged and it moved off a meter up.

- With Nose target everywhere on, the nose catches up with the nose target and the craft rolls out level onto it. Before, the nose never caught a target pushed far out, and the craft circled for good. On Deimos at speed it could then stall and roll onto its back.

- With Nose target everywhere on, when the nose target is let go more than 3 quarters of the way to the side edge of the screen, the craft turns half way around at 3 quarters and all the way around at the edge. Then it rolls out and flies straight.

- On a world lighter than the Moon, such as Deimos or Mimas, walking strides are about the Moon's, and a walk over bumps stays close to the ground. Before, a walk on Deimos leapt about 12 m a step on level ground, and up to 6 s and 30 m over bumps. Running strides haven't changed.

- The music is louder at the top of its slider. At 100% a song plays about as loud as other music, such as a game's, a CD's, or a streamed song's. Music in Settings starts at 70%, about 2 dB over where 55% was against the other sounds. A `music-volume` line set by hand plays about 5 dB louder than before. The other sounds are up to 2 dB louder, since the mix is only squeezed near full scale now.

- Escape does nothing at the top of the main menu and on the launch load screen, where it used to quit. Quit on the main menu is still the way out. Escape on the pause menu still resumes.

- A double tap on a walking key keeps walking that way after the key is let go, and 2 keys double tapped together both keep going. A run or crouch held during the double tap stays on. The next press of a walking key stops it. Tapping forward and then holding it doesn't run anymore, so the run key is the only way to run.

- The walking keys moved under the hand that's off the mouse. E, D, S, and F walk and strafe, Left Shift runs, Space jumps, Left Ctrl crouches, and T flies. The Southpaw set is I, K, J, L, Right Shift, Space, Right Ctrl, and Y. The time warp is on B, or H in the Southpaw set, and a pad's Back button still works it. In flight B leaves flight and H thrusts left, and on an arc they work the time warp. A key your config file already set doesn't change.

- In flight the walking keys that aren't flight keys do nothing, so Space, Left Ctrl, and a pad's A button don't work the up and down thrusters anymore. F doesn't leave flight anymore. B does, and on a pad the d-pad's left does.

- The Main controller setting is gone. The mouse, a joystick, a game pad, and the keys all work at once. A joystick or pad takes the stick when one of its sticks is pushed well off center or one of its buttons is pressed, and a click of any mouse button or a quick move of the mouse gives it back to the mouse. A joystick that was moved or clicked in the last few seconds keeps it, so the mouse only looks around beside it. A short line on screen says which device has the stick, and the game remembers it for the next run. A pad's triggers work the throttle in flight whichever device has the stick, and they do nothing on foot.

- A pad and a joystick both walk on foot, whichever has the stick. A joystick walks forward and back, and turns when it's pushed to the side. A pad's right stick looks around.

- A pad's buttons start on the layout that flight and walking games usually give an Xbox pad. On foot A jumps, the left bumper crouches, the right bumper runs, Y and a click of the left stick fly, Back is the time warp, and the d-pad strafes. Start pauses. In flight the bumpers are the rudder, rather than the roll keys. A button or key can be bound to an on-foot action and a flight action at once.

- A pad's left stick and a joystick walk slower when they're pushed part of the way. Before, any push past the dead zone was a full walk.

- A pad flies every craft the same way. The left stick is the stick, the right stick looks around, the bumpers are the rudder, and the triggers are forward and backward thrust. In flight the d-pad's up and down are the up and down thrusters. A click of the right stick puts the look back on the nose. The zoom doesn't have pad buttons now.

- A pad's triggers can be rebound. They start in the Controller cells of Forward thrust and Backward thrust, and a squeeze binds one while a cell is waiting.

- A turn from the stick or the mouse banks a moving Scooty Puff by itself, so the pull stays straight down through the seat. At a standstill it only yaws, as before.

- On Linux an Xbox pad over Bluetooth looks around with its right stick, and that stick can be set on the Controls screen. Its triggers work too. Before, its right stick did nothing, and moving it worked the triggers.

- A pad button or a joystick button can be bound on the Controls screen. Before, its cell waited and never took the press. The pad button bound to Fly toggles flight too, which it didn't do before.

- The main menu's background stands on a hill on Deimos, in the low light just after sunrise, over a valley that falls at least 8 degrees in sight past the grass in front. The clouds and grass move, and the wind can be heard. The view turns so the valley shows to one side of the menu. Its sky has the same date every launch, so the view is there on any day, and with the terrain exaggeration at 1.5 or more it looks down over the deepest valley it can find. Before, the background orbited the planet. A first launch, or one after an update that changes the ground, comes up several seconds sooner, since a small world's ground takes a fraction of a second to build where Earth's took seconds.

- After Save and exit to main menu, the menu's background is the same one as at launch, rather than the world you left. Continue opens the world again behind the load screen.

- The indicator style setting is now Flight display, with 2 picks, Game mode and Craft's HUD. Game mode is the default. With Craft's HUD, both Scooty Puffs fly with a dashboard, and the fighter flies with its F-18 glass. The fighter is listed as the F/A-18 Space Force edition.

- The Scooty Puff Jr.'s readouts fit a craft that gravity doesn't pull, with Drift for a cut engine and no Freefall while its repulsor keeps it up.

- The Display tab's Window mode picks read "Borderless full-screen window" and "Borderless maximized window". The words in the config file haven't changed.

- Ctrl+PageDown and Ctrl+Tab step to the next settings tab, and Ctrl+PageUp and Ctrl+Shift+Tab step to the one before, from anywhere on the screen.

- The settings tabs run down the left side. Controls always lists its General and Flight tabs indented under it, and picking Controls opens General.

- Every menu's panel is darker and more opaque, and the settings panel stays the same size from tab to tab.

- Menu text stays at the size your UI scale gives it. A list too long for the window scrolls, by the wheel, the scroll bar, or the keyboard, where its text used to shrink to fit. At a big UI scale the menus widen with the text, and a long label is cut short with its tip showing it whole. The tab names don't run together anymore.

- The world cleanup limits read `Older than days`, `Played fewer than times`, and `Played less than minutes`. Their tips say what 0 does.

- Settings has a Graphics tab. Vsync and cloud shadows moved there from Display.

- Automatic and Performance profile are the first rows on the Graphics tab. A profile shows only its name, and the row's tip names an example machine for each one.

- A picker's value is centered between its 2 arrows.

- A key that's already held when the game window takes the focus doesn't count as a fresh press anymore. Before, a quick Down could step the main menu 2 rows, so Down Down Enter could quit the game.

- The music waits for the main menu to show at launch. It used to start while the load screen was still up.

- The main menu shows as soon as the load screen is done. Its first frame used to build the weather over the whole world, which froze the last load screen frame for seconds. That build now runs with the world's own build behind the load screen, spread over several cores, and so does a new or loaded world's.

- The load screen comes down sooner, at launch and whenever a world opens. While it's up, the ground streams in on more cores and isn't limited to the small share a frame sends to the card in play. Save and exit to main menu also skips the search for the title screen's spot, which was found at launch.

- On a computer with more than 8 cores, the ground streams in on half of them, where it used to stop at 4. A world's build and its weather use half of them too, where they used to stop at 8.

- Ground you come back to shows sooner, since it isn't built again. What the game built is kept in RAM, up to a quarter of what's free and never over 4 GB, and it's given back when other programs need it.

- On Linux under X11 the Borderless window goes fullscreen as soon as it shows. A slow first frame used to leave it at the desktop's work area, under a dock or panel, until that frame ended.

- At a big UI scale on a small screen, Settings opened on a tab low in its list, such as Flight, shows that tab's name. It used to start below the view.

- Cloud shadows at Normal redraws its map every second frame, at the same size, for about half the frame time it took.

- Cloud shadows at High redraws a third of its map each frame, for about a third of the frame time it took.

- In a window taller than 1080p, the cloud deck and the valley fog take steps no finer than at 1080p, so they cost about 30% less at 3440x1440.

- Grass behind the camera and off to the sides isn't drawn anymore, which about halves what the blades cost a frame over grassland.

- Ground hidden behind nearer ground isn't shaded anymore, which about halves what the ground costs a frame.

- A screen's action row, such as Cancel, Apply, and OK under Settings, stays a full row high when the rows above it tighten. Its buttons used to shrink to the height of their text, which ran into the outline.

- Play doesn't drop a frame every 2 seconds anymore, with or without a game pad. The look for a newly plugged-in pad or joystick runs on a thread of its own. It used to freeze the frame for 20 to 70 ms each time.

- The look for where a rainbow can stand runs on a thread of its own. It took up to about half a millisecond a frame on Earth, mostly in a fast descent.

- In flight, free look on the right mouse button goes all the way around either way, and up over the top. It used to stop short of straight back, and of straight up or down.

- Clear ice on a frozen sea or lake is flat, with no wavy lines in it. Its cracks are sharp and run straight, meet at angles, and can be seen going down into the ice. Before, they wandered like frozen ripples.

### Other work

- A 4x4 for one, the Razorback, has been built, but it's turned off in this build until its new model is done.

- The settings screen's tabs, groups, and rows, with their labels and tips, are listed in a data file built into the game. Tests check that it names every setting once and that each row comes back the same after a save and a reload.

- Debug builds compile the libraries they depend on with full optimization, and the game's own code with light optimization, so the tests run several times faster.

- A build with no optimization says so on the title screen, above the version, and at the end of the debug info, with `Not optimized, runs slowly`. The log's first lines give the version and the build's profile and optimization level.

- Debug builds draw without the Vulkan validation layer, which took most of each frame. `WGPU_VALIDATION=1` turns it back on.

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

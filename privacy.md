<!-- markdownlint-disable MD041 -- First line in a file should be a top-level heading -->

<!-- TOC ignore:true -->
# Privacy policy

Last updated: December 21, 2026

SlödWorld II doesn't collect or share any information about anyone who plays it, children included. It has no accounts, ads, analytics, telemetry, or crash reports. It sends nothing to anyone unless update checks are turned on, or you join a multiplayer server.

## What stays on your device

The game saves only these things, and only on your own device:

- Your settings, including your username.

- The worlds that you save.

- How fast the last run drew, so the next launch can offer a faster or richer performance profile.

- The terrain built for each world, so the world opens faster the next time.

- The time of the last update check, and while an update is in progress, the downloaded update.

- The screenshots that you take.

Your settings, saved worlds, and update check times are in the settings folder. The SlödWorld II music player shares that folder, and its files and folders have names that start with `player`. The terrain and updates are in the cache folder, and you can delete it at any time. Screenshots go in a `SlodWorld2` folder, inside your pictures folder.

| OS      | Settings folder                            | Cache folder
| :---    | :---                                       | :---
| Linux   | `~/.config/slodworld/`                     | `~/.cache/slodworld/`
| macOS   | `~/Library/Application Support/slodworld/` | `~/Library/Caches/slodworld/`
| Windows | `%APPDATA%\slodworld\`                     | `%LOCALAPPDATA%\slodworld\`

## When the game goes online

The game goes online only to check for updates, and to play on a multiplayer server that you join.

### Update checks

The game checks for updates only if checking is turned on in the Updates tab. It's off by default. A server checks for its own updates by default, and its settings can turn that off.

A check downloads the list of releases from GitHub, and then a new version if there is one. It sends nothing about you, your settings, or your worlds. GitHub sees what any website sees, such as your IP address and the time. [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) covers what GitHub does with that. When you download the game from GitHub or an app store, that company's privacy policy applies.

### Multiplayer

The game connects to a server only when you join one, from the Join server screen or with `--join`.

- While you're joined, the game sends the server your username, where you are in the world, and the chat lines that you send. The server passes them on to the other players.

- The person who runs the server can see your IP address. The server's log shows your IP address, your username, and your chat lines, and it may keep them. What that person does with them is up to them, and this policy doesn't cover it.

- Nothing from a joined world is saved on your device.

- A server that you run tells the players who join it your time zone, so that their clocks can show your local time. It listens only on your own machine, unless it's started with `--bind`.

## Uninstalling

Uninstalling removes the program. Your settings, saved worlds, cache, and screenshots stay, so a later install finds them. To remove them too, delete the folders in the table above, and the `SlodWorld2` folder inside your pictures folder. If the music player is installed, keep the files and folders in the settings folder whose names start with `player`.

## Changes

A change to this policy is posted here, with a new date at the top. Past versions are in this repo's history.

## Contact

Send questions to [privacy-slodworld2@yottacore.com](mailto:privacy-slodworld2@yottacore.com), or post them on the [issues page](https://github.com/jim-collier/slodworld2-game/issues).

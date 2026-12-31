# BiscayneMP 0.2.15 preview

[Download the Windows test build](https://github.com/P1utoA1/BiscayneMP/releases/tag/v0.2.15)

## Join Life In Miami City

1. Download **BiscayneMP-0.2.15-win-x64.zip** and extract the whole ZIP into a new folder.
2. Install the [.NET 9 Desktop Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/9.0) if Windows requests it. Bring your own compatible GTA VI files and Tequila, Vodka, or Vodka Continued runtime.
3. Open **BiscayneLauncher.exe**. In **Installations**, enter your own player name and choose your runtime and game executable.
4. In **Play**, wait for **Life In Miami City** to show **Online**, then choose **Join multiplayer**. Keep BiscayneMP open while the game runs. Windowed or borderless mode is needed for its chat and F8 overlay.
5. Once in the world, press **T** and enter **/players**. **/** opens command chat. **F8**, Escape, or the **X** closes the BiscayneMP server panel.

Friends can join over the internet without sharing Wi-Fi or entering the host's local IP. The host PC must keep the Miami server and public tunnel running. If the listing shows Offline, wait for the host to start and refresh. After a server restart, use F8 → **Reconnect** in the open game.

## Check the fixes

- Open **/character**, remove glasses with **None**, save, close the creator, then reopen it. The glasses should stay off. Try one clothing piece and one face choice and confirm each preview changes before saving.
- Try changing several body sliders in both directions, save, close the creator, and reopen it. A paired morph should not change shape unless both game controls are available, and a save/reopen should not accumulate shape changes.
- Load into Online, try basic unarmed attacks against an NPC, then use the pause-menu Save only after leaving BiscayneMP. While a BiscayneMP replacement player ped is active, the plugin blocks story autosaves and pause-menu saves.
- If you get a player down to zero health, check that the player respawns once. The server health is applied on a change instead of being forced to zero on every frame.
- Watch a nearby player stand and move. Their replica should not independently react like an ambient NPC. Position snapshots are relayed at about 30 updates per second.
- Open **Biscayne Administration → World settings** to set Traffic or Pedestrians from 0–100 and Police response to on/off/default. The same options are stored in `biscayne-server/server-settings.json` on the host.
- Put your own video/audio in `%LOCALAPPDATA%\BiscayneMP\loading-screen`, set the filenames in `config.json`, and launch a game session. On the first run, existing files are copied there from the install folder. The overlay follows the game's loading bit, pauses and resumes the media at the same position when a recognized interactive state appears, and restores the game's previous mute state when it hides. Missing or unreadable audio will not silence game audio. Playback errors are written to `%LOCALAPPDATA%\BiscayneMP\logs\loading-screen.log`.

## What changed

- Remote player replicas now block ambient AI events, avoiding NPC-like attacks from an idle remote player.
- Zero health is applied once per server health transition, so the game can complete its own respawn instead of being forced back into the Wasted state every frame.
- Position snapshots and client sends now run at roughly 30 Hz, with a shorter replica creation delay and less vertical-position smoothing.
- The character creator resets stale preview state on reopen. Paired body controls are applied as one change, so an unavailable half does not leave an oversized partial morph, and the client no longer rewrites shape values on a timer.
- Player model changes now use the game's own `VI_CHANGE_PLAYER_PED` flag order, restore the default unarmed setup, and hold story autosaves plus pause-menu saves while a custom Online ped is active.
- The loading overlay uses a visual-only video surface and a separate audio player. The old second `MediaElement` painted black over the video. Audio muting starts only after the chosen track opens, and its original mute state is restored immediately when loading ends or the game loses focus.
- User loading media and config are kept in `%LOCALAPPDATA%\BiscayneMP\loading-screen` across launcher updates. A playback log now records missing files and decoder failures.
- Server settings expose traffic, pedestrian, clock, weather, and police-response options. `server-settings.example.json` and `SERVER-SETTINGS.md` are included with the download.
- The in-app updater accepts those two new root files and continues to validate the package paths and checksum.

The Rust client/server and Windows launcher build still needs a live game session to verify the reported combat, morph, loading-video, and audio behavior. NPCs/traffic, movement and combat animations, voice, object interactions, and vehicle modifications are not fully replicated across clients. Not every item in the game catalog fits every model.

The public download contains compiled client files, UI assets, sample server settings, and dependency notices. It excludes saved characters, profiles, credentials, server data, and private source. Each player should use their own launcher profile and profile key.

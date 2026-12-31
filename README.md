# BiscayneMP 0.2.14 preview

[Download the Windows test build](https://github.com/P1utoA1/BiscayneMP/releases/tag/v0.2.14)

## Join Life In Miami City

1. Download **BiscayneMP-0.2.14-win-x64.zip** and extract the whole ZIP into a new folder.
2. Install the [.NET 9 Desktop Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/9.0) if Windows requests it. Bring your own compatible GTA VI files and Tequila, Vodka, or Vodka Continued runtime.
3. Open **BiscayneLauncher.exe**. In **Installations**, enter your own player name and choose your runtime and game executable.
4. In **Play**, wait for **Life In Miami City** to show **Online**, then choose **Join multiplayer**. Keep BiscayneMP open while the game runs. Windowed or borderless mode is needed for its chat and F8 overlay.
5. Once in the world, press **T** and enter **/players**. **/** opens command chat. **F8**, Escape, or the **X** closes the BiscayneMP server panel.

Friends can join over the internet without sharing Wi-Fi or entering the host's local IP. The host PC must keep the Miami server and public tunnel running. If the listing shows Offline, wait for the host to start and refresh. After a server restart, use F8 → **Reconnect** in the open game.

## Check the fixes

- Open **/character**, remove glasses with **None**, save, close the creator, then reopen it. The glasses should stay off. Try one clothing piece and one face choice and confirm each preview changes before saving.
- Try changing several wardrobe pieces and saving. Appearance updates are applied in small batches; the server still confirms the durable save before the creator closes.
- If you get a player down to zero health, check that the player respawns once. The server health is applied on a change instead of being forced to zero on every frame.
- Watch a nearby player stand and move. Their replica should not independently react like an ambient NPC. Position snapshots are relayed at about 30 updates per second.
- Open **Biscayne Administration → World settings** to set Traffic or Pedestrians from 0–100 and Police response to on/off/default. The same options are stored in `biscayne-server/server-settings.json` on the host.
- Put your own video/audio in `resources/loading-screen`, set the filenames in `config.json`, and launch a game session. The overlay follows the game's loading bit, pauses when a recognized interactive state appears, and restores the game's previous mute state immediately when it hides. Missing or unreadable custom audio will not silence game audio.

## What changed

- Remote player replicas now block ambient AI events, avoiding NPC-like attacks from an idle remote player.
- Zero health is applied once per server health transition, so the game can complete its own respawn instead of being forced back into the Wasted state every frame.
- Position snapshots and client sends now run at roughly 30 Hz, with a shorter replica creation delay and less vertical-position smoothing.
- The character creator removes saved stock accessories when a wardrobe category is set to None. Preview changes are processed in small batches to reduce the wait before saving.
- The loading overlay checks the game-state bit flags instead of requiring the whole state to equal one exact value. Video and audio file names remain editable in the loading-screen config.
- Loading audio now restores each game's original mute setting on the same Windows output device where it was captured, including when the output device changes during loading. Invalid or failed custom audio leaves game audio available.
- Server settings expose traffic, pedestrian, clock, weather, and police-response options. `server-settings.example.json` and `SERVER-SETTINGS.md` are included with the download.
- The in-app updater accepts those two new root files and continues to validate the package paths and checksum.

The Rust client/server and Windows launcher compile in this build. A live solo game check and a two-client internet session are still needed to verify combat, respawn, player placement, wardrobe appearance, loading media, and audio behavior. NPCs/traffic, movement and combat animations, voice, object interactions, and vehicle modifications are not fully replicated across clients. Not every item in the game catalog fits every model.

The public download contains compiled client files, UI assets, sample server settings, and dependency notices. It excludes saved characters, profiles, credentials, server data, and private source. Each player should use their own launcher profile and profile key.

# BiscayneMP 0.2.10 preview

[Download the Windows test build](https://github.com/P1utoA1/BiscayneMP/releases/tag/v0.2.10)

## Join Life In Miami City

1. Download **BiscayneMP-0.2.10-win-x64.zip** and extract the entire ZIP into a new folder. Do not run it inside the ZIP or mix it with an older build.
2. Install the [.NET 9 Desktop Runtime, Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/9.0) if Windows asks for it. You need your own compatible game installation and Tequila, Vodka, or Vodka Continued runtime. These are not included.
3. Open **BiscayneLauncher.exe**. Open **Installations**, enter your own player name, and select your runtime executable and game executable using Browse. The runtime buttons can find common installations; Browse works for other locations.
4. Go to **Play**, wait for **Life In Miami City** to show **Online**, and click **Join multiplayer**. Leave BiscayneMP open while the game runs. Use windowed or borderless mode for chat and F8.
5. Wait for the world to load and the Online connection confirmation. Press **T**, type **/players**, and confirm both players appear. **/** opens chat ready for a command. **F8** opens the server menu; F8, Escape, or X closes it.

Friends do not need to run a server, enter the owner's local IP, or share the same Wi-Fi. The server owner must leave the host PC and Miami host running. This preview uses a temporary public tunnel; the launcher looks up its current address. If Offline appears, wait for the host to finish starting and refresh. After a restart, use F8 > Reconnect while keeping the game open.

## Character checks for this preview

- Open chat and enter **/character**. Choose Custom, change a face preset, skin tone, and a clothing piece separately, allowing each to load. Check that each change appears on the preview.
- Try a clothing color, a body slider, and an accessory. Save after the preview has loaded. A failed appearance item now blocks saving and identifies its slot instead of silently saving a look that did not load. Change the failed selection or close without saving.
- Have your friend stand nearby and check your saved appearance. Rejoin, and check that your character and position return. Finally have the owner restart the server while both games stay open and reconnect.
- Ready-made characters remain an alternative for testing movement, chat, and reconnect while custom appearance is being verified.

## What changed

- Clothing keys are built by the game for the actual character body, with game-build and function checks, instead of being guessed from a model list.
- Custom cosmetics request a whole-look refresh after applying; complete ready-made outfit keys survive saving.
- Preview completion is checked before saving. Failed selections are retained for correction and reported rather than silently removed.
- Idle mouse-wheel input no longer snaps the creator's selected row.
- Tequila discovery and support are included, along with the current launcher and client improvements since 0.2.7.
- Nearby player movement and appearance snapshots are sent at 20 updates per second. Player vehicle model, seat, and position are relayed so the other client can show the player seated in a matching vehicle.
- The server relays nearby player damage against remote player replicas and sends the resulting player health back to the owner.
- The launcher checks the latest public release and offers an in-app update button. It verifies the release ZIP against its SHA-256 file, installs it beside the current launcher, and reopens the app.

The build and resource load pass. The new vehicle and damage paths have not been confirmed in two live clients yet. Weather and clock values continue to come from the server. Ambient NPCs and traffic, player animations and emotes, object interactions, and vehicle modifications are not yet fully replicated; the clients can still show different engine-created world activity. Not every clothing or face item fits every character. Custom item-key integration supports the checked game build 1.0.2.1 and refuses unknown builds instead of calling mismatched game functions.

The public download contains compiled client files, UI assets, and dependency notices. Server saves, credentials, and private framework source are not included. Each player keeps their own launcher profile on their PC; do not copy another player's settings or profile keys.


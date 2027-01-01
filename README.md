# BiscayneMP 0.2.17

[Download the Windows client](https://github.com/P1utoA1/BiscayneMP/releases/tag/v0.2.17)

## What changed

- Movement updates and the player roster now use separate send rates. Position and appearance updates remain on the high-rate movement path; the roster refreshes once per second.
- The server sends a five-second heartbeat and estimates round-trip time and clock offset. Client movement interpolation adapts within a 33–100 ms window.
- Character saves and position checkpoints use bounded ordered workers, keeping disk writes out of the simulation loop and returning save errors to the client.
- Optional diagnostics now include per-resource and per-event duration percentiles.
- Added typed BiscayneMP runtime contracts for entity transforms, synchronized actions, and audio. These contracts document adapter boundaries; they do not add missing game or launcher APIs.

## Install and join

1. Extract the ZIP into a new folder.
2. Install the [.NET 9 Desktop Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/9.0) if Windows asks for it. Use your own compatible GTA VI files and Tequila, Vodka, or Vodka Continued runtime.
3. Open `BiscayneLauncher.exe`, set your player name and game/runtime in **Installations**, then choose **Life In Miami City** and **Join multiplayer**.
4. Keep BiscayneMP open while the game runs. In the world, press **T** and enter `/players`; **/** opens command chat and **F8** opens the server panel.

The server and each client need matching protocol 3 builds. Players on older 0.2.16 builds cannot join a 0.2.17 server.

## What still needs live testing

This package has been built, but gameplay, multiplayer timing, character saves, combat, loading media, and audio have not been verified in a live game. The runtime contracts are not a concrete game adapter: combat synchronization, NPC/world ownership, voice capture/playback, and universal loading-screen interception are not claimed as working. Movement still uses TCP, so packet loss or head-of-line blocking can add delay.

The client download does not contain private source, saved characters, profile credentials, or server data. The host needs the matching server build; each player should use their own launcher profile and key.

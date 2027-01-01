# BiscayneMP 0.2.18

[Download the Windows client](https://github.com/P1utoA1/BiscayneMP/releases/tag/v0.2.18)

## BiscayneMP multiplayer

BiscayneMP owns the launcher, Life In Miami City server, relay, protocol, client plugin, resources, and join flow. Joining from BiscayneMP connects to a BiscayneMP server; it does not launch or join a SixM server.

SixM is available only for optional browser account sign-in. BiscayneMP character and position saves are currently keyed to the local BiscayneMP profile. They are not yet linked to the SixM account or synced across devices.

## Install and join

1. Download and extract the ZIP into a new folder.
2. Install the [.NET 9 Desktop Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/9.0) if Windows asks for it.
3. In BiscayneLauncher.exe, set your GTA VI folder and compatible game runtime under **Installations**.
4. Select **Life In Miami City** and choose **Join multiplayer**. Keep BiscayneMP open while the game runs.
5. In game, **T** opens command chat, **/** opens the command entry, and **F8** opens the BiscayneMP server panel. `/players` requests the player list.

The host and players need compatible BiscayneMP client/server builds. A local host health check passed for this release; multiplayer gameplay has not been verified here.

## Verification and limitations

The launcher and server/client builds completed, and the release ZIP has a published SHA-256 checksum. Combat, multiplayer appearance replication, audio/loading media, and account-linked saves have not been verified as working. SixM browser sign-in does not currently provide BiscayneMP save identity.

The public ZIP contains user-facing client files and setup notes. Private source, saved characters, local profile credentials, and host server data are not included.

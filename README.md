# BiscayneMP

BiscayneMP is a Windows multiplayer test build with its own launcher, lobby, game plugin, and dedicated server. Players using Vodka and Vodka Continued can join the same BiscayneMP server.

[Download BiscayneMP 0.2.1 for Windows x64](https://github.com/P1utoA1/BiscayneMP/releases/tag/v0.2.1)

## Set up and join

1. From **Assets** on the release page, download **BiscayneMP-0.2.1-win-x64.zip** and extract the entire folder.
2. Install the **.NET Desktop Runtime 9 for Windows x64** if it is missing. [Microsoft .NET downloads](https://dotnet.microsoft.com/en-us/download/dotnet/9.0)
3. Open **BiscayneLauncher.exe**. Choose **Use Vodka** or **Use Vodka Continued**. Use **Browse** to locate your own runtime and game executables if needed. The game and runtime are separate prerequisites.
4. Enter a unique player name and the BiscayneMP address supplied by your host. Select **Check server**, then **Join lobby chat**. Type `/about` to verify that the server script replies.
5. Select **Leave chat**, close any other game session, and select **Launch game**. Load into a playable session. Both players can select **Check server** again to verify their in-game connections.

## Host a private test

On a trusted LAN or private VPN, open PowerShell in the extracted folder. Replace `<host-private-ip>` with your PC's LAN or VPN IPv4 address.

```powershell
.\biscayne-server.exe --listen <host-private-ip>:30215 --resources .\resources
```

Both players enter that same private IP and port. For a test on one PC, select **Start local server** and use `127.0.0.1:30215`. The protocol is intended for trusted networks. Keep its port off the public internet.

## What to test

Meet at the same landmark, then take turns walking and turning. This build syncs on-foot positions and headings with a test avatar. Vehicle, NPC, voice, and custom appearance sync are still in development. Local position saves apply to loopback sessions. Each runtime can rebuild shaders on first launch.

The download includes the launcher, server, CLI, game plugin, welcome resource, and third-party notices.

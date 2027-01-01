# BiscayneMP 0.2.19 preview

[Download BiscayneMP for Windows](https://github.com/P1utoA1/BiscayneMP/releases/tag/v0.2.19)

BiscayneMP runs its own multiplayer launcher, server, relay, game client, protocol, and resources. SixM is used only for optional browser account sign-in.

## What changed

- Loading-screen focus tracking recognizes the GTA VI game process launched by Vodka or Vodka Continued, so a separate game window no longer causes BiscayneMP to pause its video and audio.
- Vodka Continued sessions keep DLSS upscaling and disable frame generation for the BiscayneMP launch after the previous GPU device-reset error. The player's Vodka settings file is unchanged.
- The five-minute loading-signal failsafe and user-selected loading media are retained.

## Install and join

1. Download and extract the Windows ZIP.
2. Install the .NET 9 Desktop Runtime for Windows x64 if Windows asks for it.
3. In BiscayneLauncher.exe, choose your installed game and supported runtime under **Installations**.
4. Select **Life In Miami City** and click **Join multiplayer**. Keep BiscayneMP open while the game runs.
5. Press **T** for command chat, **/** for command entry, or **F8** for the BiscayneMP server panel.

## Verification

The launcher and client package built successfully, and the bundled server loaded all 11 resources. The game has not been relaunched after the GPU reset, so the GPU crash still needs an in-game retry. The public release includes a ZIP and SHA-256 file. Remote multiplayer gameplay is not certified by this build.

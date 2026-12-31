# BiscayneMP 0.2.14 preview

This update fixes game audio recovery around the custom loading screen. The launcher now restores audio as soon as the game exits its loading state, retains the original mute state per audio output device, and leaves game audio available when no valid custom loading audio is configured or the file fails to open. This also fixes the local Miami loading-screen config that pointed to `miami-loading.mp` even though the file is named `miami-loading.mp3`.

The 0.2.13 appearance and local unarmed setup changes remain included. The Rust workspace and Windows launcher are build-checked; audio restoration still needs a live game check because Windows audio sessions depend on the active output device and game runtime.

## Test

1. Launch through BiscayneMP and wait until the game enters the world. Game audio should be audible after loading ends.
2. While loading, confirm the configured loading track plays. When an interactive prompt appears, the loading media should pause and the game's audio should be restored.
3. If the configured audio file is renamed or missing, the game should not remain muted.
4. If you switch Windows output devices during loading, game audio should return on the selected device after loading ends.

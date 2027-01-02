# BiscayneMP 0.2.33

- Character morph baselines are now retained separately for the playable ped and studio preview. Opening, saving and closing the preview no longer replaces the playable ped's baseline with its already-morphed values.
- Body and face edits are applied after the selected outfit finishes loading. Completed outfit refreshes trigger morph reapplication from the retained baseline, including resetting a removed slider value. Failed body edits restore the previous draft instead of being cached as successful.
- Explicit empty clothing slots are enforced again after full outfit refreshes. The client watches for game-driven redressing and reapplies the selected look. Nearby player morphs are refreshed after outfit changes too.
- Saving waits for both the current outfit and current body/face edits to finish applying to the preview. Server save confirmation remains required; failed edits are not silently treated as saved previews.
- Corrected the Windows Core Audio COM method ordering used by the game's mute/volume helper. The previous interop declarations could call setters when trying to read mute or volume state.
- New **Restore game audio on startup** setting is enabled by default. During the first two minutes it checks each new game audio session once and recovers a persisted mute or zero application volume. Positive application volumes, later intentional mute changes, system volume and other applications remain unchanged.

Validation: 27 Rust unit checks, Windows audio ABI/launch-environment checks, and server character/world restart fixtures passed. During a permitted live Vodka Continued diagnostic launch, the corrected audio calls restored the muted game session and the player confirmed sound was working. The game audio archive was also fully hashed against the original and matched. Visual glasses removal and repeated morph save/reopen/reset still require in-game verification of this new client.

DLSS 2x, the configurable frame-rate cap, wanted controls and host Restart server remain available. Custom loading-screen replacement remains disabled. Full protagonist animation graphs, paired hug/kiss playback and complete shared-world synchronization are still unfinished.


## Test the update

Close the game and launcher before updating. In Character studio, set glasses to None, save, reopen and reconnect. Move one body slider, save, reopen, return that slider to zero and save again: the playable shape should match the preview. Verify game sound on first launch and after loading. Cold asset streaming can still take time.

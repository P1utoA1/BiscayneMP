# BiscayneMP 0.2.30 world-return combat recovery preview

The player reports that the first busted/death return failed, then manual `/combatfix` restored normal fighting and later returns worked. Logs show automatic restoration of the player brawling style on the later respawns, but no recovery entry for the first failed transition before the manual command. This identifies a gap to cover; it does not prove which game-state flag was present during that first failure.

Recovery now also observes the SDK's known loading, faded-out, fading and character-switching states after a controlled character has been seen. Those transitions can keep a living character and reuse its entity handle, so the death/handle detector alone was insufficient. After the transition, recovery waits for the existing 750 ms stable, alive, ready-world period and applies the same cached setup used by `/combatfix` once. It does not apply during the fade or loading screen.

Pause, map, phone, shop, generic mod-menu, cutscene-only and unknown flags do not independently schedule this recovery. Those ordinary UI states can delay an already pending recovery until the world is ready, but do not create one. Existing baseline validation, tested-build male fallback, death handling and bounded style verification are retained.

Automated tests cover a living same-character fade/return and verify that ordinary menu/unknown flags do not trigger recovery, alongside the existing death and baseline checks. Live recovery from the first busted return remains unverified in this preview. Full protagonist animation graphs, full-body paired hug/kiss playback and complete world synchronization remain incomplete. Custom loading-screen replacement remains disabled.

After updating, check fighting before and after a first busted return, then after death/respawn, without `/combatfix`. If it fails, run `/combatcheck` and report the transition. Local diagnostics can inspect the live state without taking keyboard/controller input. Existing working sessions can stay open until a convenient restart; a running game keeps its already loaded client.

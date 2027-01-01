# BiscayneMP 0.2.28 respawn combat recovery preview

The player confirmed that attacking now works on the first world spawn but becomes unreliable after death. The logs show the captured player brawling style on first spawn and a different style in later checks. Attribute readbacks still returned zero even during the working first spawn, so that earlier mismatch is not established as the cause of the post-death failure.

The client previously skipped setup whenever the active character's model and entity handle matched. Death and respawn can reuse that same handle, leaving the old life marked initialized. This update tracks death, temporary loss of the controlled character and replacement handles independently of model selection. It waits for 750 ms of stable, alive, ready world state, then reapplies the cached player action setup once for that life. It does not create a second player or change saved appearance. Death cancels pending setup retries.

For eight seconds after initialization, a bounded check can restore a changed brawling-style field up to three times. Those style-only checks do not clear attacks, select weapons, heal or refill stamina. Failure to confirm restoration is logged. Normal play does not continuously reset combat tasks or refill stamina.

Automated lifecycle tests cover the same-handle death/respawn, repeated deaths, loading interruptions, temporary missing characters and replacement handles. These tests and a successful build do not prove live post-respawn punching or PvP synchronization. This remains a preview until repeated live deaths and attacks are checked.

After installing and restarting the game, test NPC attacks on first spawn, then die and respawn at least twice and repeat the attacks. Run `/combatcheck` after a respawn to record the current style and attempts. The trace and recovery results are written to `mods/ViceHook.log`. Loading-screen replacement remains disabled. Full protagonist animation graphs, full-body hug/kiss playback and complete world synchronization remain incomplete.

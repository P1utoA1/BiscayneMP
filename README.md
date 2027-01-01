# BiscayneMP 0.2.27 character combat initialization preview

The inspected 60-second live traces showed keyboard/mouse input, no active menu input owner, unchanged checked blockers and unchanged brawling style. One trace recorded four target-health drops; a later trace recorded two, roughly 39 seconds apart. Both contained long stretches of no recorded damage. That does not establish normal sustained punching or identify which action caused each health drop. The captured protagonist attribute rank 2 was 100, while the replacement character reported 0 immediately after initialization. No selected game-script setter events were recorded; internal engine behavior and other plugins are outside those observers' coverage.

Newly spawned characters now use the fresh-ped handoff flags used in the local Kerosene reference. Previously Biscayne used a different flag combination. The client still waits for observed player ownership, keeps the retained story character separate, and holds story saves while a custom player is active.

Health/weapon initialization now precedes restoring captured action settings and attributes. Attribute restoration is checked after 250 ms, with up to three spaced retries of mismatched positive captured ranks. These retries never clear tasks, reset health configuration, refill stamina or change the selected weapon. They stop on death or a controlled-character change and log unconfirmed results rather than declaring success.

This is a targeted initialization preview, not a confirmed sustained-combat fix. Full protagonist animation graphs and synchronized full-body hugs/kisses remain incomplete. Existing movement smoothing, paired stock-animation testing and 60-second `/combatcheck` diagnostics remain available. The custom loading screen remains disabled.

After restarting the game with this client, test repeated attacks on an NPC before opening the character studio, after saving your character, and after respawn. Use `/combatcheck` before attempting attacks and report when the failure occurs. Installation/build checks do not verify live punches, animation quality or PvP synchronization.

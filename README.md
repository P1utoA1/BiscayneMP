# BiscayneMP 0.2.26 combat investigation update

Players have confirmed that normal movement works with keyboard and controller, but attacking can work briefly and then stop on both devices. The 0.2.25 recovery command did not resolve this. Repeated NPC punches, PvP fighting, and full Jason/Lucia animation bases are not verified fixes in this release.

The client now retains the first captured matching protagonist combat baseline for each body type for the session. Repeated repairs and character changes previously recaptured the retained story ped after the handoff; a later script-modified copy could overwrite the baseline.

`/combatcheck` records a read-only 60-second trace without applying a repair. Close chat, then try repeated attacks until they stop. The trace accumulates mouse/button and a small set of combat/modifier key states each frame, records target health and melee-task state, and samples input ownership, brawling style, stamina and combat blockers. It records no typed chat text. Input presence or melee mode alone is not proof of a punch or hit.

Optional bounded observers record selected game-script changes to the controlled character's tasks, combat settings, weapon selection and melee blockers during that trace. Observers only copy argument cells; they do not modify calls or force attack animations. Unavailable observers are reported. Plugin calls and internal engine behavior are outside this observer's coverage. The trace ends on a controlled-character change or after 60 seconds and writes to `mods/ViceHook.log`, without repeated notifications.

`/combatfix` still attempts the existing recovery and starts the same trace, but it is not a confirmed solution. Use `/combatcheck` first to preserve the failing state for diagnosis.

Loading-screen replacement remains disabled. This release carries previous movement smoothing and the consent-based paired stock-animation test; actual full-body hug/kiss animations, complete world synchronization and successful sustained combat remain pending live verification.

After installing, test repeated NPC attacks before opening the character studio, after saving a character, and after respawn. Run `/combatcheck` before the attempt and report when combat stops. Both peers need the current client for multiplayer tests. A game restart is required to load the new plugin; installing a package does not change a running game.

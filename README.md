# BiscayneMP 0.2.29 combat baseline validation preview

The failed 0.2.28 run captured a zero brawling style and a non-player personality from the retained story character. It cached that incomplete candidate, so respawn recovery repeatedly reused it. The earlier working 0.2.27 run captured a nonzero Jason style and player personality. That explains a concrete difference between those runs; it does not establish that every combat failure has the same cause.

This update accepts a live protagonist action baseline only when the personality matches the selected protagonist, its action fields are nonzero and an unarmed weapon is present. Incomplete candidates are rejected rather than permanently cached.

For male characters on the tested engine build (PE timestamp 1794606036), an unavailable live baseline can use the exact Jason action settings recorded in the working local run. The loaded engine's identification header must match; unknown/different builds do not get this fallback. This copies action settings only and leaves the selected character's appearance intact. It does not invent attribute ranks, health maximums or locomotion data. No verified Lucia fallback has been recorded, so female characters still require an initialized matching live donor. The male settings are never substituted for Lucia's.

Existing same-character respawn recovery and bounded style verification are retained. The fallback contains no attribute ranks, so the client skips rank retries and cannot misleadingly report that those ranks were confirmed. Diagnostics distinguish requested style changes from confirmed readbacks.

Automated checks cover rejection of incomplete candidates, gender/build separation, bounded engine-header identification and the existing respawn lifecycle. Live first-spawn and repeated post-death punching remain unverified for this preview. Full protagonist animation graphs, paired full-body hug/kiss playback and complete world synchronization remain incomplete. Loading-screen replacement remains disabled.

After installing and restarting, test repeated NPC attacks on first spawn, then after two deaths/respawns, without `/combatfix`. Use `/combatcheck` if an attempt fails and report when it happened. The log must identify a validated live baseline or the tested male fallback; a zero-style candidate is not accepted as a working player setup.

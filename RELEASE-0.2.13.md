# BiscayneMP 0.2.13 preview

This update fixes saved appearance state being skipped after a model or preview-ped change. The character editor now cycles wardrobe pieces in the catalog's own order, shows saved stock outfit pieces, and removes matching stock pieces when a player replaces or removes that category. Starting a fresh editor preview resets the local appearance cache so saved body, face and wardrobe values are applied to the new preview and player peds.

When BiscayneMP changes the controlled player ped, it restores the replacement model's default unarmed weapon and its basic melee/ragdoll settings. This addresses the replacement-ped path behind attack input failing after a custom character was selected. NPC combat and player-to-player hit/animation sync still require hands-on game verification; this release does not claim full combat replication.

The Rust workspace and packaged server resources passed build checks. Test in-game by opening `/character`, moving through wardrobe items and colors, removing glasses or clothing, saving, reopening the creator, then relaunching and checking the saved appearance. Also check unarmed attacks against an NPC after selecting a custom character. Game audio is being handled separately after this repair, so it is not part of this release.

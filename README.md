# BiscayneMP 0.2.32

- Server wanted settings: `police_enabled` controls crime response; `max_wanted_stars` sets a maximum from 1 through 6. Disabled police takes priority over the cap. Existing configs remain supported.
- Vodka Continued launches use its Windows stereo audio route by default, supporting normal Windows output processing. Explicit `LARP_STEREO_AUDIO` preferences remain respected. Tequila audio is unchanged, and custom loading media remains disabled.
- Character creator: explicit None choices override old saved stock items. Removals resolve actual game category tags rather than passing menu indices into the game.
- Preview work stops processing an obsolete selection when a newer choice arrives. The wardrobe catalog is cached across menu opens and stock-item lookup uses an index.
- Newly selected custom bodies start with explicit basic top, lower-body and shoe defaults, and empty remaining wardrobe categories. Existing saved custom characters retain their selected outfit.
- Launcher settings now save an optional DLSS upscaling/2x frame-generation selection and a frame-rate limit from 1–1000 FPS. Hardware performance and generated display rate can differ from the cap. Continued keeps its stability default unless frame generation is explicitly enabled.
- Life In Miami City host PCs have a Restart server button with Local only and Online and local modes. It stops only this installation's host components, starts fresh server/relay processes, reloads config/resources, and republishes the public route in Online mode. A server restart disconnects current players; players can rejoin once it is ready. It does not launch the game.

Validation includes Rust unit regressions, launcher environment checks, and server restart tests for wanted settings and explicit empty clothing slots. Live audio, visual wardrobe removal, cold asset loading and other-player appearance still need in-game verification. Game streaming can take time; this release does not promise zero-latency model or outfit loads.


## Test the update

Extract the Windows client ZIP while the launcher and game are closed. Open BiscayneLauncher.exe, select your existing runtime and game, then join Life In Miami City. Test audio, appearance selections, None for glasses, save/reconnect, and host Restart server in each mode. Full protagonist animation graphs, paired hug/kiss playback and complete world synchronization remain unfinished.

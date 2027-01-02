# BiscayneMP 0.2.35

Repairs conflicting custom-character parts and the appearance refresh path used by Character Studio, the playable character and nearby replicas.

- Face presets now keep their matching head, eye mesh, teeth, eye caps and body parts together. Reopening the creator repairs inconsistent legacy bundles and drops inherited stock snapshots from custom profiles. Skin changes retain the selected head.
- Eye geometry is now matched to the selected face. The old Eye style / colour list contained different eye meshes from other heads rather than verified iris colors; those cross-head substitutions are no longer offered.
- Eight-digit catalog items now resolve to their full catalog pack. The previous default male base layer was requested without its required pack and could prevent the whole appearance refresh from finishing.
- Named base layers and wardrobe selections no longer claim the same category simultaneously. Removing a wardrobe layer clears its competing named accessory too. Explicit glasses None remains authoritative across save and menu reopening.
- A complete custom appearance is reconciled against the game's actual worn-item list. Inherited head/skin layers and unknown accessories outside the UI catalog are removed before the full refresh and checked again afterward. Partial custom profiles and ready-made character base parts are not subjected to whole-character cleanup.
- Incomplete previews remain hidden until the requested outfit is ready, avoiding a visible half-applied blend. Save remains blocked if the worn-item check or an asset load fails.

Validation: 39 Rust library tests, Windows launcher/audio/overlay checks, character-save restart fixtures and world-setting fixtures passed. Regression coverage includes every bundled male and female face with all available skin choices, mismatched eye repair, pack resolution, inherited-part removal planning and serialized glasses None reopening. These are automated checks; the repaired appearance still requires a live game test. The game was left closed after installation.

## Test

1. Launch the updated game, open **/character** and save once to retain the repaired legacy profile.
2. Change face presets, then skin tones. Eyes should stay fitted to their selected head; skin changes should keep the same head. A preset may have its own natural facial details.
3. Set Glasses to **None**, Save, reopen **/character**, then reconnect and check again.
4. Repeat with a female custom character. Cold assets can take time to load; an unavailable item should show an error rather than silently count as saved.

Reset, Undo/Redo and the glass interface remain included. Existing audio and graphics settings, saves, server configuration and disabled custom loading media are preserved.

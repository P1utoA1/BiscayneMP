# BiscayneMP 0.2.34

Character Studio now has Reset character, Undo and Redo, with a compact glass interface inspired by the supplied image and silent video.

- **Reset character** restores fresh custom-character defaults for the selected masculine or feminine body type: identity, face, skin, hair, proportions, clothing and accessories. It changes the preview until Save and is itself undoable. Ready-made characters keep their existing selection flow.
- **Undo / Redo** restores complete edits, including removed clothing and remembered color choices. Up to 128 edits are retained while the studio is open. One slider drag or name-edit session is one history step. A new edit after Undo replaces the redo branch.
- Use the top arrow buttons, **Ctrl+Z**, **Ctrl+Y / Ctrl+Shift+Z**, or controller **LB+X / LB+Y**. Closing the studio ends its history; Save continues to require the existing server acknowledgement.
- Redesigned all four tabs with translucent charcoal glass, real game-background blur, fine grayscale borders, subtle rotating edge highlights, clothing category icons, color capsules, camera controls and a standard arrow pointer. No loading media or new audio is added.
- The launcher supplies ViceHook's documented in-frame overlay default for game blur while preserving an explicit overlay choice and other INI settings.

Validation: 33 Rust library tests passed, including both body-type factory resets, full-state Undo/Redo, grouped slider edits, branching and bounded history. Windows launcher checks passed for overlay migration, audio ABI and existing DLSS settings. Production drawing commands for all four tabs were rendered offscreen and reviewed at 1920×1080 at two animation phases. The game was left closed; live SDK rendering, input and save/reopen behavior still need player verification.

## Try it

1. Install the update, launch normally, and type **/character**.
2. With a custom character, change a garment, its color and a body slider. Undo each edit, then Redo them. A full slider drag should take one Undo.
3. Press **Reset character**. Confirm the fresh defaults, then Undo once to recover the complete previous look.
4. Save, reopen the studio, and confirm the saved appearance matches. Repeat with the other body type.

The previous audio repair, DLSS options, wanted-level controls and host Restart server remain included. Existing combat, character asset compatibility and multiplayer synchronization limitations are not claimed resolved by this interface update.

# BiscayneMP 0.2.37

Character Studio repair update, with a new Height slider in Body.

- Keeps the preview visible while an appearance change streams.
- Corrects native item-reference alignment used to resolve clothing keys, and removes exact selected items instead of broad engine categories that can strip neighbouring parts.
- Preserves unknown structural components and stops forcing incompatible legacy underwear/lash layers onto assembled custom characters.
- Identifies the actual failed item; rolls back that edit while keeping other edits. Female face failures cannot restore male components.
- Reads the complete supported body-control list rather than truncating at 128 entries. Preserves per-character morph baselines, checks for native morph resets, and retries saved values after an outfit rebuild. An unsupported slider reverts individually.
- Adds saved visual height from 65% to 150%, using the SDK root-bone transform. Reset/Undo/Redo include height. Height does not change the engine collision capsule or paired animation alignment.
- Samples cursor input once per frame, avoids idle history copies, reduces button glow drawing, and reads empty wardrobe slots from one worn-item snapshot. Cold assets still need streaming time.

Real-Phone is an asset replacement pack requiring a different native asset loader. Its exact original replacement remains inactive: the identified loader route disables archive signature checks and was not ported. Original mod files are untouched; no substitute phone UI was added.

Validation: Rust unit checks, native alignment fixture, isolated server character persistence/restart and resource/world regression checks. Live female models, chest morphs, clothing streaming, height, and performance require in-game testing after installation. The screenshot also reports low Windows commit-memory headroom; this update does not change global memory settings.

Try it after fully exiting and updating: open /character; select Custom Feminine; change face, skin, clothes and chest muscle; set Height; Save; reopen and reconnect. Confirm the model stays visible and the saved appearance matches. Test Reset, Undo and Redo. All testers need this client for consistent height appearance.

Download and extract the Windows package into your BiscayneMP folder with the game fully closed. Start BiscayneLauncher.exe. Keep your existing server settings and save data.

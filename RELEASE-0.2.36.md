# BiscayneMP 0.2.36

Adds the selected Enhanced Gore integration: a server-controlled Biscayne Luau resource with a required native client component. The native renderer and original effect logic remain native; this is not a pure-script conversion.

- `resources/enhanced-gore/server.luau` controls enable/disable and all 23 numeric settings through the regular server loader. Invalid names and ranges fail resource validation. Restarting the server reloads the script and sends its policy to clients when they reconnect.
- The bundled `mods/BiscayneGore.asi` is built from Enhanced Gore v1.5.0 source, pinned at commit `77f37ad1835186ba3826e1ef9bf22f07b6a6a0ff`, with the original wound renderer, custom meshes/textures, detached limbs, debris, blade/vehicle/blast rules and limits. The supplied ASI's embedded mesh and texture resources matched those source assets byte for byte.
- A typed native-resource message carries settings only. Servers cannot supply DLL paths or executable code through this feature. The native component starts disabled and loses its enable lease within three seconds without the Biscayne client's heartbeat.
- Player characters, remote replicas, handoff peds and studio previews are excluded from the native NPC logic. NPC health remains Normal and the optional strike/stomp patch is off by default to preserve existing combat behavior. The upstream exclusions remain intact.
- `/gore` and `/gorestatus` show the server resource information. Local and Online use the same policy path. The launcher checks for the required module and rejects a separate original EnhancedGore.asi in its mods folder to avoid duplicate runtimes.
- The original module and its location are preserved. Upstream notices, the full PolyForm Noncommercial license and additional component licenses accompany the native component.

Configuration is synchronized. NPC ownership, hit events, wound geometry and debris are not newly replicated by this update. It is suitable for local NPC effect testing; it does not claim identical gore on every multiplayer screen or player dismemberment support.

Validation: 41 Rust tests, native ABI/policy/handle-exclusion/lease checks, all native option-name mappings, resource loading, independent socket-client policy delivery and restart reload, character persistence and world fixtures. The build includes the custom meshes and textures. The game was left closed, so live GPU/runtime effect compatibility still needs player testing.

## Try it

1. Start the updated Biscayne launcher and join Local or Online. All testers need the new client.
2. Type `/gorestatus` to confirm the server resource is enabled. This panel reports server policy; it does not prove rendering on the GPU.
3. Test the configured effects on ordinary adult NPCs with a strong firearm, blades, vehicles or explosions. Players and studio previews are excluded.
4. Host settings are in `G:\BiscayneMP\biscayne-server\biscayne-resources\enhanced-gore\server.luau`. Set `enabled = false` to disable, or edit its documented options, then click **Restart server** and reconnect. Native-code changes need a full game restart.

Cold shader/model loading can take time. If effects do not appear, report the runtime's `Enhanced Gore resource: native status=...` lines from ViceHook.log. A ready, enabled, accepted policy reports 7. Appearance fixes, audio recovery, saved graphics options and character data are preserved.

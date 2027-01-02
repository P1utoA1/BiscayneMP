# Life In Miami City settings

On first start, `Start-Miami.ps1` creates `biscayne-server/server-settings.json`. It copies the older `data/biscayne/world.json` if one exists, so existing time and weather preferences carry forward. You can edit the file while the server is stopped or use Biscayne Administration → World settings while it is running. Changes are saved to the same file and sent to connected clients.

- `traffic` and `pedestrians`: density from `0` to `100`. Use `null` to follow game defaults.
- `police_enabled`: `true` restores normal wanted and police behavior; `false` clears wanted levels and tells police to ignore each local player; `null` follows game defaults.
- `max_wanted_stars`: the maximum wanted level from `1` to `6`. Use `null` for the game default. This caps crime escalation; it does not force stars onto players. `police_enabled: false` takes priority and suppresses wanted levels entirely. Restart the server after editing the config, or use the authenticated `world-wanted-stars` administration action for a live change.
- `clock`: `null` follows the game clock, or use `{ "minute": 720, "frozen": true }` for noon.
- `weather`: `null` follows the game cycle. Supported values are `clear`, `sunny`, `clouds`, `overcast`, `drizzle`, `rain`, and `heavy_rain`.
- `busy_traffic`: `null` disables population-based traffic reduction. For example, `{ "players": 8, "percent": 55 }` reduces traffic after the player count reaches eight.

Crew and dispatch records remain in `biscayne-server/data/biscayne/crews.json` and `dispatch.json`; startup loads those paths and the administration window can manage crew territories and police/EMS responder roles.

The host snapshot interval defaults to 33 ms (about 30 updates per second). To
change it for a local start, use `Start-Miami.ps1 -TickMs 50` for about 20
updates per second. Values from 16 through 250 ms are accepted. Lower values
increase server work and traffic; this is a scheduling control, not a promise
of lower end-to-end latency.

## Optional server performance diagnostics

Diagnostics are off by default. To opt in on a future host start, set
`$env:BISCAYNE_PERFORMANCE_DIAGNOSTICS = '1'` in PowerShell before running
`Start-Miami.ps1` or choosing the launcher's local **Start server** action. The
server then writes a compact line every ten seconds with
snapshot processing average, p50, p95, p99 and peak time, missed tick count,
connected players, queued frames, heartbeat RTT p50/p95/p99/max, and peak
unanswered heartbeats. A bounded rolling sample per resource/event reports count,
average, p50, p95 and peak duration. Remove the environment variable to turn it
off.

Protocol 3 separates the player roster from the 30 Hz movement snapshots and
adds five-second heartbeats, server-measured client round-trip time and
monotonic-clock offset updates for interpolation. It keeps the protocol 2
appearance, health and vehicle state. All players and the server need the
matching BiscayneMP 0.2.18 release; protocol 2 clients are rejected with a
version mismatch.

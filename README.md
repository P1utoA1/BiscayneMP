# BiscayneMP 0.2.24 movement smoothing preview

Remote transforms now render on a 16 ms update interval rather than 33 ms. Network receive polling is 2 ms rather than 10 ms so the 33 ms outgoing tick is not routinely rounded up to 40 ms. The server flushes fresh snapshots immediately rather than waiting for its next poll.

The client retains 32 snapshots, measures arrival jitter, and adapts its render buffer from 33 to 150 ms. It samples each player's original update timestamp and ignores duplicate sequence samples. A bounded 50 ms prediction bridges short gaps, stops predicting stale/unreasonable motion, and never extrapolates heading. Character changes, foot/vehicle transitions, vehicle replacements and seat changes break the interpolation segment. World-height offsets are not added.

Includes the 0.2.23 paired stock-animation test (/pairtest, /pairaccept, /paircancel) and gender-matched supported action settings/speed bands when the matching protagonist is loaded. This is not full Jason/Lucia animation graph transplantation; actual full-body hug/kiss scenes remain unverified and disabled. Loading media remains disabled.

Validation: deterministic movement tests cover duplicate samples, bounded prediction, stale streams, height preservation, teleport snapping, shortest heading wrap, and jitter limits. Pairing tests cover consent/readiness, expiry, busy players and disconnect. Compilation and packaged resource checks are separate from visual game verification. No reduction in actual two-player latency has been measured yet. The current transport is TCP/WebSocket, so packet loss can still delay movement behind earlier data.

Both players need the new client. Once the host installs the new server too, compare walk/run/stop and drive/stop/exit from both screens; check sudden turns, jumping and reconnecting. Then use /pairtest <exact friend name> within three metres and have the friend type /pairaccept <ID>. Escape or /paircancel <ID> cancels the stock test. Real two-game visual synchronization and combat remain pending.

All 11 shared-library tests and all five game-client tests passed, including vehicle-origin interpolation and foot/seat transition boundaries.

# Verification and release gates

## Evidence reported in the supplied handoff

| Item | Evidence |
|---|---|
| Online room and typed code | Two browser clients joined a live room and completed a synchronized checkmate. |
| QR path | Browser guest joined from the QR invite link; not a test of every Android camera. |
| Phone ↔ browser room | Earlier Android test build exchanged live opening moves with hosted browser. |
| Board responsiveness | Bundled UI test simulated 650 ms latency; local move appeared before server confirmation. |
| Nearby Bluetooth | Discovery/pairing and simulated nearby flow checked; real two-phone offline match pending. |
| Release artifact | Original candidate unsigned; checksum verified in preparation, not a release signature. |

These are handoff-reported results, not newly executed tests. Dependency installation blocked an independent test run.

## Before publishing

- [ ] Verify the exact signed APK on the owner's phone.
- [ ] Test offline bot, Pass & Play, a lesson, and PGN save/review/export.
- [ ] Test two real Android phones with Wi-Fi and cellular disabled, Bluetooth on; pair, host, join, exchange moves and disconnect.
- [ ] Test online QR, link, typed code, move timing and game completion.
- [ ] Confirm artwork rights and exact third-party notices and corresponding engine source.
- [ ] Generate the signed file's SHA-256 and test a clean installation.
- [ ] Confirm public launch authorization.

## Limits
Practice strength is not certified human Elo. Bluetooth mode is Android-to-Android and support varies by device. Online rooms are casual, expire, and depend on the hosted service. Export PGN to preserve game records between builds.

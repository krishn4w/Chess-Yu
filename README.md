<div align="center">
<img src="assets/logo-preview.webp" width="112" alt="Original Chess-Yu pawn, knight and rook logo"/>
<img src="assets/banner.svg" width="100%" alt="Chess-Yu — One move closer."/>
<p><strong>Offline practice · Bluetooth multiplayer · Online friend matches</strong></p>
<p><code>ANDROID 8.0+</code> · <code>1.0.0</code> · <code>PRIVATE LAUNCH DRAFT</code></p>
<p><a href="#play-your-way">Features</a> · <a href="docs/FEATURES.md">Player guide</a> · <a href="docs/QA.md">Release checklist</a></p>
</div>

An independent, board-first chess app by [Krishn4w](https://github.com/Krishn4w). Play offline, learn, review games, or invite a friend. No account is required for casual rooms.

## Play your way

| Mode | Experience |
| :--- | :--- |
| **Offline bots** | 17 opponents and custom practice strength from 1–3000. |
| **Pass & Play** | Two players, one phone, no network needed. |
| **Bluetooth** | Nearby Android-to-Android matches without internet; real two-phone verification pending. |
| **Online** | Casual rooms with QR invites, links and typed room codes. |
| **Learn** | 14 playable lessons covering openings, tactics and endgames. |
| **Analysis** | Review games, local engine suggestions, PGN import and export. |

### 01 — Challenge the engine

Select a character opponent or tune a custom practice level. Choose a side and clock setting, including untimed play. The 1–3000 scale is an approximate training control, not certified human Elo. Stockfish Lite and optional Full engine support are described in the source kit.

### 02 — Play a friend

Host or join a nearby Bluetooth match, invite a friend to an online room, or share one device with Pass & Play. Online invites expire and rooms are casual, not ranked. Android 8–11 uses paired devices; newer devices may show a discovery radar with the appropriate permissions.

### 03 — Analyze and improve

Use local hints, replay moves and analyze positions. Keep games in the local library and import or export PGN. Work through offline lessons by playing guided moves.

### 04 — Personalize the board

Classic, Moss, Walnut, Slate, Ink, Dusk and Sand palettes. Toggle coordinates, last-move highlights and legal move markers; flip the board as needed. The surrounding interface stays monochrome.

## On device

Eight owner-provided screenshots are included in the local publishing draft: play modes, bots, custom engine strength, game board, hints, board options, analysis and analysis palette. The full-resolution gallery is awaiting transfer to this repository; no simulated app screens are used.

## Android release

| Detail | Value |
| :--- | :--- |
| Version | 1.0.0 |
| Version code | 8 |
| Application ID | `com.krishn4w.chessyu` |
| Minimum Android | 8.0 (API 26) |
| Target API | 35 |
| Architecture | Web chess UI within Android shell and native Bluetooth bridge |
| Status | Signed APK pending |

The signed, tested installer is not yet published. Keep private test builds until local games have been exported. See the [release checklist](docs/QA.md) before distribution.

**[Releases](https://github.com/Krishn4w/Chess-Yu-/releases)**

## Technology and notices

The source kit uses chess.js, node-qrcode and Stockfish.js 19.0.1. Required notices and exact engine corresponding source must accompany public distribution. The owner's project license and artwork rights are separate. Full application source and license files are awaiting upload.

---

<div align="center"><strong>CHESS-YU · One move closer.</strong><br/><a href="https://github.com/Krishn4w">Developer portfolio</a></div>

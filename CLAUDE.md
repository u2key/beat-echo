# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install
node server.js              # serves game + WebSocket on http://localhost:25561 (PORT env overrides)

# Chart generation (normally invoked by the server, but useful standalone/for debugging)
python3 generate_notes.py <input.mp3> songs/<id>.json    # needs librosa + numpy in the system python3
```

There is no build step, no linter, and no test suite (`npm test` is a stub). Verification is manual: run the
server and open the page in a browser. Server-side upload/registration errors are appended to `server.log`
and `error.log` in the repo root, not to stdout.

`migrate_leaderboard.js` is a one-off legacy migration; `server.js` performs the same JSON→SQLite migration
automatically on boot (and renames `leaderboard.json` to `.bak`), so it should rarely be needed.

## Layout

Three hand-written files, no modules or bundler:

- `server.js` — Express static server + `ws` WebSocket server + SQLite (`leaderboard.db`) + all authoritative game state.
- `app.js` — the entire client, one flat global script (`<script src="app.js">`); no imports, no IIFE, everything is a top-level `let`/`function`.
- `index.html` — markup plus all CSS in one inline `<style>`; most element styling is inline attributes.

Untracked runtime data: `songs/<id>.mp3` + `songs/<id>.json` (a song exists only when both are present) and `leaderboard.db`.

## Architecture

### One global match, server-authoritative

The server holds a single global lobby — `players`, `selectedSong`, `selectedDifficulty`, `gameState`
(`idle | starting | playing`) are module-level singletons. There are no rooms; every connection sees the
same match. Anyone can select the song/difficulty and press start; joining while `gameState !== 'idle'`
silently converts the player into a spectator.

`updatePhysics()` runs on a 40 ms `setInterval` and is the only writer of `alive`, death, and finish state.
Clients send `tap`; the server judges it and broadcasts `hit`. Clients also send `statusReport` (score/combo)
every 5 hits — a deliberate replacement for the removed per-40 ms `playerUpdate` broadcast.

### Track model

A chart is `segments: [{ time, dir }]` where `dir` is 0 or 1 only, mapping to `DIR_VECS` = right (+x) and
up (−y). The path is therefore always a rising staircase, and each tap flips direction. `precalculatePathPoints()`
expands segments into absolute `{time, x, y, dir}` turn points using `SPEED_PER_SEC` and a per-player
`SPAWN_OFFSETS` entry, so each player runs a parallel copy of the same track.

Collision is corridor-based: `isInsideCorridor()` only tests segments within ±2 of the player's current
`turnIndex` (a windowing optimization for performance — do not widen it casually).

### Duplicated client/server code that MUST stay in sync

These exist twice, once in each file, and a divergence causes desync where the client shows a turn the
server scores as a miss:

| Concept | `server.js` | `app.js` |
|---|---|---|
| `DIR_VECS`, `SPEED_PER_SEC`, `WALL_HALF_WIDTH`, `SPAWN_OFFSETS` | ~L559 | ~L48 |
| `precalculatePathPoints` | ~L723 | ~L1870 |
| `pointToSegmentDist` / `isInsideCorridor` | ~L702 | ~L1851 |
| difficulty filtering | `filterSegmentsByDifficulty` ~L1331 | `filterSegmentsByDifficultyClient` ~L165 |
| lives constants (`INITIAL_LIVES`, `COMBO_PER_LIFE`) | ~L593 | ~L107 |
| `clampPlaybackRate` (0.5–2.0) | ~L294 | ~L159 |

`SPEED_PER_SEC` is mutated to 360 for difficulty 5 (160 otherwise) on both sides — client in `updateDifficultyUI()`,
server in the `selectDifficulty` handler.

### Difficulty encoding

`1` Easy, `2` Medium, `3` Hard (default), `5` Brutal, and **`100 + custom_maps.id`** for a custom map.
Any `difficulty >= 100` means "use `customTrackSegments` verbatim, skip filtering" and carries its own
`playback_rate`. Difficulty 5 is gated: unlocked per (song, player name) by a 100% clear on difficulty 3,
checked via `isDiff5Unlocked()` and pushed as `unlocksUpdate`.

### Timing

Everything is expressed in *song time* (seconds from chart t=0), scaled by `currentPlaybackRate`:

- server: `getServerSongTime() = ((Date.now() - gameStartTime) / 1000) * rate`
- client: derived from `audioContext.currentTime` (`getSongTime()`), never `Date.now()` — audio clock drift
  is what keeps taps aligned with the MP3.

Anything that must land *on* a chart time (editor auto-play blips) is pre-scheduled on the audio clock via
`playBufferedBlip(..., when)` with a lookahead cursor — never fired from the `requestAnimationFrame` frame
that first observes the note passing, which is 0–16 ms late and jittery. Blips that are feedback for a
*user action* (gameplay `hit`) correctly play at `now`. Editor playback is anchored to an explicit future
start instant (`EDITOR_START_LEAD`) so song time ↔ context time is an exact bijection.

Start is scheduled 4000 ms ahead; the client subtracts measured one-way `latency` (from `ping`/`pong`) from
that delay. `calibrationOffset` (persisted in `localStorage` as `beat_maze_calibration`, default −80 ms) is
wall-clock and must be multiplied by the playback rate before being added to a song time. Judging window is
±0.22 s (`<80 ms` = excellent); a miss is declared 0.45 s past a turn point.

### Lives

Players start with `INITIAL_LIVES` and gain one each time the *shared* combo crosses a multiple of
`COMBO_PER_LIFE`. `trySurviveWithLife()` converts a would-be death into a life spend plus
`placePlayerOnTrackAtTime()`, which re-anchors the player at the *current* song time. Two subtleties that
past bugs came from: the anchor must be reset to `t` (otherwise the next physics tick replays a huge elapsed
distance and punches through a wall), and `LIFE_GRACE_SEC` (0.65 s of song time) prevents a single mistake
from being charged twice as miss + wall crash.

### Client prediction

`handleTap()` optimistically advances `turnIndex`/position before the server replies, sets
`localPredictionActive`, and the subsequent `hit` / `lifeUpdate` message snaps the local player back to the
authoritative turn point. Rendering interpolates from `anchor` rather than from broadcast positions.

**Remote player positions are never broadcast** — `statusUpdate` carries no coordinates and `hit` carries
only `turnIndex` for other players. A remote player's `anchor` is therefore only valid if the client
reconstructs it from the chart via `placePlayerOnTrackAtTurn()`. While *playing*, this is invisible because
`render()` draws every other player as the local player's trajectory plus a spawn-offset delta; while
*spectating* there is no local runner, so the reference player's anchor is load-bearing for both the ghosts
and the camera. Anything that changes a remote player's `turnIndex` must re-anchor it.

### Custom map editor

Entered from the lobby (`enterEditorMode(songId, existingMap)`), it reuses the same canvas, `render()`, and
`gameLoop()` — `isEditorMode` branches inside them. Notes are placed live while the audio plays (snapped to
a 1/16 grid relative to the first note) or dragged on the canvas. Charts can be seeded from a built-in
difficulty or another custom map via `importEditorChart()`. Saving POSTs/PUTs to `/api/custom-maps`;
**ownership is enforced only by matching the `creator_name` string** — there is no authentication anywhere
in this project.

## HTTP API

`GET /api/songs`, `DELETE /api/songs/:id`, `POST /api/songs/upload-chunk` (chunked MP3 append into
`songs/tmp_<uploadId>.mp3`, then rename and run the note generator in the background),
`POST /api/songs/register-online` (responds immediately, then `yt-dlp` → `generate_notes.py` →
broadcasts `songsUpdated`), and `GET/POST/PUT/DELETE /api/custom-maps`.

Note: the `yt-dlp` binary path in `register-online` is hardcoded to `/home/ubuntu/favorite-configurations/scripts/yt-dlp`.

## WebSocket protocol

Client → server: `registerName`, `selectSong`, `selectDifficulty`, `startRequest`, `spectateRequest`,
`syncRequest`, `tap`, `statusReport`, `ping`.

Server → client: `init`, `playerJoined`, `playerLeft`, `songSelected`, `songsUpdated`, `difficultySelected`,
`leaderboardUpdate`, `unlocksUpdate`, `gameStateChange`, `startGame`, `startSpectating`, `hit`, `lifeUpdate`,
`playerDead`, `playerFinished`, `statusUpdate`, `pong`.

Taps whose client timestamp deviates more than 1.0 s from server time are dropped. A 15 s heartbeat
terminates connections that stopped sending `ping`.

## Performance constraints (deliberate, don't undo)

Several patterns here look over-engineered but exist to fix real mid-game freezes and GC stalls:

- Corridor drawing uses `strokeCorridorWindow()` over a small index window; the full-track `Path2D` in
  `precalculatedPaths` is used sparingly.
- Trails store only turn coordinates, never per-tick physics points.
- Hit feedback uses offline-rendered blip `AudioBuffer`s replayed through one shared gain bus, not a new
  `OscillatorNode` per hit; buffers are warmed in the lobby (`ensureFeedbackAudio()`).
- Per-frame position math writes into module-level scratch objects (`_scratchPos`) instead of allocating.
- Pitch precalculation over the song is chunked with `yieldToMain()`.
- HUD writes are gated on `lastHud*` change detection.

## Conventions

- 4-space indent, no semicolon-free style, plain ES2020+ browser/Node globals.
- Commit messages follow `type: summary` (`feat:`, `fix:`, `perf:`, `ux:`).
- Song volume is auto-normalized to a target RMS (0.18, clamped 0.8×–3.5×) at load time in `downloadSongData()`.

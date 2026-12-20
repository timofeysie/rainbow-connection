# Multiplayer Mode

Multiple controllers (Raspberry Pi Zero) and emoji badges (Raspberry Pi
Pico 2 W) can share a room. Two station shapes are supported:

1. **Mode 1** — one controller and one emoji badge.
2. **Mode 2** — one controller and several named emoji badges (each badge is
   a separate player).

> **Planned change (decided 2026-10-09; deferred until the prototype is funded):** the
> station endpoints move under **`/api/device/*`** and require a
> per-device credential:
> - `POST /api/guesses` → `/api/device/guesses`, and likewise `status`,
>   `emoji`, `games/:id/join`, `games/:id/readiness`, `pairs/:pairName`
>   and `nfc-cards`
> - `/ws` → `/ws/device`, with the credential sent in `controller.hello`
>
> `emoji-os-zero.py` must be updated at the same time as the server. See
> `emoji-app/docs/xAPI/security.md` → Route prefixes, and Step 0 of
> `emoji-app/docs/xAPI/xapi-export-plan.md`.

The two scripts are:

- `python\emoji-os\emoji-os-pico.py`
- `python\emoji-os\emoji-os-zero.py`

Both modes use the same scripts; Mode 2 only adds `BADGE_NAMES` to the
Zero's `pair_config.py`. Design and as-built notes:
`emoji-app/docs/real-time-game/multi-badge-plan.md`.

## One controller and one emoji badge

When I setup a controller and badge, I would like to choose the name that the controller and badge will use to pair with each other.

## Implementation: exclusive pairing via `PAIR_NAME`

Each controller/badge pair is identified by a user-chosen string called `PAIR_NAME`.
Both devices in a pair must be configured with the exact same `PAIR_NAME`. Devices
with different `PAIR_NAME` values will not connect to each other, so multiple
pairs can coexist in the same Bluetooth range without interfering.

`PAIR_NAME` is shipped as a tiny per-device config file (`pair_config.py`) sitting
next to each script. Both scripts try to `import pair_config` at startup; if the
file is missing the value falls back to `"default"`, so out-of-the-box behaviour
is preserved for a single pair.

### Configuration

- File location (Zero, preferred): one directory **above** the cloned repo,
  e.g. `/home/tim/repos/pair_config.py` when the repo lives at
  `/home/tim/repos/rainbow-connection/`. Keeping the file outside the repo
  means `git pull` will not overwrite it.
- File location (Zero, fallback): `python/emoji-os/pair_config.py` next to
  `emoji-os-zero.py`. The Zero will use this if no external file is found.
- File location (Pico): `pair_config.py` on the Pico's filesystem (alongside
  `emoji-os-pico-*.py`). The Pico is updated by manually copying files, so the
  config can live next to the script without being clobbered by updates.
- File contents — Mode 1 (one controller, one badge). The Pico uses only
  `PAIR_NAME`. The Zero may omit `BADGE_NAMES`; it then treats the roster as
  `[PAIR_NAME]`.

```python
PAIR_NAME = "living-room"
```

- File contents — Mode 2 (one controller, many badges). Only the Zero file
  has `BADGE_NAMES`. Each Pico file has its own `PAIR_NAME`, and that name
  must appear in the Zero roster.

```python
# Zero /home/<user>/repos/pair_config.py
PAIR_NAME = "white"
BADGE_NAMES = ["white", "white-2", "white-3"]
```

```python
# Pico pair_config.py (one file per badge)
PAIR_NAME = "white-2"
```

The string can be anything you like (recommended: lowercase, no spaces, e.g.
`living-room`, `kitchen`, `alpha`). Names are case-sensitive. In Mode 1 both
halves must match exactly. In Mode 2 the Pico name must appear in the Zero
`BADGE_NAMES` list.

The Zero logs which file it loaded and the resolved roster at startup, e.g.

```text
[PAIR] config file : /home/tim/repos/pair_config.py
[PAIR] PAIR_NAME   : 'white'
[PAIR] BADGE_NAMES : ['white', 'white-2', 'white-3']
[PAIR] looking for : ['Pico-Client-white', 'Pico-Client-white-2', 'Pico-Client-white-3']
```

The Zero scans for every `Pico-Client-<name>` in `BADGE_NAMES` and connects
those badges one at a time. A Pico whose name is not in the roster is ignored.
See `emoji-app/docs/real-time-game/multi-badge-plan.md`.

### Wire protocol

The pairing layer reuses the existing Nordic UART Service. Two changes are made:

1. The Pico's advertised BLE name now includes `PAIR_NAME`:

   ```text
   Pico-Client-<PAIR_NAME>
   ```

   So a badge with `PAIR_NAME = "living-room"` advertises as
   `Pico-Client-living-room`. The Zero only targets that exact name.

2. After BLE connect, the Zero performs an application-layer handshake before
   any other command is processed:

   ```text
   Zero -> Pico  (write to UART RX):    PAIR:<PAIR_NAME>
   Pico -> Zero  (notify on UART TX):   PAIR_OK:<VERSION>   or   PAIR_FAIL
   ```

   `<PAIR_NAME>` is the **Pico's** name. In Mode 2 the Zero sends each badge
   its own roster name (`PAIR:white-2`), not the controller `PAIR_NAME`.

   - The Pico drops/ignores every other command until it has seen a matching
     `PAIR:` message on that connection.
   - The Zero only marks itself "connected" and starts sending emoji commands
     after it receives `PAIR_OK` within a short timeout. On `PAIR_FAIL` or
     timeout it disconnects and rescans.

Auth state is tracked per BLE connection on the Pico and cleared on disconnect,
so a fresh handshake is required after any reconnect.

### Connection flow

```mermaid
flowchart TD
  zeroBoot[ZeroBoot] --> readPairName[ReadPairConfig]
  readPairName --> scanByName[ScanForPicoClientName]
  scanByName --> connectPico[ConnectPico]
  connectPico --> sendPair[SendPairMessage]
  sendPair --> waitAck[WaitPairAck]
  waitAck -->|"PAIR_OK"| authenticated[SessionAuthenticated]
  waitAck -->|"PAIR_FAILOrTimeout"| reconnect[DisconnectAndRescan]
  authenticated --> sendEmoji[SendEmojiCommands]
  reconnect --> scanByName
```

### Behaviour summary

- Wrong `PAIR_NAME`: Zero never selects the badge during scan (different
  advertised name); even if forced, the badge replies `PAIR_FAIL` and the Zero
  disconnects.
- Matching `PAIR_NAME`: full connectivity restored on reconnect / power cycle
  without manual steps.
- Multiple pairs in the same room: each Zero scans only for the
  `Pico-Client-<name>` names in its own roster, so it connects only to its
  own badges.
- Mode 2 drops: losing one badge reconnects only that slot; the others stay
  connected.
- Legacy single-pair setup: leaving `pair_config.py` off both devices uses
  `PAIR_NAME = "default"` on each, which still pairs correctly.

### Advertising packet layout

A 128-bit UART service UUID plus a `Pico-Client-<PAIR_NAME>` name will not fit
in a single 31-byte BLE advertising packet. To keep both visible to the Zero,
the Pico splits its advertising:

- **Adv data**: flags + Nordic UART service UUID (lets service-UUID-filtered
  scans still match the badge).
- **Scan response**: complete local name only (so the Zero's active scan can
  see the full `Pico-Client-<PAIR_NAME>` string and pick the correct badge in
  multi-pair environments).

The Pico also calls `bluetooth.BLE().config(gap_name=...)` so the same name is
exposed through the GAP service after connect, instead of the firmware default
`MPY BTSTACK`.

### Affected scripts

- `python/emoji-os/emoji-os-pico-0.2.4.py` (now `VERSION = "0.3.1"`)
- `python/emoji-os/emoji-os-zero.py` (now `VERSION = " v0.5.2"`)

---

## One controller and multiple emoji badges

A Mode 2 station is one controller with several badges, and **each badge is
a separate player** keyed by its `badgeName`. This is not a team mode.
Badges may be buttonless; the Zero is the only input device. Configure it as in
[Configuration](#configuration) (Mode 2), with one `pair_config.py` per
Pico.

| Action | Where it happens | Effect on badges |
| --- | --- | --- |
| Connect | Zero, automatically | Each roster badge is connected and paired with `PAIR:<badgeName>` |
| Choose emoji | Zero | Written to every connected badge |
| Join a game | Zero `KEY1`, once | Every connected badge joins as a player and shows the joined state |
| Late power-on | Badge | Zero syncs it to the current `GAME:*` state, and joins it if the station already joined |
| Answer | Each badge's NFC reader | One guess per badge per question; a repeat scan on the same badge is ignored |
| Result | Server `question.result` | Each badge shows its own correct / wrong |
| Game end | Server `game.ended` | Each badge shows its own winner / loser |
| Drop | Badge | Only that slot reconnects; other badges stay connected |

The referee binds the Zero's `PAIR_NAME` once; the server expands it to one
player per roster badge. Scores and results have one row per badge. The
question auto-closes once every joined badge has answered. The emoji-app
Badges view shows one station card with a slot per roster name (each with
its own join, NFC, and result); the referee panel groups the bound badges
under their station and shows `n/m badges` connected. Zero LCD shows an
`ANSWERED n/m` caption while a question is open.

Zero `v0.8.0` or later is required for per-badge players.

---

## Real-Time Game Modes

When a game is running, the Zero and Pico display different states driven by
WebSocket events from the server. This section is the authoritative reference
for what each device shows in every game state.

### Server game lifecycle

The server tracks a game through these states:

| State | Meaning |
| --- | --- |
| `draft` | Game created; setup on the webapp (questions, etc.) |
| `ready` | Referee opened the game detail page; controllers show standby `G` |
| `lobby` | Open for joining; badges can join |
| `active` | Game is live; questions can be opened |
| `paused` | Game temporarily paused |
| `completed` | Game finished normally |
| `cancelled` | Game cancelled before completion |

### Zero LCD (game mode active)

When the player has entered game mode (menu 3 / pos 4 on the Zero), the LCD
shows the same Platform icon glyph as the Pico (full-screen). Optional text
overlays only when an action is required:

| Server state | Joined? | Question phase | Zero LCD glyph | Overlay |
| --- | --- | --- | --- | --- |
| *(none / ready)* | — | — | Capital `G` (`mode`) | — |
| `lobby` | No | — | Yellow 4×4 + green/red corner choices | `KEY1 JOIN  KEY3 NO` |
| `lobby` | Yes | — | White 4×4 outline | — |
| `active` | — | none | Green 4×4 | — |
| `active` | — | open | `?` | — |
| `active` | — | closed, no response | White 2×2 | `KEY1 READY  KEY3 WAIT` |
| `active` | — | closed, ready | White 2×2 | `READY` |
| `active` | — | closed, wait | White 2×2 | `WAIT` |
| `completed` | — | — | Winner / loser / ended | `GAME OVER` only if unenriched |

Pressing **KEY1** (positive) while in `lobby` (not yet joined) POSTs join to
the server. Between questions, **KEY1** reports ready and **KEY3** reports wait.
The response is persisted on the pair binding and broadcast to the frontend.
**KEY2** exits game mode to menu select (it does not join). From there KEY1/KEY3
scroll options and KEY2 confirms an emoji as usual (full-screen on Zero; Pico
too unless a question is open). Re-entering game mode (Others → pos 4)
refreshes the Zero LCD from the server snapshot.

**Important:** `GAME:*` BLE commands (especially `GAME:question_open`) are
always sent to the Pico while connected — the badge must arm NFC for card
scans even if the Zero LCD is browsing emojis. While a question is open,
emoji BLE writes are skipped so the Pico stays on `?` / scan-ready.

### WebSocket events and Zero behaviour

The Zero's `_ws_handle_event` function processes these server-to-controller
events and relays the appropriate `GAME:*` BLE command to the Pico:

| WS event | Zero action | BLE command sent to Pico |
| --- | --- | --- |
| `controller.welcome` | Lightweight ack only (no game fields). Zero then `GET /api/pairs/:pairName` and applies that as a rich welcome | From pair snapshot: `GAME:mode` / `lobby` / `lobby_joined` / `active` / … |
| `game.opened` | Set state → `lobby`; show join / do-not-join choices | `GAME:lobby` |
| `game.started` | Set state → `active`; show green active | `GAME:active` |
| `game.paused` | Set state → `paused`; keep the round, answers and readiness; ignore `TAG:` and hold every other `GAME:*` until resumed | `GAME:paused` |
| `game.resumed` | Set state → `active`; re-sync each badge from the kept round state | Each badge's own state (`GAME:question_open`, `correct`, `ready_prompt`, …) |
| `question.opened` | Save `questionId`; show `?` | `GAME:question_open` |
| `question.closed` | Clear `questionId`; prompt ready/wait, or show yellow when `isFinalRound`. With `autoNext` (rounds that open by themselves: Leitner games, and class games with `autoAdvance`) no prompt: `question.countdown` follows | `GAME:ready_prompt`, `GAME:rounds_complete`, or nothing |
| `question.countdown` | Games whose rounds open by themselves (Leitner, or a class game with `autoAdvance`): the next round opens by itself in `opensInMs`, the game's reveal time (3–9 s, so one digit) | `GAME:countdown:<seconds>` |
| `game.ended` | Set state → `completed` | `GAME:ended` (or winner/loser) |
| `question.result` | Look up own pair in results (skip if already answered on scan) | `GAME:correct` or `GAME:wrong` |
| `game.ended` enriched | Check `isWinner` flag | `GAME:winner` or `GAME:loser` |

### Pico matrix display (GAME:\* BLE commands)

The Zero sends `GAME:<subcommand>` over BLE; the Pico renders the matching
pattern on its 8×8 LED matrix:

| BLE command | Pico `_game_state` | Matrix display | Duration |
| --- | --- | --- | --- |
| `GAME:mode` | `"mode"` | Capital white `G` (game-mode standby) | Until next command |
| `GAME:lobby` | `"lobby"` | Yellow 4×4 centre + green 2×2 top-right + red 2×2 bottom-right | Until next command |
| `GAME:lobby_joined` | `"lobby_joined"` | White 4×4 outline | Until next command |
| `GAME:active` | `"active"` | Solid green 4×4 centre square | Until next command |
| `GAME:question_open` | `"question_open"` | Question mark glyph; NFC polling starts | Until card scan or next command |
| `GAME:question_close` | `"question_close"` | Small white 2×2 centre dot | Until next command |
| `GAME:rounds_complete` | `"rounds_complete"` | Solid yellow 4×4 centre without lobby choice corners | Until game ends |
| `GAME:ready_prompt` | `"ready_prompt"` | Green 2×2 top-right and red 2×2 bottom-right | Until response or next command |
| `GAME:countdown:<s>` | `"countdown"` | Seconds left (5 4 3 2 1), blue after a right answer, red after a wrong one, else white; then the white 2×2 dot. Question melody stopped | Until `GAME:question_open` |
| `GAME:paused` | `"paused"` | Two white pause bars; NFC polling, question melody and countdown stopped | Until the Zero re-syncs on `game.resumed` |
| `GAME:ready` | `"ready"` | Green 2×2 top-right | Until next command |
| `GAME:wait` | `"wait"` | Red 2×2 bottom-right | Until next command |
| `GAME:ended` | `"ended"` | Scrolls `DONE`, then standby `G` | One-shot, then `G` |
| `GAME:correct` | `"correct"` | Blue filled circle | Until `question_close` / next |
| `GAME:wrong` | `"wrong"` | Red X | Until `question_close` / next |
| `GAME:winner` | `"winner"` | Fireworks animation, then standby `G` | One-shot, then `G` |
| `GAME:loser` | `"loser"` | Rain animation, then standby `G` | One-shot, then `G` |

### NFC card scan flow

This is the full path from physical card tap to server guess, for a single
question answer:

```text
1. Referee opens a question → server emits question.opened
2. Zero receives question.opened → sends GAME:question_open to Pico
3. Pico enters question_open state → NFC polling starts; shows ?

4. Player taps NFC card on badge
5. Pico reads card UID → sends TAG:<cardUid> over BLE to Zero
6. Pico shows brief green circle (5 s) then reverts to ? (duplicate-send guard)

7. Zero receives TAG: notification
8. Zero looks up UID in NFC_CARD_MAP → resolves slotLabel (A/B/C/D/E)
9. Zero POSTs { gameId, questionId, pairName, badgeName, cardUid, slotLabel }
   to /api/guesses (badgeName = the badge that scanned)
10. Server records one guess per badge per question (in Mode 2 each badge
    is its own player; a repeat scan from the same badge is rejected)

--- question remains open for other players to answer; it auto-closes once
    every joined player has guessed ---

11. Referee closes the question → server clears readiness, then emits
    question.closed and question.result
12. Zero receives question.closed → sends GAME:ready_prompt, or
    GAME:rounds_complete when isFinalRound is true
13. A question.result received after close does not overwrite the ready prompt
14. Pico shows green top-right and red bottom-right 2×2 choices
15. Player presses KEY1 ready or KEY3 wait
16. Zero POSTs readiness and sends GAME:ready or GAME:wait to Pico
17. Frontend updates the pair's between-round readiness badge
```

### Demo NFC card → answer slot map

| Physical card | Tag UID | Answer slot | Typical use |
| --- | --- | --- | --- |
| R12 Monkey | `5B:6F:B8:08` | **A** | Correct when the question’s correct option is A (e.g. “A Monkey”) → blue circle |
| W3 Clown | `DB:93:B7:08` | **B** | Wrong when A is correct → red X |

Any other / unknown UID is treated as **wrong** (red X). The same map lives in
`NfcCardService` (server seed), Demo Set assign, Zero `NFC_CARD_MAP`, and
`pair_config.py` `NFC_CARD_MAP_LOCAL`.

### Scan feedback on the Pico

| Stage | Behaviour |
| --- | --- |
| Card tap registered | Green 4×4 outline; Zero then sends correct/wrong |
| Correct answer revealed | Blue filled circle (immediate after guess POST) |
| Wrong answer revealed | Red X (immediate after guess POST) |
| Game winner at end | Fireworks |
| Game loser at end | Rain |

Correct/wrong feedback fires **immediately on card scan** once the guess
response returns `isCorrect`. `question.result` on close updates the
dashboard; devices that already answered skip a second animation.

---

## Start and join a game (referee → Zero → Pico)

End-to-end checklist for opening a lobby in the emoji-app **Referee Controls**
panel and joining from the Zero so both Zero and Pico show the lobby states.

### Prerequisites

1. **Matching `PAIR_NAME`** — Zero and Pico both load the same `PAIR_NAME`
   from `pair_config.py` (see [Configuration](#configuration)). The referee
   **Bound pairs** entry must use that exact string. If the Zero logs
   `PAIR_NAME='white'` but the UI shows `power-cable`, re-bind as `white`
   (or change the device config and restart). Join and WS rooms are keyed by
   this name; a mismatch means the controller never receives `game.opened`
   and KEY1 join does nothing useful.
2. **BLE link up** — Zero connected to `Pico-Client-<PAIR_NAME>` (Badges UI
   shows connected). In Mode 2, at least one roster badge must be connected;
   the others can join later. Sync a normal emoji first (menu 0 / pos 1) to
   confirm the pipe works.
3. **WebSocket** — Zero connected to the emoji-app server (`[WS] connected`
   in the Zero log). After hello it polls `GET /api/pairs/<PAIR_NAME>`.
4. **Versions** — Controller ≈ `0.7.5`, Pico ≈ `0.5.2` (see server
   `EXPECTED_*_VERSION`).

### Referee (emoji-app Game → Referee Controls)

| Step | UI action | Server effect |
| --- | --- | --- |
| 1 | Open the game detail page | Game may be `completed` / `ready` / `lobby` |
| 2 | If completed/cancelled: **Play Again** / **Restart** | State → `ready` (controllers get `game.ready` → standby `G`); pairs stay bound but `joined` resets |
| 3 | **Bind** the controller’s `PAIR_NAME` (chip or typed name) | `POST /api/games/:id/pairs` — pair appears under Bound pairs as `not joined` |
| 4 | Assign NFC card group if needed (**Reassign demo group**) | Cards available for later questions |
| 5 | **Open for Joining** | State → `lobby`; WS `game.opened` to that pair’s room; dashboard shows Lobby |

Do **not** press **Start Game** until the Bound pairs row shows `joined`.

### Zero + Pico display sequence

| Step | Operator action | Zero LCD | Pico matrix | Notes |
| --- | --- | --- | --- | --- |
| A | Menu **Others** → pos **4** (game) / confirm | Capital **G** (`mode`) | Capital **G** (`GAME:mode`) | Entering game mode always BLE-syncs Pico — even with no lobby yet |
| B | After referee **Open for Joining** | Yellow 4×4 + green/red choices (`lobby`) | Yellow 4×4 + green/red choices (`GAME:lobby`) | KEY1 joins; KEY3 leaves the pair unjoined |
| C | Press **KEY1** (pos) to join | White 4×4 outline (`lobby_joined`) | White 4×4 outline (`GAME:lobby_joined`) | `POST /api/games/:id/join`; UI Bound pairs → `joined` |
| D | Referee **Start Game** | Green then `?` (`question_open`) | Green then `?` (`GAME:question_open`) | Server auto-opens the next closed question so NFC arms immediately |
| E | Player taps NFC card | Correct/wrong glyph | Correct/wrong glyph | Pico sends `TAG:`; Zero POSTs guess |
| F | Question closes | `KEY1 READY  KEY3 WAIT` | Green 2×2 top-right + red 2×2 bottom-right | Readiness is reset for every bound pair |
| G | Player presses **KEY1** / **KEY3** | `READY` / `WAIT` | Matching green / red corner square | `POST /api/games/:id/readiness`; frontend updates live |

### What usually goes wrong

| Symptom | Likely cause |
| --- | --- |
| Pico keeps the last emoji after Zero enters game mode | Old Pico firmware without `GAME:mode`, or BLE not connected when entering game mode |
| Yellow lobby never appears after Open for Joining | `PAIR_NAME` ≠ bound pair name, or Zero WS disconnected (missed `game.opened` and poll 404) |
| KEY1 does nothing; UI stays `not joined` | `_join_pending` false — no lobby snapshot yet (fix pair name / WS / binding) |
| Bound pair shows wrong name | Re-bind using the name printed in Zero’s `[PAIR]` startup line |

### Suggested smoke test order

1. Start Pico → Zero → emoji-app.
2. Sync menu 0 / pos 1 (normal emoji) — Pico shows the emoji.
3. Enter game mode on Zero — both show **G**.
4. In referee: bind the Zero’s `PAIR_NAME`, **Play Again** if needed, **Open for Joining**.
5. Both devices switch to yellow lobby; press KEY1 — both show white outline; UI shows `joined`.
6. **Start Game** — both briefly show green active, then `?` (question auto-opens); tap an NFC card.

Mode 2 additions (Zero roster of two, e.g. `white` and `white-2`):

1. Both Pico slots read `connected` in the Badges station card; the header
   shows `2/2 badges`.
2. An emoji chosen on the Zero appears on both matrices.
3. After one `KEY1` join, both badges show the joined and question states
   with no badge key press, and the referee panel shows both badges joined
   under the `white` station.
4. Power on `white-2` after the question opens — it shows `?`.
5. Tap a card on `white` — only `white` shows correct / wrong; `white-2`
   stays on `?`. The `white` slot shows an `NFC · <slot>` chip.
6. Tap a card on `white-2` — it records its own guess, and the question
   auto-closes once both badges have answered. A second tap on the same
   badge is ignored.
7. At game end the leaderboard has one row per badge, and each badge shows
   its own winner / loser.
8. Power off `white` — `white-2` stays connected; the `white` slot drops.

---

## Platform icon / display reference

The table below maps every game event or state to its intended visual on each
of the three platforms, and to its Pico buzzer sound snippet.
Step 8 rows (correct/wrong/winner/loser) are implemented.

| # | Event / state | State id | Pico badge (8×8 LED matrix) | Zero game controller (LCD) | Emoji-app (Lucide icon) | Pico buzzer sound |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | **Game mode standby** | `mode` | Capital white `G` | Capital white `G` | *(n/a — referee uses game lifecycle)* | `sound_mode_standby` — single G3 pulse (196 Hz, 180 ms) |
| 2 | **Lobby — not yet joined** | `lobby` | Yellow 4×4 + green/red corner choices | Yellow 4×4 + green/red corner choices | `door-open` | `sound_lobby` — rising G3→C4 two-note (196→262 Hz) |
| 3 | **Lobby — joined, waiting** | `lobby_joined` | White 4×4 outline square (1 px border, black interior) | White 4×4 outline square (1 px border, black interior) | `hand-platter` | `sound_lobby_joined` — C5 confirmation ping (523 Hz, 200 ms) |
| 4 | **Game started / active** | `active` | Solid green 4×4 centre square | Solid green 4×4 centre square | `turntable` | `sound_game_active` — three-note C4→E4→G4 fanfare (262→330→392 Hz) |
| 5 | **Question open** | `question_open` | Question mark `?` glyph; NFC polling active | Question mark `?` glyph | `message-circle-question-mark` | `sound_question_beat` — looping 80s A-minor pentatonic synth beat (125 BPM, 16-step non-blocking sequencer) |
| 6 | **Card scanned** (tap acknowledged) | `card_scanned` | Green 4×4 outline square (1 px border); Zero then sends correct/wrong command immediately | Blue circle outline (correct) or red X (wrong) — Zero knows answer from `NFC_CARD_MAP` | Blue `circle` or red `x` (correct/wrong) | `sound_card_scanned` — double short 600 Hz beep (2 × 80 ms); beat stops here |
| 7 | **Correct answer** | `correct` | Blue filled circle | Blue filled circle | `circle` (blue) | `sound_correct` — rising C5→E5→G5→C6 xylophone jingle (523→659→784→1047 Hz) |
| 8 | **Wrong answer** | `wrong` | Red X | Red X | `x` (red) | `sound_wrong` — descending E4→A3 two-note (330→220 Hz) |
| 9 | **Question closed** | `question_closed` | Small white 2×2 centre dot | White 2×2 + `KEY1 READY  KEY3 WAIT` | `circle-help` | `sound_question_closed` — gentle C5 ping (523 Hz, 150 ms) |
| 10 | **Ready prompt** | `ready_prompt` | Green 2×2 top-right + red 2×2 bottom-right | White 2×2 + `KEY1 READY  KEY3 WAIT` | `circle-help` | `sound_ready_prompt` — two-note G4→C5 alert (392→523 Hz) |
| 10a | **Next round countdown** (rounds that open by themselves) | `countdown` | Seconds left, in the answer's colour | — | — | `sound_countdown` — 90 ms pulse each second: 660 Hz, 880 Hz on the last |
| 10b | **Game paused** | `paused` | Two white pause bars | Two white pause bars + `PAUSED` | *(referee state badge)* | — (silent) |
| 11 | **Ready** | `ready` | Green 2×2 top-right | White 2×2 + `READY` | `circle-check` | `sound_ready` — single E5 positive beep (659 Hz, 200 ms) |
| 12 | **Wait** | `wait` | Red 2×2 bottom-right | White 2×2 + `WAIT` | `circle-x` | `sound_wait` — single G3 low tone (196 Hz, 200 ms) |
| 13 | **All rounds complete** | `rounds_complete` | Solid yellow 4×4 centre without choice corners | Solid yellow 4×4 centre + `ROUNDS COMPLETE` | Player: `Game complete`; referee can end game | `sound_rounds_complete` — four-note C4→E4→G4→C5 fanfare (262→330→392→523 Hz) |
| 14 | **Game ended** | `game_ended` | Scrolls `DONE`, then goes dark | Text: `GAME OVER` (red) | `sparkles` | `sound_game_ended` — descending C5→G4→C4 (523→392→262 Hz) |
| 15 | **Game winner** | `winner` | Fireworks animation (animations menu — positive 1) | Fireworks animation (animations menu — positive 1) | `podium` *(app uses `Trophy` until Lucide ships `Podium`)* | `sound_winner` — triumphant C5→E5→G5→C5→E6 fanfare (523→659→784→523→1319 Hz) |
| 16 | **Game loser** | `loser` | Rain animation (animations menu) | Rain animation (animations menu) | `eye-closed` | `sound_loser` — sad A4→G4→E4→C4 descent (440→392→330→262 Hz) |

### Shared game-state logging

All three runtimes (Pico, Zero, React) emit the same narrative line when a
Platform icon state is reached. Grep / merge the three consoles to read the
game as a single story.

**Format** (one line per state transition):

```text
[GAME] <platform> | <state_id> | <Event / state label> | <optional detail>
```

| Field | Values |
| --- | --- |
| `platform` | `pico` · `zero` · `react` |
| `state_id` | Exact id from the **State id** column above |
| label | Exact **Event / state** text from the table (without markdown bold) |
| detail | Short platform-specific note (BLE command, icon name, pair, card UID, …) |

**Examples** (interleaved from three devices during one question):

```text
[GAME] zero | question_open | Question open | WS question.opened; BLE→GAME:question_open
[GAME] pico | question_open | Question open | ? glyph; NFC on
[GAME] react | question_open | Question open | icon=message-circle-question-mark
[GAME] pico | card_scanned | Card scanned | TAG:5B:6F:B8:08; green 4×4 outline
[GAME] zero | card_scanned | Card scanned | TAG→POST /api/guesses slotLabel=A
[GAME] zero | correct | Correct answer | guess isCorrect=true; BLE→GAME:correct
[GAME] pico | correct | Correct answer | blue filled circle
[GAME] react | correct | Correct answer | icon=circle pair=green slot=A
[GAME] zero | question_closed | Question closed | WS question.closed
[GAME] zero | ready_prompt | Ready for next question? | BLE→GAME:ready_prompt
[GAME] pico | ready_prompt | Ready for next question? | green top-right + red bottom-right
[GAME] zero | ready | Ready for next question | KEY1 ready POST
```

Rules:

- Log **when the state is reached on that platform** (display shown, icon
  updated, or BLE command sent) — not only when the WS event arrives.
- Use the table **label** verbatim so logs match the design doc.
- Keep `[GAME]` as the prefix so non-game logs (`[WS]`, `[BLE]`, `[NFC]`)
  stay separate; those may remain for transport debugging.
- BLE command names may differ slightly from `state_id`
  (`GAME:question_close` → log `question_closed`; `GAME:ended` → log
  `game_ended`). Always log the **state id**, and put the wire command in
  the detail field.

### Card scan → immediate correct/wrong flow

When a player taps an NFC card during an open question, the Zero already has
the full `NFC_CARD_MAP` (with `slotLabel` for each card UID). It can therefore
resolve the answer immediately without waiting for the question to close:

```text
1. Pico: card tapped → shows green 4×4 outline square (tap acknowledged)
2. Pico: sends TAG:<cardUid> to Zero over BLE
3. Zero: looks up cardUid in NFC_CARD_MAP → gets slotLabel
4. Zero: POSTs guess to /api/guesses (response confirms correctness)
5. Zero: shows blue circle (correct) or red X (wrong) on its own LCD
6. Zero: sends GAME:correct or GAME:wrong to Pico over BLE
7. Pico: shows blue filled circle (correct) or red X (wrong)
8. Emoji-app: receives nfc.tagged WS event → shows blue circle or red X
```

The Zero needs to know the correct answer at step 4. Options:

- The `POST /api/guesses` response can return `{ isCorrect: boolean }`.
- Alternatively, `question.opened` can carry the correct `slotLabel` so
  the Zero resolves it locally without a round-trip.

### Notes

- **Pico** displays are driven by `GAME:*` BLE commands from the Zero. The
  green 4×4 outline square is the generic tap-acknowledgment; the blue circle
  or red X follows immediately once the Zero resolves the answer.
- **Zero LCD** lobby squares mirror the Pico so both devices show the same
  state at a glance. The `?` glyph replaces the text `SCAN NOW` label so all
  three platforms share the same question-open symbol.
- **Emoji-app** icons are all from [Lucide](https://lucide.dev/icons/).
  Colour variants (blue `circle`, red `x`) are applied via Tailwind classes;
  the icon name itself is colour-neutral.
- **Fireworks / rain animations** already exist in the Zero and Pico animation
  libraries (accessible from the main menu). They are reused here as the
  winner/loser end-state displays, so no new animations need to be authored.

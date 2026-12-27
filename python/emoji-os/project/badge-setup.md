# Raspberry Pi Pico Emoji Badge Setup

Copy a `pair_config.py` onto the Pico next to `emoji-os-pico.py`. A sample
lives at `rainbow-connection/python/emoji-os/pair_config.py`. The Pico only
reads `PAIR_NAME` — do not copy the controller's `BADGE_NAMES` onto the badge.

Mode 1 — same name as the Zero:

```python
PAIR_NAME = "white"
```

Mode 2 — unique name that appears in the Zero's `BADGE_NAMES` roster:

```python
PAIR_NAME = "white-2"
```

That Pico advertises as `Pico-Client-white-2` and expects `PAIR:white-2`.
The controller `pair_config.py` must include this name:

```python
PAIR_NAME = "white"
BADGE_NAMES = ["white", "white-2"]
```

Name rules:

- Names are case-sensitive and must match the Zero roster exactly.
- Keep names short. Long `Pico-Client-<PAIR_NAME>` advertising names are
  truncated and the Zero will not find the badge.
- A Pico whose name is not in any Zero's `BADGE_NAMES` is never connected.

## NFC cards

In the same pair_config.py we also have a backup hardwired card NFC_CARD_MAP_LOCAL object that looks like this currently:

```py
NFC_CARD_MAP_LOCAL = {
    "5B:6F:B8:08": {"name": "R12 - Monkey", "display": "circle"},
    "DB:93:B7:08": {"name": "W3 - Clown",   "display": "x"},
    "2B:73:B8:08": {"name": "12",    "display": "A", "slotLabel": "A"},
    "4B:71:B8:08": {"name": "11",   "display": "B",   "slotLabel": "B"},
    "DB:69:B8:08": {"name": "10",    "display": "C",  "slotLabel": "C"},
    "1B:5D:B8:08": {"name": "D", "display": "D",     "slotLabel": "D"},
    "CB:61:B8:08": {"name": "9",     "display": "E",     "slotLabel": "5"},
}
```

## Buttonless badges

A Mode 2 badge does not need buttons. The Zero is the only input device:

- The Zero connects to the badge on its own (no badge key press).
- Emoji chosen on the Zero appear on every connected badge.
- Each badge is a **separate player** in emoji-app, keyed by its
  `PAIR_NAME`. It has its own guess, score, and winner / loser outcome.
- One `KEY1` press on the Zero joins every connected badge; each shows the
  lobby and question states.
- A badge powered on mid-game is synced to the current state (e.g. `?` while
  a question is open). If the station has already joined, the Zero joins
  that badge too.
- Each badge scans its own NFC card, once per question. A second scan on the
  same badge is ignored. The badge shows its own correct / wrong and, at the
  end, its own winner / loser.
- Badge names must be unique across every controller, because the server
  scores by badge name.

The badge firmware is the same `emoji-os-pico.py` for Mode 1 and Mode 2.

## Check the badge connected

On the Zero log, look for the badge's name:

```text
[BLE] connecting badgeName='white-2' at 28:CD:C1:...
[PAIR] sent 'PAIR:white-2' to 'white-2'
[PAIR] OK — paired badgeName='white-2' picoVersion='0.4.0'
```

In emoji-app **Badges**, the station card shows a `white-2` slot as
`connected` with the Pico version. A roster name with no powered badge reads
**not connected**.

## Required files

rainbow-connection\python\emoji-os\emoji-os-pico.py (saved as main.py)
rainbow-connection\python\emoji-os\emojis.py
rainbow-connection\python\emoji-os\large_image.py
rainbow-connection\python\emoji-os\ble_advertising.py

These depend on the following libraries installed on the pico:

- piicodev
- glowbit

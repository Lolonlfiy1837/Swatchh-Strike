# Swachh Strike

A fast 3D first-person browser game about keeping an Indian street clean. It plays like Counter-Strike's bomb and defuse mode, but nobody is killed. Cleaners wash, sweep and vacuum. Dirtiers splat, litter and plant a Trash Device.

**Play:** open `index.html` in any modern desktop browser (Chrome, Edge or Firefox). No install, no downloads.

## The idea

India's street cleanliness is everyone's job, and mess comes back fast when nobody keeps at it. Swachh Strike turns that into a team game:

- **Cleaners** keep the Mohalla clean and defuse the Trash Device.
- **Dirtiers** spread litter and stains and plant the Trash Device at site A or B.
- The Mohalla cleanliness meter is always on screen, so everyone sees the effect of their actions.

## How a match works

- 2 vs 2, with bots filling any empty seat.
- 6 rounds of 3 minutes, sides swap after 3. First to 4 round wins.
- 10 second buy phase. Spend Cutting Chai (the in-game money) at the Tapri menu.
- Dirtiers plant the device (3 s) at **Chai Corner (A)** or **Market Alley (B)**. It floods the site after 35 s.
- Cleaners defuse it (5 s), but only once the street is at least **65% clean**.
- If nothing is planted within 2 minutes, planting closes and Cleaners win once the street is 65% clean.
- No killing. Tools only blind, slow or stun, and every effect shows a clear title on screen.

## Map: Mohalla Chowk

A compact lane-based map inspired by the layout ideas of Counter-Strike and Call of Duty Search and Destroy:

- Three routes: **Long A**, **Mid** and **Bazaar**, with Short A and Short B connectors.
- Rooftop terrace at A and balcony at B, a Jharokha window, a gate, a peepal tree, a truck, kiosks, and a few cows.
- Callout names show under the minimap as you move.

## Tools

| Cleaners | Dirtiers |
|---|---|
| Pressure Washer | Paan and mud throwers |
| Neem-Foam Blaster | Litter launchers |
| Kachra-Zooka | Splat and grease tools |
| Turbo Jhadu | Smoke and clog tools |
| Monsoon Cloudburst (ultimate) | |

(Names in game may differ slightly; see the buy menu.)

## Controls

| Key | Action |
|---|---|
| W A S D | Move |
| Mouse | Look |
| Left click | Use tool |
| 1 to 5 | Switch tool |
| E (hold) | Plant or defuse |
| Space / Shift | Jump / sprint |
| Tab | Leaderboard: who cleaned and dirtied the most |

## Playing with friends

One player creates a room and shares the 4-digit code. Friends enter it to join. Some networks (college Wi-Fi, mobile data) block direct connections between devices; if a friend cannot join, try everyone on the same Wi-Fi or hotspot.

## Intel OpenVINO AI Coach

A small neural network runs on the player's own Intel PC through **OpenVINO** (NPU first on Core Ultra, otherwise AUTO or CPU). Everything stays local and works offline.

- The game sends 11 numbers about the round every second (cleanliness, time left, bin state, fuse, defuse progress, distances, cleanliness trend) to a local Python server over `ws://127.0.0.1:8000/infer`.
- The server runs `model.xml` and returns two numbers: the chance the Cleaners win the round, and which site (A or B) the Dirtiers will go for.
- An **AI Coach** panel under the minimap shows both, with the device used and the reply time.
- It changes gameplay too: bot Cleaners send the teammate nearest the predicted site to hold it before the plant.
- The model was trained (`train.py`) on about 42,000 snapshots from bot-only matches. On held-out data it picks the round winner about 63% of the time and the site about 82% of the time, so it is a coach and not an oracle.
- If the server is not running, the game plays exactly as before.

**Run it (Windows, Intel PC):** unzip `ai-coach`, double-click `run_windows.bat`, then open the game from the same PC (`index.html`). The panel appears after the first round starts.

Files in `ai-coach/`: `server.py` (OpenVINO + FastAPI), `model.xml` and `model.bin` (OpenVINO model), `model.onnx`, `train.py`, `training_data.json`, `requirements.txt`, `run_windows.bat`.

## Tech

- One self-contained HTML file.
- Three.js 0.149.0 (loaded from jsDelivr) for 3D.
- All models, textures and sounds are generated in code: the low-poly city, the textures, and the music (dhol, manjira and shehnai-style lead) via the Web Audio API.
- Intel OpenVINO + FastAPI for the on-device AI Coach (see above).
- Online play uses PeerJS (WebRTC) with host-authoritative game logic.
- Bots use a grid-based A* path finder and simple tactic rules.

## Status and honest notes

- Tested with automated bot matches and mock-room online tests. Not yet play-tested at length on real hardware.
- Bots stay on the ground and do not use rooftops.
- The AI Coach was run and tested on a CPU only (no NPU available while building); on an Intel Core Ultra the server picks the NPU automatically.

## Credits

Built by Aman and Arnav with Claude (Anthropic) as a social impact game for cleanliness awareness.

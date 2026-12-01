# OpenLab Movement Game — TUKE Hands-Off

A memory game for the real room: the lamps of
[OpenLab](https://kpi.fei.tuke.sk/openlab) at FEI TUKE show a path, the player memorizes it and
walks it, and the ceiling cameras check every step. Driven by Python through the
[`tuke-openlab`](https://git.kpi.fei.tuke.sk/open-lab/tuke-openlab-sdk) SDK.

Course: *Hands-Off — Distributed architectures*, 2026/2027.

## The game

1. **Platform.** A 3×3 yellow platform lights up around lamp 1. The first person who stands on it
   for 1 s becomes the player; from now on only this person is followed, everybody else in the room
   is ignored.
2. **Memorize.** The path appears lamp by lamp in blue, the last lamp — the **finish** — in yellow.
   After 7 s the blue lamps go out, only the finish stays on. *"Go!"*
3. **Walk.** Every lamp of the path you step under turns green. Walking along the route line between
   two lamps, standing on the platform or on green lamps is fine.
4. **Wrong step.** Step anywhere else and a **red wave** runs through the room from that spot (the
   platform, the green lamps and the finish stay lit). Go back to the last green lamp and continue.
   Three wrong steps per level and the game is over.
5. **Level done.** A green wave spreads from the finish, then the path flashes white and green.
   The next level starts on the platform again.

| Level | Path | Lamps |
| --- | --- | --- |
| 1 | Straight along the middle row | 31 → 45 (15 lamps) |
| 2 | Zig-zag between the rows to the middle of the room | 4, 5, 6, 33, 60, 61, 62, 35, 8, 9, 10, 37, 64, 65, 66, 39, 12, 13 (18 lamps) |

In the lab the game talks through the room speakers (*"Stand on the yellow platform"*,
*"Halfway there!"*, *"Wrong step! Go back to the last green light. 2 attempts left."* …).
`Ctrl+C` stops the game and turns all lamps off.

## Authors

| Name | GitHub |
| --- | --- |
| Mark | [@MisterMog25](https://github.com/MisterMog25) |
| Nikita | [@nikitazybin](https://github.com/nikitazybin) |
| Tymofii | [@n0stylist](https://github.com/n0stylist) |

### Who did what

| Author | Part | Where |
| --- | --- | --- |
| Nikita | The yellow start platform and waiting for the first player on it; lamp movement helpers and animations | `Lamps.py` (`make_start_position`), `wait_for_player` |
| Mark | Path preview with the yellow finish; following the player step by step (route tolerance, one skipped lamp allowed, wrong step confirmed over several frames, attempts, coming back after a mistake); the red wave; reading camera positions | `show_path`, `walk_path`, `splash`, `parse_players`, `PositionFeed`, `dist_to_segment` |
| Tymofii | Lamp coordinate map and the nearest lamp to a person; voice through the room speakers; levels, the final game in one file and the celebration | `LIGHT_POSITIONS`, `find_nearest_light`, `Voice`, `main` |

## Requirements

- [`uv`](https://docs.astral.sh/uv/getting-started/installation/) — installs Python 3.14 and the
  dependencies for you (no manual Python install, no `pip`, no need to activate anything)
- Access to the OpenLab MQTT broker. Inside the university network it just works; from outside,
  connect the **TUKE VPN** first
  ([Check Point VPN](https://uvt.tuke.sk/sk/vzdialeny-pristup-cez-vpn), server `remote.tuke.sk`)
- For the real game: being **in OpenLab** — the cameras have to see you

## Getting started

```bash
git clone https://github.com/MisterMog25/my-openlab-experiment.git
cd my-openlab-experiment
uv sync                                   # creates .venv/ from uv.lock
uv run openlab-movement/movement_game.py  # simulator
```

In the simulator the lamps are on the light page, and the person is placed on the map page — both on
the same topic (`nz696iv` by default, change it with `--topic`):

```
https://openlab.kpi.fei.tuke.sk/simulator/light/<topic>
https://openlab.kpi.fei.tuke.sk/simulator/map/<topic>
```

To play in the lab — real lamps, real cameras, voice from the room speakers:

```bash
uv run openlab-movement/movement_game.py -P
```

## Project structure

```
openlab-movement/
├── movement_game.py   # the game: levels, platform, path preview, step tracking, waves, voice
├── Lamps.py           # lamp helpers: the start platform (make_start_position), moves, animations
└── README.md
```

## How it works

```
ceiling cameras ──► openlab/unifiedMapPositions/output ──► PositionFeed (queue of frames)
                                                               │
                                                     nearest lamp to the player
                                                               │
                                                          game logic
                                                               │
                lamps ◄── lights topic ◄───────────────────────┤
        room speakers ◄── openlab/audio ◄──────────────────────┘
```

Everything goes over **MQTT** through `openlab.kpi.fei.tuke.sk`: the camera system publishes the
position of every person in the room (`[{"Id": ..., "Position": {"X": ..., "Y": ...}}]`), the game
publishes colours for the lamps and sentences for the speakers. Nothing talks to the devices
directly — that is the *distributed architecture* part of the assignment.

- **Where is the player?** Every lamp has a position in meters on the floor (`LIGHT_POSITIONS`:
  3 rows × 27 columns, 0.77 m between columns, 2 m between rows). The player stands under the lamp
  that is closest to their position.
- **Is the step right?** The next lamp of the path (or the one after it, if the camera missed a
  frame) counts as a step. Being within `TOLERANCE_M` of the route line, on the platform or on a green
  lamp is fine. Anything else is a wrong step, but only after it lasts `GRACE_S` and `CONFIRM_FRAMES`
  camera frames, so one noisy frame doesn't cost an attempt.
- **Simulator vs. lab.** With `-P` positions come from the cameras and colours go to the real lamps;
  without it both use the simulator topic `experiments/mapPositions/<topic>/#`. The same code runs
  in both.

## Settings

At the top of `movement_game.py`:

| Setting | Default | What it does |
| --- | --- | --- |
| `LEVELS` | 2 levels | the paths, one list of lamp ids per level |
| `START_LAMP` | `1` | the platform is drawn around this lamp |
| `ATTEMPTS` | `3` | wrong steps allowed per level |
| `STEP_S` | `0.4` | seconds between lamps when the path appears |
| `HOLD_S` | `7.0` | seconds the whole path stays visible |
| `DWELL_S` | `1.0` | seconds on the platform before the game starts |
| `TOLERANCE_M` | `0.5` | how far from the route line is still OK, in meters |
| `GRACE_S`, `CONFIRM_FRAMES` | `0.3`, `2` | how long a wrong position must last to count |
| `LOST_TIMEOUT_S` | `15.0` | game over if the player is not seen this long |
| `OFFSET_X`, `OFFSET_Y` | `-1.0`, `-3.0` | shift the lamp map to match the camera coordinates |

## Useful commands

```bash
uv run openlab-movement/movement_game.py                  # simulator, topic nz696iv
uv run openlab-movement/movement_game.py --topic my-room  # simulator, your own topic
uv run openlab-movement/movement_game.py -P               # the lab: lamps, cameras, speakers
uv run openlab-movement/movement_game.py -P --mute        # the lab without the speakers
```

## Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| `TimeoutError: timed out` on start | Not on the university network and no VPN. Connect the TUKE VPN. To test the broker: `nc -vz openlab.kpi.fei.tuke.sk 8883` |
| *"Stand on the yellow platform"* and nothing happens | In the simulator: put a person on the platform on the map page with the same topic. In the lab: stand on the yellow lamps for a full second. |
| The game starts by itself or follows someone else | The cameras see everybody. Whoever is on the platform for 1 s first becomes the player — make sure nobody sits or stands there. |
| *"Wrong step"* although you are on the path, or lamps turn green late | The camera coordinates don't match the lamp map exactly. Walk right under the lamps; adjust `OFFSET_X` / `OFFSET_Y` or raise `TOLERANCE_M`. |
| *"I can't see you anymore"* | The camera lost the player for 15 s (left the room, hidden behind something, or got a new id). Start again. |
| No voice | The voice only plays in the lab (`-P`) and not with `--mute`; in the simulator the sentences are printed in the terminal. |

## Resources

- [Lights API](https://pages.kpi.fei.tuke.sk/kpi/hands-off/02/api.html) — services, colours, examples
- [tuke-openlab SDK](https://git.kpi.fei.tuke.sk/open-lab/tuke-openlab-sdk) — source, `docs/`, `examples/`
- [OpenLab platform](https://kpi.fei.tuke.sk/openlab)
- [`../light-show`](../light-show) — our first project in OpenLab, the light show

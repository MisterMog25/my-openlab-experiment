# OpenLab Movement Game - TUKE Hands-Off

A memory game for the real room: the lamps of
OpenLab shows a path, the player memorizes it and
walks it, and the ceiling cameras check every step.


## The game

1. A 3×3 yellow platform lights up around lamp 1. The first person who stands on it
   for 1 s becomes the player; from now on only this person is followed, everybody else in the room
   is ignored.
2. The path appears lamp by lamp in blue, the last lamp - the finish - in yellow.
   After 7 s the blue lamps go out, only the finish stays on.
3. Every lamp of the path you step under turns green.
4. Lose:  Step anywhere else and a red wave runs through the room from that spot. Go back to the last green lamp and continue.
   Three wrong steps per level and the game is over.
5. Win:  A green wave spreads from the finish, then the path flashes white and green.
   The next level starts on the platform again.

| Level | Path | Lamps |
| --- | --- | --- |
| 1 | Straight along the middle row | 31 → 45 (15 lamps) |
| 2 | Zig-zag between the rows to the middle of the room | 4, 5, 6, 33, 60, 61, 62, 35, 8, 9, 10, 37, 64, 65, 66, 39, 12, 13 (18 lamps) |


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


## Getting started

```bash
git clone https://github.com/MisterMog25/my-openlab-experiment.git
cd my-openlab-experiment
uv sync                                   
uv run openlab-movement/movement_game.py  # simulator
```

In the simulator the lamps are on the light page, and the person is placed on the map page — both on
the same topic (`nz696iv` by default, change it with `--topic`):

```
https://openlab.kpi.fei.tuke.sk/simulator/light/nz696iv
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

## Useful commands

```bash
uv run openlab-movement/movement_game.py                  # simulator, topic nz696iv
uv run openlab-movement/movement_game.py --topic my-room  # simulator, your own topic
uv run openlab-movement/movement_game.py -P               # the lab: lamps, cameras, speakers
uv run openlab-movement/movement_game.py -P --mute        # the lab without the speakers
```



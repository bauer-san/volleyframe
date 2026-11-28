# Volleyframe

Synthetic 6-on-6 indoor volleyball with two referees and four configurable cameras, rendered in the browser. It
produces ground truth for multi-view player and referee tracking in two ways:

- **Live feed over MQTT**: ball, player, referee and camera state, plus game events, published every tick.
- **Synchronized recorder**: one MP4 per camera, frame-locked to per-frame ground truth, saved as a ZIP.

Volleyframe is built from [hoopframe](https://github.com/bauer-san/hoopframe) (its basketball counterpart, at commit
`751a676`). The cameras, rendering, recorder, MQTT feed, ground-truth format, athlete model and test hooks are
hoopframe's. The court, hall, net, ball, uniforms, game and poses are volleyball's own.

**Status: phase 2 of 4.** Full matches are played: serve, receive, set, attack, block, dig and cover, rally scoring,
rotation, the libero, sets, side switches and new matches, continuously. Next: line judges and a moving second
referee, then tuning the game statistics against real matches.

Everything is in `index.html`. Open it directly in **Chrome or Edge** (double-click it, or serve the folder with
`python3 -m http.server`). Three.js, mqtt.js and mp4-muxer load from jsDelivr at pinned versions; there is no build
step.

## The scene

- **Court:** 18 × 9 m, measured to the outer edges of the 5 cm lines. The centre line runs under the net. Attack
  lines are 3 m from the centre line's axis, and each is extended past both sidelines by five 15 cm marks, 20 cm
  apart. Service-zone marks are 15 cm long, 20 cm behind each end line. The court is orange and the free zone blue.
  The floor is a semi-matte synthetic surface, so in cinematic mode its reflections are about a third as strong as
  hoopframe's lacquered maple.
- **Hall:** the free zone extends 6.5 m beyond the end lines and 5 m beyond the sidelines, with walls at its edge.
  The clear height is 10 m, with LED panels in the ceiling. The scorer's table and both team benches are on the `-z`
  side, and two rows of spectator benches are on the `+z` side.
- **Net:** the top of the net is at 2.43 m (men), or 2.24 m (women) with `#net-women` in the URL. The net is 1 m deep
  and 10 m long, with a 10 cm black mesh, a 7 cm white top band, a 5 cm bottom band and 5 cm side bands over the
  sidelines. Red-and-white antennas (1.8 m long, 10 mm across, 80 cm above the net) sit on the outer edge of each
  side band. Round padded posts stand 1 m outside the sidelines, 2.55 m tall.
- **Ball:** 0.105 m radius (65–67 cm circumference), with panels in yellow, blue and white.
- **Teams:** HARBOR (HAR) and MESA (MSA), seven players each. The rotation order is a 5-1 system: setter, outside,
  middle, opposite, outside, middle. The libero wears a jersey of a contrasting colour and is shorter (about
  1.78–1.88 m against 1.92–2.08 m). Players wear short-sleeved jerseys, short shorts and knee pads. Each player has a
  serve style drawn from the seed: jump serve, jump float or standing float, depending on their role.
- **Referees:** the first referee stands on a stand behind the `+z` post. The platform (1.20 m, or 1.01 m with the
  women's net) puts their head 50 cm above the top of the net. The second referee stands on the floor behind the
  `-z` post, in front of the scorer's table. Both turn to follow the ball. They wear a dark polo with a white collar
  and dark trousers.

## The game

**A rally.** At the whistle the server waits 1.2–3 s and tosses.

- **Serve:** a float serve is struck standing, a jump float after two steps and a small jump, and a jump serve after
  a three-step approach and a full jump, from just behind the end line. About 6% of serves go into the net and 7% out.
- **Receive:** the receiving team's passers (not the setter or the front-row middle) leave a ball that is going out
  and play one that is coming in. The player who can reach it first, if anyone can, takes it with a forearm pass.
  Its quality (perfect, good, poor, or a shank that ends the rally) depends on the serve style.
- **Set:** the setter (or, if the setter can't get there, the nearest other player) sets one of the following:
  - the outside hitter high on the left
  - the opposite on the right
  - a quick to the middle, off a good pass
  - a back-row attack from behind the attack line: a pipe by the back-row outside, or from the right by the
    back-row opposite or setter

  The choice depends on the pass, and a hitter is only set if they can get to the ball in time. With nobody to
  set, the ball goes over as a free ball.
- **Attack:** hitters wait at the start of their approach, then run in and jump so that the top of the jump meets
  the ball. The other team reads the set: one to three front-row blockers who can get there in time jump in front
  of the hitter, and the others defend. An attack ends as one of:
  - a hard line or cross-court shot, a tip or a roll shot
  - out, or into the net
  - stuffed by the block back to the hitter's side (where a teammate may cover it)
  - deflected up by the block to the blockers' side
  - deflected off the block and out (a tool)

  A clean attack is dug if a defender can reach it, and then about half the time.
- **Ball flight:** the ball follows an exact parabola between contacts. Jump serves and spikes dip faster, as
  topspin does, and floats and sets fall under plain gravity; there is no air drag. Every contact is planned when
  the previous one happens (who, where, when), and a player is only given a ball they can reach.
- **The net:** a ball into the net drops on the side it came from. A ball crossing outside an antenna is a fault.
  Walls and ceiling are out.
- **The point:** the rally ends when the ball lands or goes out. A ball landing in a team's court loses the point
  for that team; a ball landing out loses it for the team that touched it last. Touching a line is in. The reason
  is `ace`, `kill`, `block`, `free_ball`, `service_error`, `attack_error`, `block_error` or `free_ball_error`, from
  the last serve, attack, stuff block or free ball and who won the point.

**Between rallies:**
- **Scoring and rotation:** rally scoring. A team that wins the point on the other team's serve rotates and serves.
- **Libero:** the libero replaces whichever middle blocker is in the back row, except while that middle is serving.
  The replaced middle waits in the libero replacement zone on the bench side. Exchanges happen between rallies.
- **Ball return:** the nearest player on the side where the ball died fetches it. They throw it to the server on
  the same side, or roll it under the net to the other side.
- **Formations:** players walk to the serve-receive or serving formation for the next serve. Both formations obey
  the overlap rule.

**Sets and matches:** sets to 25 (the fifth to 15), won by 2, best of five.
- **Ends:** teams change ends between sets, walking round the posts, and at 8 points in the fifth set.
- **First serve:** the first serve alternates by set, and the fifth set has a new toss.
- **Breaks:** at least 20 s between sets and 15 s after a match, which is shorter than real play.
- **Continuous play:** a new match starts after each one, keeping the ends as they are.

**Statistics** (8 seeds × 1 hour of game time, 1,554 rallies):

| Measure | Value |
| --- | --- |
| Pace | A rally every 18.5 s (serve to dead ball: median 5.7 s, 90th percentile 10.2 s) |
| Attacks per rally | 1.22 |
| How points end | Kill 60%, block 14%, service error 11%, attack error 11%, ace 4% |
| Points won | HAR 49%, MSA 51% (no team bias beyond chance) |

Against top-level men's volleyball (kills nearer 50%, blocks nearer 10%, aces 5–6%), kills and blocks are high and
aces low. These are not tuned yet.

## Contacts

At each contact the ball is where the rig's hands are. Median distance from the ball centre to the hitting wrist
(attack, serve) or between the wrists (the rest), measured over 300 s of seed 1:

| Contact | Median distance | Contact | Median distance |
| --- | --- | --- | --- |
| Receive | 0.08 m | Attack | 0.12 m |
| Set | 0.14 m | Serve | 0.18 m |
| Dig | 0.16–0.22 m | Block | 0.17–0.24 m |

That is the hand or forearm plus the ball's radius. The contact offsets in `CONTACT` are calibrated to this.

## Cameras

| Camera | Default |
| --- | --- |
| CAM 1 End High | On the `-x` end wall, 7 m up, the whole court in view |
| CAM 2 Sideline | On the `-z` wall above the scorer's table, 6 m up, 3 m off centre so the post and second referee don't block the middle |
| CAM 3 Player Follow | Follows whoever has the ball or plays it next, or a chosen player |
| CAM 4 Top-Down | Under the ceiling, looking straight down, wide enough to include the server |

Every camera's position, look-at target, field of view, aspect ratio and output resolution can be changed in the
**Cameras** tab. **Follow a player** and **Track ball** work as in hoopframe. Keys 1–4 pick the program camera, and
space pauses.

## Live feed (MQTT)

Browsers can only reach MQTT over WebSockets, so the broker needs a WebSocket listener (for Mosquitto, add
`listener 9001` with `protocol websockets`). In **Data out**, set the broker URL and press **Connect**. If the page is
served over HTTPS, the broker must be `wss://`.

| Topic | QoS | Payload |
| --- | --- | --- |
| `volleyframe/frame` | 0 | Full snapshot for one tick: the same object as a `groundtruth.jsonl` line |
| `volleyframe/ball` | 0 | `pos`, `vel` (null while held), `state`, `holder`, `touch` |
| `volleyframe/players` | 0 | All fourteen players (twelve on court) |
| `volleyframe/player/<id>` | 0 | One player, e.g. `volleyframe/player/HAR-9` |
| `volleyframe/referees` | 0 | Both referees |
| `volleyframe/camera/<1-4>` | 0 | Calibration `K`, `R`, `t` and, if enabled, 2D `annotations` |
| `volleyframe/events` | 1 | Game events (below), `recording_start`, `recording_stop` |
| `volleyframe/recorder` | 1 | Recording start/stop markers with `take` and frame counts |
| `volleyframe/status` | 1, retained | `online`, session, seed, roster, referees. A last-will message flips it to `online: false` |

Every message carries `session`, `frame`, `t` (simulation seconds) and `wall_ms`. The topic prefix can be changed.

### Events

| Event | When | Fields besides `type`, `seq`, `session`, `frame`, `t` |
| --- | --- | --- |
| `match_start`, `set_start` | A match or set begins | `match` or `set`, `serving`, `court_side` |
| `serve_ready` | The whistle for a serve | `team`, `server`, `set`, `score`, `rotation` |
| `toss` | The server tosses | `rally`, `player`, `team`, `style` |
| `serve` | The serve is struck | `rally`, `player`, `team`, `touch`, `pos`, `style`, `speed`, `intended` (`in`, `out`, `net`) |
| `receive` | A serve or free ball is passed | `rally`, `player`, `team`, `touch`, `pos`, `quality` (`perfect`, `good`, `poor`, `error`) |
| `set` | Second contact to a hitter | … `to`, `set_type` (`high`, `right`, `quick`, `pipe`, `back_right`) |
| `attack` | The hit | … `attack_type`, `shot` (`line`, `cross`, `tip`, `roll`; for a clean attack), `intended` (`in`, `out`, `net`, `stuff`, `touch`, `tool`), `blockers` |
| `block` | The ball meets the block | … `result` (`stuff`, `touch`, `tool`), `blockers` (ids); a block is not a team touch, so `touch` is 0 |
| `dig` | A spike, a block deflection or a stuffed ball (`cover: true`) is played up | … `quality` |
| `free_ball` | The ball sent over with no attack | … |
| `net` | The ball hits the net | `rally`, `team` (last touch), `pos` |
| `fault` | `kind: "outside_antenna"` | `rally`, `team` |
| `rally_end` | The ball is dead | `rally`, `winner`, `reason`, `player` (the server, hitter or blocker credited or blamed), `last_touch`, `landed`, `in_court`, `side_out`, `score` |
| `rotation` | The side-out team rotates | `team`, `rotation` |
| `libero_replacement` | Between rallies | `team`, `in`, `out`, `position` |
| `pickup`, `throw`, `roll` | Fetching the ball for the server | `player`, or `from` and `to` |
| `set_end`, `match_end` | | `set` or `match`, `winner`, `score` or `sets` |
| `side_switch` | Teams change ends | `set`, `court_side` |

## Synchronized recorder

As in hoopframe: tick the cameras, pick the frame rate (24, 30, 48 or 60 fps), bitrate, shutter angle and maximum
length, and press **Start recording**. Each captured frame advances the game by exactly `1/fps` and renders every
ticked camera at its own output size. With a shutter angle above 0°, sub-frames across the exposure are averaged in
linear light for motion blur. Capture runs as fast as the GPU allows, not in wall-clock time.

The ZIP (`volleyframe_<session>_takeNN.zip`) contains `camN_<name>.mp4` (H.264, or VP9 or AV1 if H.264 is unavailable),
`groundtruth.jsonl` (line `k` is video frame `k` in every camera), `events.jsonl` and `manifest.json` (format
`volleyframe/1`: fps, frames, seed, cameras, roster, court and net dimensions, coordinate conventions).

### Ground-truth line

The layout is hoopframe's, so tools built for hoopframe's output read it. Basketball-only fields (`possession`,
`attack_dir`, `transition`, `ball.pass_to`, `ball.shot_id`) are absent, and volleyball adds its own:

```jsonc
{
  "session": "20261128T010523-016f", "seed": 7, "frame": 100, "t": 7.2333,
  "exposure": { /* while recording: shutter, sub-frame times, 3D ball path */ },
  "sport": "volleyball", "phase": "rally", "match": 1, "set": 1, "rally": 1, "serving": "MSA",
  "score": { "HAR": 0, "MSA": 0 }, "sets": { "HAR": 0, "MSA": 0 },
  "rotation": { "HAR": 1, "MSA": 1 }, "court_side": { "HAR": -1, "MSA": 1 },
  "ball": { "pos": [x, y, z], "vel": [vx, vy, vz], "state": "flight", "holder": null,
            "touch": { "team": "HAR", "count": 2, "last": "HAR-3", "kind": "set" } },
  "players": [{
    "id": "HAR-9", "track": 1, "team": "HAR", "number": 9, "role": "outside", "libero": false,
    "on_court": true, "rotation_position": 2,
    "height_m": 2.0, "pos": [x, jump_height, z], "vel": [vx, vy, vz], "yaw": 1.57, "speed": 3.2,
    "action": "approach", "airborne": false, "has_ball": false,
    "keypoints": { "head_top": [x, y, z] /* … 18 joints */ }
  }],
  "referees": [{ "id": "REF-1", "track": 14, "role": "first_referee", "height_m": 1.84, "pos": [0, 1.2, 6.05],
                 "vel": [0, 0, 0], "yaw": 3.14, "speed": 0, "keypoints": { /* same 18 joints */ } }],
  "cameras": [{ "id": 1, "name": "End High", "K": [[]], "R": [[]], "t": [], "annotations": {
    "players": [{ "id": "HAR-9", "track": 1, "in_frame": true, "bbox": [x, y, w, h], "occlusion": 0.0,
                  "keypoints_2d": [[u, v, visibility]] /* … */ }],
    "referees": [], "ball": { "in_frame": true, "center": [u, v], "radius_px": 3.1 /* … */ } } }]
}
```

- `phase`: `serve_ready` (whistle to toss), `rally` (toss to dead ball), `dead` (between rallies), `set_break`,
  `match_end`.
- `rotation` counts from 1 (the starting lineup) and adds 1 per rotation, wrapping after 6. `court_side` is the half
  each team plays (`-1`: `-x`, `+1`: `+x`); it changes between sets.
- `ball.state`: `held` (by `holder`), `flight` (in the air during play, including the toss and throws to the server),
  `dead` (after the rally, bouncing and rolling). `ball.touch` is the team in possession during a rally, its
  contacts so far (0 after a block), the last player and the kind of contact.
- `action`: `ready`, `block_ready`, `serve_ready`, `serve`, `pass`, `dig`, `set`, `free`, `approach`, `spike`, `block`,
  `carry`, `catch`, `throw`, or `none` (walking or standing).
- Players off court (the replaced middle) have `on_court: false` and `rotation_position: null`.
- A referee's `pos[1]` is the height they stand at: the platform height for the first referee, 0 for the second.

**Conventions**

- **World:** metres, right-handed. The origin is the centre of the court, under the net, at floor level. The net is
  the plane `x = 0`. `+y` is up. The scorer's table and the second referee are on the `-z` side, and the first
  referee's stand is on `+z`. Player `yaw` is in radians, facing `(sin yaw, 0, cos yaw)`.
- **Cameras:** pinhole, no distortion, OpenCV convention: `[u v 1]ᵀ ~ K (R·X + t)`.
- **Keypoints:** `head_top, head, neck, shoulder_l/r, elbow_l/r, wrist_l/r, pelvis, hip_l/r, knee_l/r,
  ankle_l/r, toe_l/r`. 2D visibility: `0` behind the camera, `1` outside the image, `2` inside the image.
- **Occlusion:** the fraction of head, pelvis and both knees hidden by other players' and referees' bodies. The net,
  posts, referee stand, furniture and spectators are not tested.
- **IDs:** players are `<team>-<number>`. `track` is 0–6 for HAR and 7–13 for MSA, in rotation order (setter,
  outside, middle, opposite, outside, middle, libero). Referees are `REF-1` (first) and `REF-2` (second), with
  `track` 14 and 15. Track numbers are stable for the whole session.

## Reproducibility

The game logic runs on a seeded generator (`#seed-123` in the URL, or **Data out → Reproducibility**). The same
seed gives the same game, event for event, independent of frame rate or recording. Advancing a seed frame by frame
and in 10 s jumps gives identical events. The seed decides the tosses, each player's height, looks and serve style,
and every outcome in the game. Cosmetic detail (floor texture, spectators, ball and jersey textures, the referees'
looks) uses its own fixed generator.

Phase 2 changed the game for every seed compared with phase 1: there are now seven players per team, and the seed is
drawn on for the whole game.

## Test hooks

`window.volleyframe.advance(s)`, `advanceTo(t, withAnimation)`, `pose()`, `referees()`, `snapshot()`, `events()`
and `profile()` fast-forward, inspect and time the simulation, as hoopframe's do. `snapshot()` returns the current
ground-truth line. `events()` returns the events since its previous call, and the first call starts the log. They
do not render or record. To start a recording piece at time `t` with poses that match an unbroken run, call
`advanceTo(t - 0.5)` and then `advanceTo(t, true)`.

## Limitations

- No line judges, timeouts, substitutions (other than the libero), scoreboard, referee signals, or faults other than
  the ball (no net touches, foot faults or double contacts).
- Statistics are not tuned to real play yet (see above).
- No air drag. Topspin is a constant extra downward pull, and float serves don't wobble.
- Players don't collide with the net, posts, stand or furniture: the centre line stops them during play, and
  between rallies they walk round the posts to change sides. They step round each other and round the referees.
- The ball passes through bodies except at planned contacts. A dig made at full stretch can be 0.3–0.4 m from the
  hands.
- Hoopframe's play-by-play commentary is not carried over; it is basketball-specific.
- WebCodecs and the MP4 muxer need a current Chromium-based browser. The images are synthetic: procedurally animated
  players, no lens distortion, rolling shutter or sensor noise.

## Licence

Copyright 2026 Ethos Engineering LLC. The code is licensed under the Apache License 2.0 ([LICENSE](LICENSE)); each code
file carries SPDX tags. Third-party components keep their own licences: Three.js, mqtt.js and mp4-muxer load from
jsDelivr at runtime and are MIT licensed by their authors.

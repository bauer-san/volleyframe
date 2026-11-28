# Volleyframe

**Live demo: <https://bauer-san.github.io/volleyframe/>** (GitHub Pages; URL options go after `#`, for example
<https://bauer-san.github.io/volleyframe/#seed-1&men>). The site is served over HTTPS, so the MQTT broker must be
`wss://`.

Synthetic 6-on-6 indoor volleyball with two referees, two line judges and four configurable cameras, rendered in the
browser. It
produces ground truth for multi-view player and referee tracking in two ways:

- **Live feed over MQTT**: ball, player, referee and camera state, plus game events, published every tick.
- **Synchronized recorder**: one MP4 per camera, frame-locked to per-frame ground truth, saved as a ZIP.

Volleyframe is built from [hoopframe](https://github.com/bauer-san/hoopframe) (its basketball counterpart, at commit
`751a676`). The cameras, rendering, recorder, MQTT feed, ground-truth format, athlete model and test hooks are
hoopframe's. The court, hall, net, ball, uniforms, game and poses are volleyball's own.

**Status: phase 3 of 4.** Full matches are played continuously, with officials who move and signal, faults they call,
and game statistics tuned to the FIVB's Volleyball Nations League 2024 averages. It is a women's match by default;
`#men` in the URL plays a men's match.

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
  side, and two rows of spectator benches (the back row higher) are on the `+z` side, with 42 seated spectators.
- **Net:** the top of the net is at 2.24 m (women, the default), or 2.43 m with `#men`. The net is 1 m deep
  and 10 m long, with a 10 cm black mesh, a 7 cm white top band, a 5 cm bottom band and 5 cm side bands over the
  sidelines. Red-and-white antennas (1.8 m long, 10 mm across, 80 cm above the net) sit on the outer edge of each
  side band. Round padded posts stand 1 m outside the sidelines, 2.55 m tall.
- **Ball:** 0.105 m radius (65–67 cm circumference), with panels in yellow, blue and white.
- **Teams:** HARBOR (HAR) and MESA (MSA), seven players each. The rotation order is a 5-1 system: setter, outside,
  middle, opposite, outside, middle. The libero wears a jersey of a contrasting colour. Players wear short-sleeved
  jerseys, short shorts and knee pads. Heights are drawn within ±6 cm of typical heights by role (typical values,
  not from the FIVB report):

  | Role | Women | Men |
  | --- | --- | --- |
  | Setter | 1.80 m | 1.94 m |
  | Outside | 1.86 m | 1.97 m |
  | Opposite | 1.87 m | 2.00 m |
  | Middle | 1.91 m | 2.04 m |
  | Libero | 1.71 m | 1.85 m |

  Each player has a serve style drawn from the seed (jump serve, jump float or standing float, depending on role;
  fewer jump serves in the women's game). Women jump 0.62 m to attack and 0.48 m to block, men 0.8 m and 0.6 m.
  Serves travel at 11.5–19.5 m/s for women and 12.5–23 m/s for men, and spikes at 15–20 and 18–24 m/s.

## Officials

| Official | Id | Where | Calls |
| --- | --- | --- | --- |
| First referee (R1) | `REF-1` | On the stand behind the `+z` post; the platform (1.01 m, 1.20 m for men) puts the head 50 cm above the net | Authorises each serve; ball in, out and touched; ball-handling faults (double contact, catch); reaching beyond the net; the serving team's positional faults |
| Second referee (R2) | `REF-2` | On the floor behind the `-z` post; moves to the receiving team's side for the serve and to the blocking team's side during play | Net touches, centre-line faults, back-row attack faults, the receiving team's positional faults |
| Line judges | `LJ-1`, `LJ-2` | 1.5 m diagonally out from the corners nearest each referee's right hand, (+9, +4.5) and (−9, −4.5) | Each watches the end line and the sideline from their corner: in, out, touched; antenna and crossing-space faults on their side; foot faults on serve at their end |

Referees wear a dark polo with a white collar and dark trousers; line judges hold a red-and-yellow chequered flag in
the right hand. All of them turn to follow the ball.

**After each rally** the official who calls it whistles (R1 for the ball and its own faults, R2 first for its own).
A line judge near the line where the ball landed (within 1.5 m) flags it. Then R1 shows the team to serve (R2
mirrors it) and the nature of the fault; at the end of a set R1 crosses the forearms. Before each serve R1 whistles
and beckons toward the server. The officials' hands have no fingers, so signals that count fingers (double contact,
four hits) are shown as the arm raised.

| Signal | Who | Pose |
| --- | --- | --- |
| `authorize_serve` | R1 | Arm toward the serving team, beckoning |
| `team_to_serve` | R1, R2 | Arm extended to the side of the team to serve |
| `ball_in` | R1, R2 | Arm pointing to the floor on that side |
| `ball_out` | R1, R2 | Forearms vertical, palms in |
| `ball_touched` | R1, R2 | One forearm vertical, the other hand brushing its fingertips |
| `net_touch` | R1, R2 | Hand toward the side of the net at fault |
| `centre_line`, `foot_fault` | R1, R2 | Pointing to the line |
| `double_contact`, `catch` | R1 | Arm raised; forearm lifted slowly, palm up |
| `back_row_attack` | R1, R2 | Forearm making a downward motion |
| `reaching_beyond_net` | R1 | Hand held over the net, palm down |
| `positional_fault` | R1, R2 | Circular motion with the hand |
| `end_of_set` | R1 | Forearms crossed in front of the chest |
| `in`, `out`, `touched` | Line judge | Flag pointed down; flag straight up; flag up with the free hand on top |
| `antenna`, `foot_fault` | Line judge | Flag waved over the head, the other arm pointing to the antenna or the line |

## The game

**A rally.** At the whistle the server waits 1.2–3 s and tosses.

- **Serve:** a float serve is struck standing, a jump float after two steps and a small jump, and a jump serve after
  a three-step approach and a full jump, from just behind the end line. Women serve 4.5% into the net and 7% out, men 8% and 11%.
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

  A clean attack is dug if a defender can reach it (with a dive of up to 1.8 m for women, 1.4 m for men), and then
  70% of the time for women and 56% for men (85% and 80% for tips and roll shots).
- **Ball flight:** the ball follows an exact parabola between contacts. Jump serves and spikes dip faster, as
  topspin does, and floats and sets fall under plain gravity; there is no air drag. Every contact is planned when
  the previous one happens (who, where, when), and a player is only given a ball they can reach.
- **The net:** a ball into the net drops on the side it came from. A ball crossing outside an antenna is a fault.
  Walls and ceiling are out.
- **The point:** the rally ends when the ball lands or goes out, or when an official calls a fault. A ball landing
  in a team's court loses the point for that team; a ball landing out loses it for the team that touched it last.
  Touching a line is in. The reason is `ace`, `kill`, `block`, `free_ball`, `service_error`, `attack_error`,
  `block_error` or `free_ball_error`, from the last serve, attack, stuff block or free ball and who won the point,
  or the fault's name.

**Faults.** Rare, as in real play; the rally ends at the whistle, and the ball flies on until it dies. The FIVB
report gives only the total errors per set, so these chances are our estimates (together about 1.6 faults per team
per set, out of about 6 errors):

| Fault (`reason`) | Chance | Called by |
| --- | --- | --- |
| `foot_fault` | 0.3% of serves | Line judge at the server's end |
| `positional_fault` | 0.1% of serves (either team) | R1 (serving team) or R2 (receiving team) |
| `double_contact`, `catch` | 0.6% of sets (60 / 40) | R1 |
| `net_touch` | 0.6% of attacks, 1% of each blocker's jumps | R2 |
| `centre_line` | 0.2% of attacks and of each block, on landing | R2 |
| `back_row_attack` | 1% of back-row attacks | R2 |
| `reaching_beyond_net` | 0.2% of each block | R1 |
| `outside_antenna` | When the ball crosses outside an antenna | Line judge on that side |

Faults are labels and calls: the players' bodies don't actually touch the net or cross the line.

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

**Statistics.** The game's rates are tuned so that long runs match the averages of the 16 teams in the FIVB's
Volleyball Nations League 2024, women's and men's, from the per-team profiles in the
[FIVB Technical and Data Report VNL 2024](https://www.fivb.com/wp-content/uploads/2025/04/FIVB-Technical-and-Data-Report-07.05.2025.pdf)
(contacts per rally, rally duration and the share of rallies with more than one attack, or decided by the serve, are
from its overview). Measured over 16 seeds × 1 hour of game time each:

| Measure | Women | FIVB women | Men | FIVB men |
| --- | --- | --- | --- | --- |
| Aces, % of serves | 5.8 | 5.75 | 5.4 | 6.0 |
| Service errors, % of serves | 10.7 | 10.5 | 17.2 | 18.8 |
| Kill blocks per team per set | 2.38 | 2.27 | 2.19 | 2.06 |
| Block touches per team per set | 4.07 | 3.62 | 2.68 | 2.61 |
| Errors per team per set | 6.40 | 6.00 | 7.16 | 7.44 |
| Positive reception, % | 49.1 | 48.1 | 44.0 | 45.5 |
| Attack efficiency, % (kills − errors − blocked) / attempts | 24.0 | 26.4 | 33.5 | 34.3 |
| Contacts per rally | 5.84 | 6.4 | 4.65 | 5.2 |
| Rally duration, s (serve to the end) | 6.33 | 6.50 | 4.96 | 5.46 |
| Rallies with more than one attack, % | 36.0 | 35 | 23.2 | 25 |
| Rallies decided by the serve (ace or service error), % | 16.5 | 17 | 22.6 | 25 |

Every measure is within 15% of the report's. Rallies are a little short of real contacts (5.8 against 6.4 for
women). Points split evenly between the teams (50.3% / 49.7% for women, 49.5% / 50.5% for men, over 3,028 and 3,196
rallies), and a rally comes every 19 s (women) or 18 s (men), between-rally time included. The faults come to about
1.6 per team per set (0.9 of them blockers' net touches); the report doesn't break errors down, so that split is
unverified.

How they are counted: over completed sets only; serve receptions are the first `receive` after a `serve`; a
kill, error or block is the rally's `reason` after an attack.

## Contacts

At each contact the ball is where the rig's hands are. Median distance from the ball centre to the hitting wrist
(attack, serve) or between the wrists (the rest), over 300 s of seed 1 (women; the men's are within 0.02 m):

| Contact | Median distance | Contact | Median distance |
| --- | --- | --- | --- |
| Receive | 0.08 m | Attack | 0.11 m |
| Set | 0.12 m | Serve | 0.16 m |
| Dig | 0.18 m | Block | 0.16 m |

That is the hand or forearm plus the ball's radius. The contact offsets in `CONTACT` are calibrated to this.

## Cameras

| Camera | Default |
| --- | --- |
| CAM 1 End High | On the `-x` end wall, 7 m up, the whole court in view |
| CAM 2 Sideline | On the `-z` wall above the scorer's table, 6 m up, 3 m off centre so the post and second referee don't block the middle |
| CAM 3 Player Follow | Follows whoever has the ball or plays it next, or a chosen player |
| CAM 4 Top-Down | Under the ceiling, looking straight down, wide enough to include the server |

Every camera's position, look-at target, field of view, aspect ratio and output resolution can be changed in the
**Cameras** tab. **Follow a player** and **Track ball** work as in hoopframe. Keys 1–9 pick the program camera, and
space pauses.

### Camera hooks

For placing cameras from code (gym-mv3dt's layout studies), up to 16 of them. A camera definition is:

```jsonc
{ "name": "Corner ++",           // optional; default "CAM n"
  "pos": [15.0, 7.5, 9.0],       // metres, world coordinates (see Conventions)
  "target": [2, 0, 1],           // the point it looks at; the camera is never rolled
  "fov": 58.7,                   // vertical field of view in degrees (5-120), or instead:
  "fov_x": 90,                   //   horizontal field of view in degrees
  "res": [1920, 1080],           // pixels (even, 64-3840); default 1280 × 720
  "follow": null,                // optional: a player id or "ball_handler"; pos and target are then offsets from them
  "track_ball": false }          // optional: aim at the ball instead of target
```

- `volleyframe.setCameras([def, …])` replaces all the cameras. `volleyframe.setCamera(id, { …some fields })` changes
  one camera, by its id (1-based, as in the ground truth); the fields not given stay as they are. Both check the
  definitions and throw an error naming the camera and the field. Cameras can't change while recording, but a
  camera's position, aim and lens may change between frames of a recording through `setCamera`, as long as its
  size stays the same; the per-frame calibration records it.
- `volleyframe.cameras()` returns the current definitions with their `id` and `fov_x`.
- `volleyframe.camerasHash()` returns `#cameras=<…>`, the layout encoded in the URL (base64url of the JSON list).
  Opening the page with it, for example `index.html#seed-5&cameras=…`, starts with that layout.
- The camera buttons, return monitors and recorder checkboxes follow the list. The labels, calibration, MQTT
  `camera/<id>` topics and recordings cover every camera.
- Pinhole cameras with square pixels and the principal point at the image centre. Keep cameras inside the hall
  (|x| < 15.5, |z| < 9.5, y < 10); from outside, the walls hide part of the view.
- Cameras don't change the game: a seed gives the same events with any layout.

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
| `volleyframe/referees` | 0 | The four officials, with the signal each is showing |
| `volleyframe/camera/<id>` | 0 | Calibration `K`, `R`, `t` and, if enabled, 2D `annotations` |
| `volleyframe/events` | 1 | Game events (below), `recording_start`, `recording_stop` |
| `volleyframe/recorder` | 1 | Recording start/stop markers with `take` and frame counts |
| `volleyframe/status` | 1, retained | `online`, session, seed, roster, referees, spectators (id, track, seat, height). A last-will message flips it to `online: false` |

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
| `fault` | An official calls a fault | `rally`, `kind` (the fault's `reason`), `team`, `player`, `called_by` |
| `whistle` | An official whistles | `official`, `role`, `for` (`serve`, or the rally's `reason`) |
| `signal` | An official starts a signal | `official`, `role`, `signal` (see "Officials"), `side` (±1, the half it points to), `team` (for `team_to_serve`, `authorize_serve`) |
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
  "referees": [{ "id": "REF-1", "track": 14, "role": "first_referee", "height_m": 1.84, "pos": [0, 1.01, 6.05],
                 "vel": [0, 0, 0], "yaw": 3.14, "speed": 0, "signal": "team_to_serve", "keypoints": { /* same 18 joints */ } }],
  "cameras": [{ "id": 1, "name": "End High", "K": [[]], "R": [[]], "t": [], "annotations": {
    "players": [{ "id": "HAR-9", "track": 1, "in_frame": true, "bbox": [x, y, w, h], "occlusion": 0.0, "net_occlusion": 0.25,
                  "keypoints_2d": [[u, v, visibility]] /* … */ }],
    "referees": [],
    "spectators": [{ "id": "SPEC-1", "track": 18, "in_frame": true, "truncated": false, "bbox": [x, y, w, h],
                     "bbox_unclipped": [x, y, w, h], "depth_m": 17.2, "occlusion": 0.0, "net_occlusion": 0.0 }],
    "ball": { "in_frame": true, "center": [u, v], "radius_px": 3.1, "occluded": false, "behind_net": false /* … */ } } }]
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
- An official's `pos[1]` is the height they stand at: the platform height for the first referee, 0 for the others.
  `signal` is the signal they are showing, or null. `role` is `first_referee`, `second_referee` or `line_judge`.

**Conventions**

- **World:** metres, right-handed. The origin is the centre of the court, under the net, at floor level. The net is
  the plane `x = 0`. `+y` is up. The scorer's table and the second referee are on the `-z` side, and the first
  referee's stand is on `+z`. Player `yaw` is in radians, facing `(sin yaw, 0, cos yaw)`.
- **Cameras:** pinhole, no distortion, OpenCV convention: `[u v 1]ᵀ ~ K (R·X + t)`.
- **Keypoints:** `head_top, head, neck, shoulder_l/r, elbow_l/r, wrist_l/r, pelvis, hip_l/r, knee_l/r,
  ankle_l/r, toe_l/r`. 2D visibility: `0` behind the camera, `1` outside the image, `2` inside the image.
- **Occlusion:** each person has test points (players and officials: head, pelvis, both knees; spectators: head,
  chest, lap), and each is checked along the line of sight from the camera:
  - `occlusion` is the fraction hidden by something solid: another player or official, a spectator, a post or its
    padding, the referee stand, the scorer's table, chairs and benches, or the net's bands and antennas.
  - `net_occlusion` is the fraction seen only through the net's 10 cm mesh, so partly hidden.
  - For the ball, `occluded` and `behind_net` are the same tests on its centre.

  Self-occlusion is not tested, and the walls, the hall's floor and the ceiling are not occluders.
- **Spectators:** 42 seated figures on the `+z` benches, labelled in every camera like the players but without
  keypoints: `SPEC-1` … `SPEC-42` with `track` 18–59. A spectator partly behind the camera is not labelled
  (`in_frame: false`). They don't move, so their seats and heights are in `manifest.json`, the `status` message and
  `window.volleyframe.spectators()`, not in every line. Spectator labels add about 30 kB per ground-truth line with
  four cameras (about 80 kB in all).
- **IDs:** players are `<team>-<number>`. `track` is 0–6 for HAR and 7–13 for MSA, in rotation order (setter,
  outside, middle, opposite, outside, middle, libero). Officials are `REF-1` (first referee), `REF-2` (second),
  `LJ-1` and `LJ-2` (line judges at the `+x+z` and `-x-z` corners), with `track` 14–17; spectators follow at 18–59.
  Track numbers are stable for the whole session.

## Reproducibility

The game logic runs on a seeded generator (`#seed-123` in the URL, or **Data out → Reproducibility**). The same
seed gives the same game, event for event, independent of frame rate or recording. Advancing a seed frame by frame
and in 10 s jumps gives identical events. The seed decides the tosses, each player's height, looks and serve style,
and every outcome in the game. Cosmetic detail (floor texture, spectators, ball and jersey textures, the referees'
looks) uses its own fixed generator.

Spectator labels and the occlusion tests don't change the game: a seed gives the same events as before them.

Phase 3 changed the game for every seed compared with phase 2: the women's game is now the default (different net,
heights and speeds), the rates are retuned, and the faults draw on the seed. `#men` games also differ from phase 2's.
Phase 2 had already changed every seed compared with phase 1 (seven players per team, the whole game seeded).

## Test hooks

`window.volleyframe.advance(s)`, `advanceTo(t, withAnimation)`, `pose()`, `referees()`, `spectators()`, `cameras()`,
`setCameras()`, `setCamera()`, `camerasHash()` (see "Camera hooks"), `snapshot()`, `events()`
and `profile()` fast-forward, inspect and time the simulation, as hoopframe's do. `snapshot()` returns the current
ground-truth line. `events()` returns the events since its previous call, and the first call starts the log. They
do not render or record. To start a recording piece at time `t` with poses that match an unbroken run, call
`advanceTo(t - 0.5)` and then `advanceTo(t, true)`.

## Limitations

- No timeouts, substitutions (other than the libero), challenges or scoreboard. Faults are called and labelled but
  not acted out by the bodies (no hand in the net, no foot over the line).
- The rig's arms are shorter than real arms (from hoopframe's athlete model), so balls are met lower than in real
  play: a women's spike about 2.65 m up instead of nearer 3 m.
- Officials' hands have no fingers; signals that count fingers are shown as a raised arm.
- Spectators are simple seated figures (a body and a head, in shirt colours), labelled but not animated, and much
  plainer than the players. A detector trained here may not learn real spectators well.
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

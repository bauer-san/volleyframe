# Volleyframe

Synthetic 6-on-6 indoor volleyball with two referees and four configurable cameras, rendered in the browser. It
produces ground truth for multi-view player and referee tracking in two ways:

- **Live feed over MQTT**: ball, player, referee and camera state, plus game events, published every tick.
- **Synchronized recorder**: one MP4 per camera, frame-locked to per-frame ground truth, saved as a ZIP.

Volleyframe is built from [hoopframe](https://github.com/bauer-san/hoopframe) (its basketball counterpart, at commit
`751a676`). The cameras, rendering, recorder, MQTT feed, ground-truth format, athlete model and test hooks are
hoopframe's. The court, hall, net, ball, uniforms, formations and poses are volleyball's own.

**Status: phase 1 of 4.** The scene is complete, but there is no rally yet. Twelve players stand in rotation, with the
receiving team in serve-receive formation and the serving team at the net and in defence. The server holds the ball
behind the end line. Everything downstream already works on this scene: cameras, recording, MQTT and labels.
Next: the rally (serve, receive, set, attack, block, dig, scoring and rotation) with volleyball poses, then line
judges and a moving second referee.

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
- **Teams:** HARBOR (HAR) plays the `-x` half and MESA (MSA) the `+x` half. Each has six on court in a 5-1 system,
  in rotation 1 with the setter in position 1: setter, outside, middle, opposite, outside, and the libero in the
  back-row middle's place. The libero wears a jersey of a contrasting colour and is shorter (about 1.78–1.88 m against
  1.92–2.08 m). Players wear short-sleeved jerseys, short shorts and knee pads. The coin toss (the seeded RNG) picks
  the serving team.
- **Formations:** both obey the overlap rule at the serve. Each front-row player is nearer the net than the back-row
  player behind them, and left, middle and right keep their order in each row. The receiving team is in five-player
  serve receive, low with arms forward, watching the server. On the serving team, the server stands behind the end
  line on the right, the front row is at the net with hands up, and the back row is in defence.
- **Referees:** the first referee stands on a stand behind the `+z` post. The platform (1.20 m, or 1.01 m with the
  women's net) puts their head 50 cm above the top of the net. The second referee stands on the floor behind the
  `-z` post, in front of the scorer's table. Both wear a dark polo with a white collar and dark trousers.

## Cameras

| Camera | Default |
| --- | --- |
| CAM 1 End High | On the `-x` end wall, 7 m up, the whole court in view |
| CAM 2 Sideline | On the `-z` wall above the scorer's table, 6 m up, 3 m off centre so the post and second referee don't block the middle |
| CAM 3 Player Follow | Follows whoever has the ball (now the server), or a chosen player |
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
| `volleyframe/ball` | 0 | `pos`, `vel` (null while held), `state`, `holder` |
| `volleyframe/players` | 0 | All twelve players |
| `volleyframe/player/<id>` | 0 | One player, e.g. `volleyframe/player/HAR-9` |
| `volleyframe/referees` | 0 | Both referees |
| `volleyframe/camera/<1-4>` | 0 | Calibration `K`, `R`, `t` and, if enabled, 2D `annotations` |
| `volleyframe/events` | 1 | `serve_ready`, `recording_start`, `recording_stop` (rally events come with the rally) |
| `volleyframe/recorder` | 1 | Recording start/stop markers with `take` and frame counts |
| `volleyframe/status` | 1, retained | `online`, session, seed, roster, referees. A last-will message flips it to `online: false` |

Every message carries `session`, `frame`, `t` (simulation seconds) and `wall_ms`. The topic prefix can be changed.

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
  "session": "20261128T002041-b9c3", "seed": 7, "frame": 75, "t": 6.3958,
  "exposure": { /* while recording: shutter, sub-frame times, 3D ball path */ },
  "sport": "volleyball", "phase": "serve_ready", "serving": "MSA", "set": 1,
  "score": { "HAR": 0, "MSA": 0 }, "sets": { "HAR": 0, "MSA": 0 },
  "rotation": { "HAR": 1, "MSA": 1 }, "court_side": { "HAR": -1, "MSA": 1 },
  "ball": { "pos": [x, y, z], "vel": null, "state": "held", "holder": "MSA-7" },
  "players": [{
    "id": "HAR-9", "track": 1, "team": "HAR", "number": 9, "role": "outside", "libero": false, "rotation_position": 2,
    "height_m": 2.0, "pos": [x, jump_height, z], "vel": [vx, vy, vz], "yaw": 1.57, "speed": 0,
    "action": "ready", "airborne": false, "has_ball": false,
    "keypoints": { "head_top": [x, y, z] /* … 18 joints */ }
  }],
  "referees": [{ "id": "REF-1", "track": 12, "role": "first_referee", "height_m": 1.84, "pos": [0, 1.2, 6.05],
                 "vel": [0, 0, 0], "yaw": 3.14, "speed": 0, "keypoints": { /* same 18 joints */ } }],
  "cameras": [{ "id": 1, "name": "End High", "K": [[]], "R": [[]], "t": [], "annotations": {
    "players": [{ "id": "HAR-9", "track": 1, "in_frame": true, "bbox": [x, y, w, h], "occlusion": 0.0,
                  "keypoints_2d": [[u, v, visibility]] /* … */ }],
    "referees": [], "ball": { "in_frame": true, "center": [u, v], "radius_px": 3.1 /* … */ } } }]
}
```

- `action` is `ready` (serve receive or defence), `block_ready` (at the net, hands up) or `serve_ready` (the server).
- A referee's `pos[1]` is the height they stand at: the platform height for the first referee, 0 for the second.

**Conventions**

- **World:** metres, right-handed. The origin is the centre of the court, under the net, at floor level. The net is
  the plane `x = 0`, and HAR plays the `-x` half. `+y` is up. The scorer's table and the second referee are on the
  `-z` side, and the first referee's stand is on `+z`. Player `yaw` is in radians, facing `(sin yaw, 0, cos yaw)`.
- **Cameras:** pinhole, no distortion, OpenCV convention: `[u v 1]ᵀ ~ K (R·X + t)`.
- **Keypoints:** `head_top, head, neck, shoulder_l/r, elbow_l/r, wrist_l/r, pelvis, hip_l/r, knee_l/r,
  ankle_l/r, toe_l/r`. 2D visibility: `0` behind the camera, `1` outside the image, `2` inside the image.
- **Occlusion:** the fraction of head, pelvis and both knees hidden by other players' and referees' bodies. The net,
  posts, referee stand, furniture and spectators are not tested.
- **IDs:** players are `<team>-<number>` with `track` 0–11 (HAR 0–5, MSA 6–11, in rotation-position order).
  Referees are `REF-1` (first) and `REF-2` (second), with `track` 12 and 13. Track numbers are stable for the
  whole session.

## Reproducibility

The game logic runs on a seeded generator (`#seed-123` in the URL, or **Data out → Reproducibility**). The same
seed gives the same game, event for event, independent of frame rate or recording. The seed decides the toss and
each player's height and looks. Cosmetic detail (floor texture, spectators, ball and jersey textures, the referees'
looks) uses its own fixed generator, so every page load looks the same.

## Test hooks

`window.volleyframe.advance(s)`, `advanceTo(t, withAnimation)`, `pose()`, `referees()`, `snapshot()`, `events()`
and `profile()` fast-forward, inspect and time the simulation, as hoopframe's do. `snapshot()` returns the current
ground-truth line. `events()` returns the events since its previous call, and the first call starts the log. They
do not render or record.

## Limitations

- **No rally yet** (see the status above). Players hold their spots, there is no scoring, and the ball stays in the
  server's hand.
- No line judges, substitutes on the benches, or scoreboard.
- Hoopframe's play-by-play commentary is not carried over; it is basketball-specific.
- WebCodecs and the MP4 muxer need a current Chromium-based browser. The images are synthetic: procedurally animated
  players, no lens distortion, rolling shutter or sensor noise.

## Licence

Copyright 2026 Ethos Engineering LLC. The code is licensed under the Apache License 2.0 ([LICENSE](LICENSE)); each code
file carries SPDX tags. Third-party components keep their own licences: Three.js, mqtt.js and mp4-muxer load from
jsDelivr at runtime and are MIT licensed by their authors.

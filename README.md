# Afterimage

A multiplayer pixel canvas built with [Blood](https://github.com/anomalyco/blood) and [S2](https://s2.dev) using the [S2 Blood SDK](https://github.com/s2-streamstore/s2-sdk-blood). Draw across windows, scrub or replay history up to 100×, and branch from any point into a new stream.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/afterimage.png">
  <img src="docs/preview.png" alt="Two Afterimage windows drawing together, replaying history, and branching into a new stream" width="960">
</picture>

[Watch the 30s demo video (MP4)](https://raw.githubusercontent.com/s2-streamstore/afterimage/main/docs/afterimage.mp4)

## Quick start

Requires macOS, [Blood 0.0.19](https://github.com/anomalyco/blood/releases/tag/v0.0.19), and the [S2 CLI](https://github.com/s2-streamstore/s2#installation) (`brew install s2-streamstore/s2/s2`, tested with 0.60.0).

```sh
git clone https://github.com/s2-streamstore/afterimage.git
cd afterimage
./demo
```

`./demo` builds the app, starts a local S2 Lite server on `127.0.0.1:8707`, and opens two windows (**Luma** and **Nova**) connected to the same stream. No account or token is needed. Closing both windows stops the server; running `./demo` again restores the canvas from disk.

Things to try:

1. Draw in **Luma** and watch strokes appear in **Nova** alongside your cursor.
2. Drag the timeline back in **Nova** while drawing in **Luma**. Nova stays at the point you picked.
3. Click **Play** (or press `Space`) and cycle speed up to **100×** to replay history back to live.
4. Scrub to an earlier point and click **Branch** to copy that canvas into a new room. Open the room menu in the other window to switch between rooms.

![Nova paused mid-history on the timeline](docs/rewind.png)

## Controls

| Action | Control |
| --- | --- |
| Draw | Left-drag; pick a color with the swatches or keys `1`–`8` |
| Brush size | Pick a 1, 3, or 5 px square |
| Erase | Right-drag, or toggle **Eraser** (`E`) |
| Clear | Click **Clear** twice (recorded in history, so you can rewind past it) |
| Rewind / step | Drag the timeline; `Left` / `Right` steps one stroke; `Home` jumps to the start |
| Play / pause | `Space`; `S` cycles `1×`, `4×`, `16×`, `100×` |
| Go live | Click **Go live**, or press `L`, `End`, or `Esc` |
| Branch | Click **Branch** or press `F` |
| Rooms | Click the room button or press `R` |

The timeline graphs drawing activity over time, shortening long idle gaps during replay. The footer shows the stream sequence number (`#`), write latency (`ACK`), incoming record rate (`IN`), and how many records behind live you are (`LAG`).

## Options

```sh
./demo --room sketch --blank       # start a new empty room
./demo --join --seat 2             # open another window on the running server
./demo --single --port 8800 --root "$HOME/afterimage-data"
./demo --snapshot frame.png        # save the current canvas to PNG and exit
./demo --help
```

Local S2 Lite data is stored in `~/Library/Application Support/Afterimage/lite` by default. Empty local rooms start with the starter drawing unless you pass `--blank` (existing history is never overwritten).

A lock directory (`.afterimage-lock`) prevents two `./demo` runs from using the same data directory at once. Use `--join` to open extra windows against a running server. If a previous run crashed, check that the PID in `.afterimage-lock/owner` is no longer running before removing `.afterimage-lock`.

## S2 Cloud

To draw across machines using an existing basin on [s2.dev](https://s2.dev), export `S2_ACCESS_TOKEN` in your environment and have each person join the same basin and room:

```sh
./demo --cloud my-test-basin --room mural --seat 1
./demo --cloud my-test-basin --room mural --seat 2
```

Cloud mode opens one window per command (pass `--two` for two local windows) and starts empty rooms blank unless you pass `--seed`. The token needs stream read, append, and tail permissions on `afterimage/*`, plus stream creation (for new rooms and branches) and stream listing (for the room picker). The app never creates basins or deletes streams, and new streams use infinite retention.

Blood 0.0.19 is pre-alpha with an unaudited TLS stack, so use a test basin and a short-lived, scoped token.

## How it works

- Each room is an S2 stream named `afterimage/<room>`. Each window runs its own producer and live read session, showing local strokes immediately and reconciling them in S2 sequence order.
- Records hold a brush stroke, clear, cursor position, or branch snapshot ([wire.blood](wire.blood)). Cursor updates are stored in the stream, only render when live, and do not add rewind steps.
- The canvas is a 112 × 64 grid of palette indices ([canvas.blood](canvas.blood)). In-memory checkpoints every 128 strokes keep scrubbing fast and deterministic; reopening a room replays the stream from sequence 0.
- Branching creates a new stream with a full snapshot at sequence 0 (including the parent room and position), so the branch can be reopened and edited independently.
- Closing a window waits for queued strokes to be acknowledged by S2 before exiting. If a connection drops mid-write, reconnecting rebuilds state from S2 rather than resubmitting blindly.

## Tests

```sh
blood check
blood lint
./demo --test
```

`./demo --test` runs unit tests and end-to-end tests against a temporary S2 Lite server. It checks two-client sync, replay, branching, and draining queued strokes on close. After a server restart, it reconnects an open window and reloads both rooms from disk.

- `blood test` runs offline unit tests only.
- `./demo --join --test` tests against an already-running S2 Lite server (skipping the restart test).
- `AFTERIMAGE_CAPTURE_DIR="$PWD/docs" ./demo --test` regenerates the screenshots.

[MIT](LICENSE)

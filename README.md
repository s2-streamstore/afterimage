# Afterimage

**Every stroke is a record. Every moment is recoverable.**

A multiplayer pixel canvas written in [Blood](https://github.com/anomalyco/blood). Two native windows draw into one [S2](https://s2.dev) stream. Scrub through the drawing, replay it at up to 100×, or branch from any point into a new stream. Each window talks directly to S2 using the [Blood SDK](https://github.com/s2-streamstore/s2-sdk-blood).

[**Watch the 30-second demo**](https://raw.githubusercontent.com/s2-streamstore/afterimage/main/docs/afterimage.mp4) · 1080p MP4 · 7.7 MB · silent with captions

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/afterimage.png">
  <img src="docs/preview.png" alt="Luma and Nova draw a star and a heart in two windows. Nova rewinds and replays the strokes. Luma branches and paints a crescent moon while Nova keeps the original." width="960">
</picture>

The video uses scripted pointer and keyboard input in two native windows connected to S2 Lite. Luma branches at stroke 824. The final scene comes from fresh reads of both streams after restarting Lite.

## Draw together

Tested on macOS with Blood 0.0.19 and S2 CLI 0.60.0. Install [Blood](https://github.com/anomalyco/blood/releases/tag/v0.0.19) and the [S2 CLI](https://github.com/s2-streamstore/s2#installation) first. On macOS the CLI is available through `brew install s2-streamstore/s2/s2`.

```sh
git clone https://github.com/s2-streamstore/afterimage.git
cd afterimage
./demo
```

The launcher fetches pinned packages, builds the native app, starts disk-backed S2 Lite on `127.0.0.1:8707`, and opens two windows. No account or access token is needed. Close both windows to stop Lite. Run the same command again to reopen the drawing.

1. Draw a few pixels in **Luma**. Watch them appear beside the ghost cursor in **Nova**.
2. Drag the waveform in Nova to a point before your edit. Keep drawing in Luma. Nova stays at the selected moment.
3. Press **Play** and cycle the speed to **100×**. Replay follows the recorded order and rejoins live at the end.
4. Scrub back and click **Branch**. Edit the new canvas. Open the room menu in Luma to join that branch or stay with the original.

![The second window paused in the middle of the original drawing, with the remaining activity dimmed](docs/rewind.png)

## Controls

| Action | Control |
| --- | --- |
| Paint | Left-drag. Select ink with the swatches or keys 1–8. |
| Brush | Pick a 1, 3, or 5 pixel square. Right-drag to erase, or toggle Eraser with E. |
| Clear | Click Clear twice. This appends a recoverable mark. |
| Rewind | Drag the waveform. Left and Right move one mark at a time. Home rewinds to the start. |
| Play or pause | Space. S cycles 1×, 4×, 16×, and 100×. |
| Live | Click Go live, press L or End, or dismiss with Escape. |
| Fork | Click Branch or press F. Wait for pending strokes to reach S2 first. |
| Rooms | Click the room name or press R. Choose a room to reconstruct it from its stream. |

The waveform shows brush travel per slice of replay time. Marks in a single batch get at least 28 ms each, and pauses longer than 900 ms are compressed. The footer shows the exclusive S2 position, the last observed append acknowledgment latency, incoming records per second, and lag in records from the displayed position to the last known tail. Cursor updates count as records and never become rewind steps.

## Other ways to run

```sh
./demo --room sketch --blank       # Start a new, empty room
./demo --join --seat 2             # Open another client on the running Lite
./demo --single --port 8800 --root "$HOME/afterimage-studio"
./demo --snapshot frame.png        # Render the recovered canvas and exit
./demo --help
```

The default Lite data directory is `~/Library/Application Support/Afterimage/lite`. A lock prevents two launchers from opening the same store. After a crash, check the PID in `.afterimage-lock/owner` and confirm that the prior launcher and its Lite process have stopped before removing that lock directory. Use `--join` to attach to a running server.

On an empty local room, the app appends *First light* as a single conditional batch of ordinary editable strokes. This keeps concurrent openers from duplicating the drawing. `--blank` skips seeding and always preserves existing history.

## Cloud multiplayer

Blood 0.0.19 is pre-alpha and its TLS implementation is unaudited. Use disposable demo data and a short-lived, narrowly scoped S2 token. Cloud operations can incur storage and request charges. New rooms and branches request infinite retention.

Use an existing test basin. Supply `S2_ACCESS_TOKEN` through your environment or a secret manager, never as an argument. Each person runs the following with their own token and the same basin and room.

```sh
./demo --cloud my-test-basin --room mural --seat 1
./demo --cloud my-test-basin --room mural --seat 2
```

Each command opens one window. Use `--two` on a single machine. Cloud rooms start blank unless you pass `--seed`. A client needs permission to check the tail, read, and append on the selected stream. Grant stream creation for new rooms and branches, and stream listing for the room picker. Restrict access to the `afterimage/` prefix where possible. A room name is not an access control.

The launcher strips credentials from the build and Lite environment. In cloud mode the app uses the SDK's default S2 endpoints. It never creates a cloud basin or deletes streams. Remove your disposable rooms and retire test tokens when finished.

## How it works

- Each room is an S2 stream named `afterimage/<room>`. One producer and one independent read session run behind each window. Local ink appears immediately and reconciles in S2 sequence order. Acknowledgments are inspected with `try_wait` and released with `forget`.
- Closing a window hands off queued strokes and waits for S2 to acknowledge the writes. If sync cannot be confirmed, the launcher exits with an error. Reopen the room to check which strokes reached S2. Force-quitting can lose pending edits.
- A record holds a brush segment, clear, cursor position, or branch snapshot. The [wire codec](wire.blood) checks sizes, versions, palette indices, and coordinates. Cursor records are durable like all other records. Only fresh arrivals appear as ghosts.
- The canvas is 112 × 64 palette indices. [Integer line drawing](canvas.blood) and in-memory checkpoints every 128 marks make scrubbing deterministic. On restart the client reads the stream from zero. Memory use grows with history.
- A branch starts with a complete snapshot at sequence zero, plus the parent room and exclusive source sequence number. Reopening it needs only the branch stream. A branch can be edited independently of its source.
- If a write has an uncertain outcome, reconnect to rebuild from S2. The client does not resubmit it blindly. Keep demo data in dedicated rooms and use one version of the app across participants.

## Verify

```sh
blood check
blood lint
./demo --test
```

The suite opens two independent clients, races initial seeding, writes from both sides, forks a historical checkpoint, and rejoins both streams. It drives the native keyboard controls through a 100× replay, steps back one mark, and clicks Branch. It also draws in two native offscreen windows and compares their reconstructed pixels. A separate test closes with both queues full and checks all 384 marks against a fresh read.

By default the test starts Lite in a temporary subdirectory of the data directory. It stops both clients and Lite, starts Lite again, and opens both streams with a fresh read-only test client. It checks the original strokes, the complete fork checkpoint, its parent position, and an independent edit. The launcher removes the temporary directory on exit.

`./demo --join --test` leaves an existing Lite process running and skips the restart. `AFTERIMAGE_CAPTURE_DIR="$PWD/docs" ./demo --test` regenerates the screenshots above. Run `blood test` for the offline tests alone.

[MIT license](LICENSE)

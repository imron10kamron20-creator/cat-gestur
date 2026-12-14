# cat-gestur 🐱

Real-time webcam gesture → cat meme detector. Make a face or hand gesture in front of your webcam and the matching cat meme pops up instantly.

Runs two ways:
- **Desktop** — Python + OpenCV windows (MediaPipe Tasks API)
- **Browser** — fully client-side with MediaPipe WASM, no install

Two panes side by side:
- **Camera** — your webcam feed with hand landmarks drawn on top, plus a live debug readout in the corner
- **Meme** — the cat meme matching whatever gesture you're currently making

## Gestures

Checked in this order — when a pose could match more than one, the earlier one wins.

| # | Gesture | How to trigger |
|---|---|---|
| 1 | Muehehe | Both hands up, index fingers only, tips touching |
| 2 | Devo cat | Both hands up, above the top of your head |
| 3 | Crash out cord chewing kitty | Both hands up beside your face to hold yummy electrical cable |
| 4 | I will punch you | One hand, all four fingers curled (fist) |
| 5 | EHHEHEEEHEEEE | Thumb + pinky out, rockstar cat |
| 6 | Shhh silenced cat | Index finger only, tip resting on your mouth |
| 7 | Erm ackshuALLY! cat | Index finger only, held away from your face |
| 8 | Shocked/kidnapped cat | Hand covering your mouth |
| 9 | GIMME MONIE!! | One open palm, all fingers extended, away from your face |
| 10 | Side eye cat | Turn your head 15°+ either way (real head-pose yaw) |
| 11 | Pokercat | Default (no gesture) |
| 12 | Spinny OIIAI cat | You spin!!!! *(desktop only, needs `memes/spin cat.mov` — see below)* |

Meme images live in `memes/`. A couple of gestures pick randomly between multiple images.

> **Note:** the spin gesture plays `memes/spin cat.mov`, which is not included in this repo. Drop your own video with that exact name into `memes/` to enable it.

## Running it — browser (easiest)

The webcam API requires serving over HTTP (opening `index.html` directly as a `file://` URL will not get camera permission). From this folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` and allow camera access. Models load from Google's hosted MediaPipe CDN at runtime, so nothing else is needed.

## Running it — desktop (Python)

Requires Python 3.9–3.12 and a webcam.

**Windows**

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python gesture_meme.py
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 gesture_meme.py
```

On macOS you can also just double-click **`Launch Gesture Meme.command`** — the first run sets everything up automatically. If macOS says it "cannot be opened because it is from an unidentified developer", right-click the file → **Open** → **Open** (only needed once).

Press `q` or `Esc` in the Camera window to quit.

## Live debug HUD

The Camera window always shows a small readout in the top-left corner:

```
gesture: sideEyeCat
yaw: +18.4 deg  (side-eye thr +/-15.0)
```

Useful for tuning the detection thresholds at the top of `gesture_meme.py` / `app.js` if a gesture is triggering too easily or not easily enough for your setup/lighting.

## Project layout

```
gesture_meme.py              desktop version (OpenCV + MediaPipe Python tasks API)
app.js                       browser version (MediaPipe tasks-vision WASM)
index.html                   browser UI shell
memes/                       meme images
models/                      MediaPipe .task model files used by the desktop version
requirements.txt             Python dependencies
Launch Gesture Meme.command  one-click macOS launcher
```

## Tech

[MediaPipe](https://ai.google.dev/edge/mediapipe) Hand Landmarker + Face Landmarker, OpenCV (optical flow for spin detection), vanilla JS.

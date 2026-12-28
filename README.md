# Air Puzzle

**Solve a puzzle of your own face using only your hands in the air.** Pinch to take a photo, and the game breaks it into 9 shuffled tiles. Pinch, drag and drop to put yourself back together.

**[Play it live](https://bhavishyasingla1.github.io/Air-Puzzle/)** (needs a webcam)

![Air Puzzle showing a photo split into nine shuffled tiles](docs/screenshots/shuffled.jpg)

## How to play

1. Open the live link and allow the camera.
2. Raise one hand. A green skeleton appears on it.
3. Line up your face in the dashed box and pinch your thumb and index finger. A 3-second countdown starts.
4. Your photo turns into a shuffled 3x3 puzzle.
5. Pinch a tile to pick it up, move your hand, then open your fingers to drop it. The two tiles swap.
6. Put all 9 tiles in the right place to win.

| Shuffled | Solved |
|---|---|
| ![Shuffled puzzle](docs/screenshots/shuffled.jpg) | ![Solved puzzle](docs/screenshots/solved.jpg) |

## Where will a tile land?

The **centre of the tile** selects the destination. Pinch near its centre, move until the tile covers the target square, then open your fingers. Any two tiles can swap, so you can place a corner directly without sliding the other pieces around.

If a tile lands on the edge, bring the tile fully back onto the board before releasing. [The drop logic](index.html) limits off-board coordinates to the nearest row or column. After solving, use **Play Again** for another round.

## Run it on your computer

Browsers only allow the camera on `https` or `localhost`, so start a small local server instead of double-clicking the file:

```bash
git clone https://github.com/bhavishyasingla1/Air-Puzzle.git
cd Air-Puzzle
python3 -m http.server 8000
```

Open `http://localhost:8000` and allow the camera.

## How it works

- **[MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker)** finds 21 points on your hand in every camera frame.
- The distance between your thumb tip and index finger tip decides if you are pinching.
- The hand position is smoothed, so the cursor does not shake.
- Everything is drawn on one HTML canvas. The whole game is a single file: [`index.html`](index.html).

## Tips

- Use Chrome or Edge on a laptop.
- Sit in good light and keep your full hand inside the frame.

## Privacy

The camera is only used inside your browser. No video is uploaded or saved.

---

Made by [Bhavishya Singla](https://bhavishyasingla.com). I build things with AI and show you how. [GitHub](https://github.com/bhavishyasingla1) · [LinkedIn](https://www.linkedin.com/in/bhavishyasingla1/)

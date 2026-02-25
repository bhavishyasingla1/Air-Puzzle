# LIVE PUZZLE

**LIVE PUZZLE** is a self-contained Augmented Reality (AR) sliding tile puzzle game that runs entirely in your web browser. 

Using the power of your webcam and Google's MediaPipe Hand Tracking, the game detects your physical hands, allowing you to "pinch" the air to capture an image of your face. That image is instantly shattered into a randomly shuffled 3x3 grid. Using your hands in 3D space, you must pinch, drag, and drop the glowing tiles to reassemble your image and restore system access.

## Features
* **Zero Build Steps:** Everything is contained within a single `index.html` file. No bundlers or package managers required.
* **Computer Vision / AR:** Real-time skeletal hand tracking using MediaPipe (`@mediapipe/tasks-vision`) over CDN.
* **Cyberpunk Aesthetic:** Deep void blacks, matrix greens, subtle CRT scanlines, and terminal UI elements.
* **Spatial Interactions:** Your hand acts as a virtual cursor. Distance between your thumb tip and index finger tip triggers the "pinch" interactions to grab and drop tiles or press virtual AR buttons.

## How to Play
1. **Host or Open the File:** Simply open the `index.html` file in any modern web browser (Google Chrome or Microsoft Edge recommended).
2. **Grant Permissions:** Allow the browser to access your webcam.
3. **Calibrate:** Raise your hand so the system detects it. A green skeleton will map to your joints.
4. **Capture:** Bring your hand into view, align your face within the dashed box, and pinch your thumb and index finger together to start the 3-second countdown.
5. **Solve:** Hover your hand over a tile, pinch to pick it up, drag it to the correct spot, and release your pinch to drop/swap it.
6. **Victory:** Arrange all 9 tiles correctly to beat the game! Pinch the AR buttons on the victory screen to replay or close the terminal.

## Requirements
* A webcam.
* A modern web browser with decent WebGL support.
* A well-lit environment for optimal neural net hand tracking.

## Technical Details
This application uses a decoupled Finite State Machine (FSM) architecture within the `requestAnimationFrame` loop to ensure UI interactions remain snappy. An Exponential Moving Average (EMA) smoothing algorithm stabilizes the raw neural net tracking coordinates, preventing cursor jitter and improving the physical "feel" of dragging the tiles. Image manipulation is offloaded using `OffscreenCanvas` contexts for optimal performance.

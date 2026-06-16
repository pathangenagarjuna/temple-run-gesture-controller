# Temple Run Gesture Controller

## Overview

A Computer Vision project that enables players to control Temple Run using body gestures. The system tracks body movements through a webcam and converts them into game commands such as jump, slide, move left, and move right.

This project demonstrates real-time pose estimation and gesture-based gaming interaction.

## Features

* Real-time pose detection
* Hands-free gameplay
* Jump gesture detection
* Slide gesture detection
* Left and right movement control
* Live visual feedback

## Technologies Used

* Python
* OpenCV
* MediaPipe
* PyDirectInput

## Game Controls

| Gesture        | Action     |
| -------------- | ---------- |
| Raise hand     | Start Game |
| Move Left      | Turn Left  |
| Move Right     | Turn Right |
| Raise Position | Jump       |
| Lower Position | Slide      |

## How It Works

1. Webcam captures body movements.
2. MediaPipe detects body landmarks.
3. Gesture positions are analyzed.
4. Corresponding keyboard commands are triggered.
5. Temple Run responds in real time.

## Installation

```bash
pip install -r requirements.txt
```

## Run

```bash
python main.py
```

## Project Structure

```text
temple-run-gesture-controller/
│
├── main.py
├── requirements.txt
├── README.md
└── screenshots/
```

## Future Improvements

* Dynamic gesture recognition
* Multiplayer support
* Gesture calibration
* Custom gaming controls

## Author

Pathange Nagarjuna

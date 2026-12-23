English | [日本語](README.ja.md)

# Marker-Following Drone (Tello)

A small Tello drone finds an AR marker (ArUco) with its own camera and flies by itself to stay in front of the marker at a set distance. The distance, sideways offset, and angle to the marker are all computed from the video of a single camera.

<p align="center">
  <a href="https://youtu.be/qgd4qfcZtIM">
    <img width="896" alt="Video of the drone following a marker (YouTube)" src="https://github.com/user-attachments/assets/a1daf832-844a-4f0f-aa39-fb02886891d7" />
  </a>
</p>
<p align="center">Click the image to play the video</p>

## How it works
1. **Camera calibration**: the camera's focal length and lens distortion are found beforehand from chessboard images
2. **Marker pose estimation**: the four corners of the marker are detected in the video. With the calibration and the marker size, they give the distance, sideways offset, and angle
3. **Movement**: when a value is out of range, a move command is sent to the Tello

```mermaid
flowchart TD
    A["Tello camera video"] --> B["Detect ArUco marker"]
    B --> C{"Marker found?"}
    C -- "No" --> A
    C -- "Yes" --> D["Estimate pose<br/>distance / offset / angle"]
    D --> E{"Distance<br/>60 to 110 cm?"}
    E -- "too close" --> E1["back"]
    E -- "too far" --> E2["forward"]
    E -- "OK" --> F{"Angle<br/>−20 to 20°?"}
    E1 & E2 --> F
    F -- "below −20°" --> F1["rotate left"]
    F -- "above 20°" --> F2["rotate right"]
    F -- "OK" --> G{"Offset<br/>−25 to 15 cm?"}
    F1 & F2 --> G
    G -- "marker on the left" --> G1["left"]
    G -- "marker on the right" --> G2["right"]
    G -- "OK" --> H["check again after 0.1 s"]
    G1 & G2 --> H
    H --> A
```

The sideways range is not symmetric because it was tuned for the offset of the camera center.

Video processing, movement decisions, and receiving replies from the Tello run in separate threads.

## Usage
Connect the PC to the Tello's Wi-Fi, then run from the repository root.

```bash
pip install "opencv-contrib-python==4.12.0.88" numpy
python move/move.py
```

It does not run on OpenCV 5, which removed the ArUco functions used here.

| Key | Action |
|---|---|
| `j` / `k` | take off / land |
| **`b`** | **turn marker following on / off** |
| `w` / `s` | forward / back |
| `h` / `l` | up / down |
| `q` | land and quit |

The marker is from `DICT_5X5_250`. Set `MARKER_SIZE` (cm) in `move/move.py` to the printed size. To use another camera, calibrate it with the scripts in `camera_calibration/`.

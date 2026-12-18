# LASU, your Whiteboard Robot buddie

### Have you struggled to draw diagrams on the whiteboard? 

As mechatronics engineering students, we have heard numerous times of our profs and TAs excusing of bad drawings, whether it is math diagrams or mechanical drawings. 

#### Well, that’s why we’ve designed **LASU**, a lightweight autonomous sketching unit that supports two modes: autonomous and remote control. 


## What it does

- **Autonomous plotting:** Select and draw a square, star, or triangle from the VEX Brain menu. You can also upload your own diagram!
- **Remote control:** Use the VEX Controller joysticks to move the robot across the board.
- **Pen actuation:** Raise and lower the marker using the controller's F-Up and F-Down buttons.
- **Emergency stop:** E-Up stops remote movement immediately; in autonomous mode, the current short movement segment is allowed to finish before stopping.
- **Segmented paths:** Long drawing paths are divided into approximately 5 cm segments to reduce visible jitter.

## How it works

The robot hangs from two ropes attached near the upper corners of the whiteboard. Each rope is wound onto a spool driven by a motor mounted on the robot. Differential changes in rope length move the robot horizontally and vertically. A third motor rotates the marker holder to engage or disengage the marker.

The software represents board locations as `(x, y)` points and converts them into left and right rope lengths. For a point `(x, y)`, the implementation uses:

## Hardware
| Component | Role |
|---|---|
| VEX IQ Brain | Runs the control program and provides the shape-selection interface |
| Two VEX IQ drive motors | Wind and unwind the left and right spools |
| One VEX IQ motor | Raises and lowers the marker |
| Two spools and ropes | Suspend and position the robot |
| Two board anchors | Support the rope system at the upper corners |
| Touch LED | Confirms shape selection and indicates the selected mode |
| VEX Controller | Supplies joystick and button input |
| Marker holder | Retains and actuates the whiteboard marker |

## Repository layout
```text
whiteboard-plotter/
├── README.md
├── laptop_app/
│   └── main.cpp
├── vex_robot/src/
│   └── main.cpp
└── docs/
    └── design-and-limitations.md
```
The `laptop_app` folder contains the program that converts the image into a list of coordinates for the robot to follow.

The `vex_robot` folder contains VEX C++ code to upload to the robot.
### Software Requirements
OpenCV version is 5.0.0 (for windows)

To run programs (VEX IQ code and Image Processing code),
open each program's folder as its own folder (not contained within root folder WhiteboardRobot)
and run from there.
Do not try running from root folder WhiteboardRobot (it won't work)

## Contributors
Shiza Khan, Annie Liang, Luna Jin, Urvi Yadav

Thanks for checking it out! 
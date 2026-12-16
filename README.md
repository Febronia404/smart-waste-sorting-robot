# Smart Waste Sorting Robot

<img src="docs/project-banner.svg" alt="Smart Waste Sorting Robot: an illustrated camera watches over a two-way sorting bin" width="880">

![ESP32-CAM](https://img.shields.io/badge/Hardware-ESP32--CAM-195D50) ![Arduino](https://img.shields.io/badge/Firmware-Arduino-195D50) ![Edge Impulse](https://img.shields.io/badge/Model-Edge%20Impulse-195D50) ![C++](https://img.shields.io/badge/Language-C%2B%2B-A56A24)

An ESP32-CAM classifies what it sees and moves a servo to sort **cans to the left** and **plastic to the right**. When neither class is confirmed, the servo stays at its saved centre.

[How it works](#how-it-works) · [Hardware & wiring](#hardware-and-wiring) · [Firmware & setup](#firmware-and-setup) · [Cost sheet](#components-and-cost)

## How it works

<img src="docs/sort-flow.svg" alt="Capture a frame, classify can, plastic or none, confirm the same valid class in three frames, turn 45 degrees, then return to the saved centre" width="880">

1. The camera captures a frame and resizes it for the **96 × 96 RGB** Edge Impulse int8 classifier.
2. The firmware confirms a result only when `can` or `plastic` is the top label at **0.65 confidence or higher** in three consecutive frames. `none` never triggers a sort.
3. The servo aims **45° left for a can** or **45° right for plastic**, then returns to the centre saved in flash. The firmware waits for two frames with no detection, or a 10-second timeout, before accepting another item.

<details>
<summary>See the servo calibration sweep</summary>

<img src="docs/servo-sweep.svg" alt="Illustration of the serial sweep command: left 45 degrees, back to centre, right 45 degrees, back to centre" width="500">

This illustrates the `s` calibration command. A normal sort moves in only the direction selected for that item.

</details>

## Hardware and wiring

| Part | Role |
| --- | --- |
| AI Thinker ESP32-CAM | Captures frames and runs the classifier |
| SG-90 servo | Moves the sorting mechanism |
| FTDI USB-to-serial adapter | Uploads the Arduino sketch and provides serial access |
| Three-cell pack, switch and buck converter | Intended supply path; cell type not confirmed |
| Breadboard, jumper wires and 470 µF capacitor | Distribute power and help smooth the 5 V rail |

| Servo lead | Connection |
| --- | --- |
| Signal | ESP32-CAM `GPIO 13` |
| Power | Buck converter's regulated `5 V` output, not the ESP32-CAM `3.3 V` pin |
| Ground | Common `GND` shared by the servo, ESP32-CAM and buck converter |

[Top-down PDF](docs/wiring-top-down.pdf) · [3D PDF](docs/wiring-3d.pdf) · [3D preview](docs/wiring-3d.png)

> Reference drawings only: verify the actual cells and buck converter before powering the circuit, and never connect the FTDI and buck 5 V outputs to the rail at the same time.

<a href="docs/wiring-top-down.pdf"><img src="docs/wiring-top-down.png" alt="Top-down wiring reference with Arabic labels for the power supply, ESP32-CAM, servo and FTDI adapter" width="530"></a>

<img src="docs/servo-signal.svg" alt="Signal path illustration: the orange lead runs from ESP32-CAM GPIO 13 to the SG-90 signal input" width="690">

## Firmware and setup

1. Open [`waste_detection_sorter.ino`](firmware/waste_detection_sorter/waste_detection_sorter.ino) in Arduino IDE. Install the Espressif ESP32 board package and the Edge Impulse Arduino export `waste_detection_inferencing` **v1.0.5**; the sketch includes `waste_detection_inferencing.h`.
2. Select the board settings below and compile. Use the FTDI adapter to upload in the ESP32-CAM's serial bootloader mode, then restart the board in normal boot mode.
3. Open Serial Monitor at **115200 baud**. Set and save the servo centre before running the sorter. The log shows label scores, confirmation state and the running sort counts.

<details>
<summary>Arduino IDE settings</summary>

| Setting | Value |
| --- | --- |
| Board | AI Thinker ESP32-CAM |
| PSRAM | Enabled (required) |
| Partition scheme | Huge APP (3 MB No OTA / 1 MB SPIFFS) |
| ESP32 core | esp32 by Espressif 2.0.17 |

</details>

<details>
<summary>Serial calibration keys</summary>

| Key | Action |
| --- | --- |
| `c` | Move to the saved centre |
| `+` / `-` | Nudge the angle by one degree |
| `k` | Save the current angle as the centre |
| `d` | Restore and save the default centre (135°) |
| `l` / `r` | Try a left or right turn |
| `s` | Try both turns, returning to centre after each |

The firmware warns when the saved centre is outside 45°–135° because a turn may be clipped.

</details>

## Components and cost

**2,050.00 EGP recorded total.** [Print-ready cost sheet (PDF)](docs/components-and-cost.pdf) · [Itemised table](docs/components-and-cost.md)

## Credits

**AIP Team** · Intro to Computer Vision and Robotics course project.

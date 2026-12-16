# Smart Waste Sorting Robot

An ESP32-CAM (AI Thinker) looks at the item in front of it, classifies it with an Edge Impulse model, and moves a servo to send it one way or the other: cans go left, plastic goes right.

Firmware: `firmware/waste_detection_sorter/waste_detection_sorter.ino`

## How it decides

- Nothing seen: the servo stays at the centre point.
- Can: the servo turns 45 degrees left from the centre, holds, and comes back to the centre.
- Plastic: the servo turns 45 degrees right from the centre, holds, and comes back to the centre.
- The same class has to be the top label in 3 frames in a row before the robot acts. A frame without a valid label cancels the count.
- A label counts only when it is `can` or `plastic` with a confidence of at least 0.65. `none` never counts.
- The camera does not capture while the servo moves. The sort cycle runs first, then the frame buffers are flushed.
- After a sort the robot waits for an empty view (2 frames with nothing detected, or a 10 second timeout) before it can sort again.

## The model

- Edge Impulse project `waste_detection_inferencing`, version 1.0.5
- 96x96 RGB image classification, int8, EON compiled
- Labels: `can`, `none`, `plastic`
- The camera captures QVGA (320x240) JPEG frames, converts them to RGB888, then crops and interpolates to the model input.

## Hardware and wiring

| Connection | Detail |
| --- | --- |
| Servo signal | GPIO 13 |
| Servo power (red) | external 5 V supply, not the 3.3 V pin |
| Servo ground | joined with the ESP32-CAM ground |
| Capacitor | 470-1000 uF across the servo 5 V and GND |

The servo is driven with LEDC at 50 Hz, 16 bit resolution, 600-2400 us pulse range. The built-in red LED on GPIO 33 (active low) is on while a detection is being confirmed.

## Build and flash

Arduino IDE settings:

| Setting | Value |
| --- | --- |
| Board | AI Thinker ESP32-CAM |
| PSRAM | Enabled (required) |
| Partition Scheme | Huge APP (3MB No OTA/1MB SPIFFS) |
| ESP32 core | esp32 by Espressif 2.0.17 |

The sketch includes `waste_detection_inferencing.h`, so the Edge Impulse Arduino library exported for this model (waste_detection_inferencing v1.0.5) has to be installed in the Arduino IDE.

The firmware stops with an error on boot if PSRAM is not found, if the image buffer cannot be allocated in PSRAM, or if the model has no `can` / `plastic` labels.

## Centre calibration

Open the Serial Monitor at 115200. The centre point is saved in flash and loaded at boot, so it survives a power cycle.

| Key | Action |
| --- | --- |
| `c` | move to the saved centre |
| `+` | nudge the angle +1 degree |
| `-` | nudge the angle -1 degree |
| `k` | save the current angle as the new centre |
| `d` | reset the centre to the default (135) and save it |
| `l` | test the left turn |
| `r` | test the right turn |
| `s` | sweep: left turn, then right turn |

The default centre is 135 degrees. Saving a centre outside 45-135 prints a warning that one side will be clipped.

## Serial output

Every loop prints the score of each label and the current mode (`idle`, `confirming` or `waiting-empty`). Each confirmed sort prints the class, the direction and the running can and plastic counts.

## Components and cost

The full components and cost list is in [docs/components-and-cost.md](docs/components-and-cost.md).

## Credits

### AIP Team

Team members are listed below.

<!-- member names to be added -->

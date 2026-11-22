Two identical wheeled robots ride on the drone, drive themselves off it onto the Designated Landing Zone (DLZ), and later drive back on, with no human input. The drone itself is only a flight controller flying a GNSS waypoint mission; the autonomy work lives in the payload robots and in the messages passed between them and the aircraft.

That autonomy is where the points are. Under the 2027 SAE rules an autonomous Payload Delivery scores 8× payload weight and an autonomous Payload Capture 15×, against 1× and 2× when flown manually.

This guide describes the working design, how the pieces fit together, and what each of the six subteams builds. Inside each subteam's scope, the details are still open; the overall shape below is the working plan.

## Current Design
[Payload Design](https://queensaerospace.onshape.com/documents/7325477a9635199869ee6e46/w/db983fb08a181a9e9333240f/e/23062bae497ad6c9dcdc917f?aa=true)

## The proposed solution

Each payload is a small autonomous robot: it listens to the aircraft over radio, drives off the ramp when the drone lands, and drives back on when its turn comes. The drone stays simple (a flight controller, a ramp, and a light interface board), and everything that needs intelligence rides on the payloads.

### What carries what

| Function | On the drone | On each payload (×2, identical) |
| --- | --- | --- |
| Compute | Flight controller (PX4) flying GNSS waypoints from QGroundControl; docking interface MCU (RP2040, \~2.2 g) | Raspberry Pi 5 running ROS2 nodes and AprilTag detection; ESP32 as the payload MCU |
| Low-level control | Flight controller drives the rear ramp actuator | ESP32 driving the wheels |
| Sensing | Benewake TFmini-S lidar (landing height; still under review) | Camera, IMU, line-following sensor, latch sensor, STMicroelectronics VL53L9 lidar |
| Localization | AprilTags on the airframe | Marker pose, IMU, and DLZ line-following combined |
| Radio | Two telemetry radios, one dedicated link per payload | One MicoAir LR900-A 915 MHz radio on its dedicated link, wired to the ESP32 |
| Power | Drone's 4S pack | Own small LiPo, independent of the drone; only the ESP32 and radio stay powered while asleep |

### One mission cycle

<img width="836" height="338" alt="image" src="https://github.com/user-attachments/assets/4f56c160-2bd4-4b74-90b7-c79061b0f83c" />

Three telemetry messages gate this cycle: start moving, confirmed docked, and stop on the DLZ. The two payloads run different state machines (exit-and-clear versus approach-and-climb), so a deliberate hold keeps the staged payload still until the first has cleared the path.

### Payload sleep logic

A payload spends most of the mission idle, so it sleeps to save its own small LiPo. The ESP32 is the one part that never sleeps: it is always powered and always connected to the radio module, so the payload can hear the aircraft at any time. Everything else (Raspberry Pi 5, camera, IMU, line-following sensor, lidar and motor driver) is switched off while the payload sleeps.

- **Always on:** ESP32 and the LR900-A radio, listening on the payload's dedicated link.
- **Off while asleep:** Pi 5, camera, IMU, line-following sensor, lidar, motor driver.
- **Wake:** the ESP32 receives the start-moving message over the radio, switches the rest of the electronics on, and the Pi 5 boots and takes over deciding while the ESP32 keeps driving the wheels and the radio link.
- **Sleep:** once the payload has finished its move (confirmed docked, or stopped on the DLZ), the ESP32 powers the rest back down and returns to listening.

Because the Pi 5 has to boot after a wake message, the start-moving message needs to arrive early enough to cover that boot time. The exact wake and sleep triggers and the power-switching hardware are still being confirmed with electrical and telemetry.

### Lidar

Each payload carries an STMicroelectronics VL53L9 lidar (STEVAL-VL53L9). The BOM lists its job as helping the camera with depth perception. The camera plus AprilTags gives marker pose, but a time-of-flight depth reading adds a direct distance measurement that does not depend on tag visibility or lighting. That helps the payload:

- Confirm how far it is from the ramp and airframe on approach, and cross-check the distance from AprilTag pose.
- Detect the ramp edge and climb, as another input alongside IMU tilt and the contact switch for the "on the ramp" decision.
- Detect another payload or obstacle in its path, which supports the interlock that keeps the staged payload still until the first has cleared.

The lidar is powered down with the rest of the payload electronics while it sleeps, and comes up on wake. Note the VL53L9 is marked out of stock in the BOM, so a substitute may be needed. The drone also carries a Benewake TFmini-S lidar as a landing height sensor; the BOM questions whether it is needed given RTK and the barometer.

## How the pieces talk to each other

<img width="825" height="565" alt="image" src="https://github.com/user-attachments/assets/4d605250-f195-430c-9aa8-b84bb9a845de" />


The docking MCU relays flight-controller and latch-sensor state to each payload over that payload's own link. On each payload, the ESP32 holds the radio link, the Pi 5 decides and the ESP32 drives. Both links run two-way, and the exact message plan is being confirmed with electrical.

## Perception

Perception tells each payload where the aircraft and ramp are, by detecting AprilTags with the onboard camera and estimating their pose. It uses classical computer vision on the Raspberry Pi 5, so there is no machine-learning training pipeline to staff.

**Owns**

- AprilTag marker layout on the airframe: how many tags, and where, so orientation is recoverable from any approach angle
- Camera calibration (intrinsics and distortion), which pose accuracy depends on more than the detection algorithm
- The detection and pose-estimation pipeline on the Pi 5, including latency and reliability
- Fusing the VL53L9 lidar depth with tag pose to help detect the ramp and aircraft
- Getting pose out to navigation and mission control reliably (the cross-system comms)

**Gives and gets**

- Gets: camera frames, lidar depth readings and the calibration
- Gives: marker pose relative to the payload, and the visual "on the ramp" signal that is combined with IMU tilt and the contact switch

## Simulation

Simulation lets the team test the payload's docking, ramp and DLZ logic in Gazebo before any hardware exists. Also building out a MATLAB simulation to compete in a side-competition!

**Owns**

- The Gazebo and ROS2 simulation stack, and the choice of how to run it alongside the flight controller's software-in-the-loop (SITL) setup
- MATLAB Simulation
- Robot descriptions for the payload chassis and for the drone

**Gives and gets**

- Gets: chassis geometry and sensor mount positions once they are fixed, and the state machines from Pi↔ESP32 and Perception to run against
- Gives: a place to test every other subteam's logic early, and a regression fixture that stays in use through competition

## Telemetry

Telemetry is the radio link that lets the aircraft and the payloads act as one system. It also carries the messages that start, confirm and end each payload's movement.

**Owns**

- The MAVLink bridge between the payloads and the flight controller, including ramp and takeoff command traffic
- Mission initiation and finish signaling: the start-moving signal to a specific payload, the confirmed-docked signal back to the drone, and the stop-on-the-DLZ signal
- Lost-link behavior: what each side does if the link drops mid-sequence

**Gives and gets**

- Gets: flight controller state (landed or not), latch sensor state, and commands from the payload state machines
- Gives: the triggers that tell a payload when to move, when it is docked, and when to stop

## Pi↔ESP32 communication and motor control

This subteam makes the payload move. The Raspberry Pi 5 decides what to do; the ESP32 carries it out with the steady timing that driving wheels needs, and the link between them has to be reliable in both directions.

**Owns**

- The ESP32↔Pi serial bridge: motor and state commands one way, sensor readback the other
- The payload sleep logic: the ESP32 stays on with the radio, and powers the rest of the payload up on the wake message and down again when the move is done
- Differential-drive control of the two driven wheels (servos or DC motors), bench-tested in isolation from camera and telemetry
- The payload's state machines, including the two-payload interlock that keeps the staged payload still until the first has cleared the path

**Gives and gets**

- Gets: marker pose and lidar depth from Perception, line position from Line-following, and start, docked and stop messages from Telemetry
- Gives: wheel motion, the docked and on-ramp confirmations, and the commands to raise or lower the ramp

## Line-following

Line-following gives the payload a dependable way to know where it is on the DLZ, as a complement to marker-based docking. It covers both the control that follows the line and the design of the line layout itself.

**Owns**

- The DLZ line layout: the placement and pattern of the lines the payload follows
- Line-following control, from the sensor reading to steering commands

**Gives and gets**

- Gets: the line sensor reading on the payload
- Gives: a position cue on the DLZ that Pi↔ESP32 combines with marker pose and IMU

## Waypoint navigation and remote calibration

This subteam owns the aircraft side of the mission and keeps every sensor trustworthy in the field. It is two groups under one category: mission control of the drone, and remote calibration.

**Owns**

- GNSS waypoint missions flown from QGroundControl, from a single fly-out-and-back up to the full DLZ-to-DLZ competition plan
- A calibration workflow for aircraft-side and payload sensors that can be re-run in the field without a bench teardown

**Gives and gets**

- Gets: payload commands arriving through Telemetry, and calibration targets from Perception and Pi↔ESP32
- Gives: the flight controller state that triggers the whole drop-off sequence, and calibrated sensors ahead of every flight test

## 

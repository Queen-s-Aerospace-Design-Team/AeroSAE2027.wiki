This page holds links to external resources we have personally found useful. Do not feel like you need to know everything on this page! This is here for you when it is needed, not as prerequisite knowledge.

## Git/GitHub:
- [Git commands](https://git-scm.com/cheat-sheet) - Git commands
- [What is GitHub](https://www.youtube.com/watch?v=w3jLJU7DT5E) - Learn about GitHub!
- [What is the difference between Git and GitHub?](https://www.geeksforgeeks.org/git/git-vs-github/) - Differences and similarities with Git and GitHub

## Docker:
- [Docker Docs](https://docs.docker.com/) - general docs + chatbot to ask about any Docker stuff

## Linux:
- [What is Linux?](https://www.linux.com/what-is-linux/) - Introduction to Linux
- [Video about Linux](https://www.youtube.com/watch?v=D6phozWrMcg) - Short video introducing Linux
- [Linux Commands](https://www.geeksforgeeks.org/linux-unix/basic-linux-commands/) - Some useful Linux commands (focus on commands 1-9, 14)

## PX4
- [PX4 Docs](https://docs.px4.io/main/en/development/development) - PX4s general development guide

## Robot Operating System (ROS)
- [ROS2 Jazzy Docs](https://docs.ros.org/en/jazzy/index.html) - ROS docs
- [Video about ROS](https://www.youtube.com/watch?v=7TVWlADXwRw) - Good ROS introduction

## Perception
### AprilTags
- [Tag images (apriltag-imgs)](https://github.com/AprilRobotics/apriltag-imgs)
- [Detector library (apriltag)](https://github.com/AprilRobotics/apriltag)
- [AprilTag project page and background](https://april.eecs.umich.edu/software/apriltag)
- [WPILib AprilTag intro](https://docs.wpilib.org/en/stable/docs/software/vision-processing/apriltag/apriltag-intro.html) (a plain explanation)
- [OpenCV ArUco/AprilTag detection tutorial](https://docs.opencv.org/4.13.0/d5/dae/tutorial_aruco_detection.html)

### Camera and calibration
- [OpenCV camera calibration](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html)
- [ROS camera_calibration package (image_pipeline)](https://github.com/ros-perception/image_pipeline) (the ROS 2 way to calibrate)
- [Camera Module 3 specs](https://www.raspberrypi.com/products/camera-module-3/) (for the real camera)
- [Connecting a camera to the Pi 5](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#install-a-camera)
- [Picamera2 manual](https://datasheets.raspberrypi.com/camera/picamera2-manual.pdf)

### ROS 2
- [apriltag_ros](https://github.com/christianrauch/apriltag_ros): an existing ROS 2 AprilTag node that publishes poses on /tf and a detections topic
- [tf2 (coordinate frames)](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Tf2/Tf2-Main.html)
- [REP 103: ROS frame conventions](https://www.ros.org/reps/rep-0103.html)

## Telemetry
### Hardware
- Aircraft docking board: [Adafruit QT Py RP2040](https://www.adafruit.com/product/4900) ([PiShop Canada](https://www.pishop.ca/product/adafruit-qt-py-rp2040/))
- LoRa radio (aircraft and each robot): [Adafruit RFM95W 915 MHz breakout](https://www.adafruit.com/product/3072) ([PiShop Canada](https://www.pishop.ca/product/adafruit-rfm95w-lora-radio-transceiver-breakout-868-or-915-mhz-radiofruit/))
- Antenna (82 mm wire) and RFM95W wiring guide: [Adafruit assembly guide](https://learn.adafruit.com/adafruit-rfm69hcw-and-rfm9x-lora-packet-radio-breakouts/assembly)
- Robot computer: [Raspberry Pi 5](https://www.raspberrypi.com/products/raspberry-pi-5/)
- Flight controller: [ARK ARKV6X-RT](https://docs.px4.io/main/en/flight_controller/ark_v6xrt)
- Carrier board: [ARK Pixhawk Autopilot Bus (PAB)](https://docs.arkelectron.com/products/flight-controller/ark-pixhawk-autopilot-bus-carrier) and its [pinout](https://docs.arkelectron.com/products/flight-controller/ark-pixhawk-autopilot-bus-carrier/pinout) (TELEM2 is the RP2040 link)
- Aircraft telemetry radio: [MicoAir LR900](https://micoair.com/radio_telemetry_lr900f/)

### MAVLink messages the RP2040 reads from PX4
All are in the [MAVLink common message set](https://mavlink.io/en/messages/common.html).
- [HEARTBEAT](https://mavlink.io/en/messages/common.html#HEARTBEAT): also carries the armed flag
- [GPS_RAW_INT](https://mavlink.io/en/messages/common.html#GPS_RAW_INT): GPS fix type, using the [GPS_FIX_TYPE](https://mavlink.io/en/messages/common.html#GPS_FIX_TYPE) values (RTK float and fixed)
- [GLOBAL_POSITION_INT](https://mavlink.io/en/messages/common.html#GLOBAL_POSITION_INT): position and ground speed
- [EXTENDED_SYS_STATE](https://mavlink.io/en/messages/common.html#EXTENDED_SYS_STATE): landed state, using the [MAV_LANDED_STATE](https://mavlink.io/en/messages/common.html#MAV_LANDED_STATE) values
- [STATUSTEXT](https://mavlink.io/en/messages/common.html#STATUSTEXT): possible way to log LOAD_COMPLETE to PX4
- [MAV_CMD_SET_MESSAGE_INTERVAL](https://mavlink.io/en/messages/common.html#MAV_CMD_SET_MESSAGE_INTERVAL): how a device asks PX4 for a message at a set rate

### How PX4 handles MAVLink
- [MAVLink Messaging in PX4](https://docs.px4.io/main/en/mavlink/)
- [Streaming MAVLink messages](https://docs.px4.io/main/en/mavlink/streaming_messages.html): which messages PX4 sends and how fast
- [MAVLink peripherals](https://docs.px4.io/main/en/peripherals/mavlink_peripherals.html): setting up a MAVLink connection on a serial port such as TELEM2
- [PX4 message docs](https://docs.px4.io/main/en/msg_docs/)
- [MAVLink guide](https://mavlink.io/en/)

### Simulation and robot software
- [PX4 simulation](https://docs.px4.io/main/en/simulation/)
- [ROS 2 topics concept page](https://docs.ros.org/en/rolling/Concepts/Basic/About-Topics.html) (Rolling docs; use the page for our ROS 2 version)

## Simulation
### Gazebo
- [Gazebo Sim library](https://gazebosim.org/libs/sim/)
- [Gazebo documentation](https://gazebosim.org/docs)
- [Gazebo Sim tutorials](https://gazebosim.org/api/sim/9/tutorials.html)
- [Gazebo camera sensor example](https://gazebosim.org/api/sensors/9/boundingbox_camera.html)
### PX4
- [PX4 simulation overview](https://docs.px4.io/main/en/simulation)
- [PX4 Gazebo vehicles](https://docs.px4.io/main/en/sim_gazebo_gz/vehicles.html)
- [PX4 multi-vehicle simulation](https://docs.px4.io/main/en/sim_gazebo_gz/multi_vehicle_simulation)
- [PX4 releases](https://github.com/PX4/PX4-Autopilot/releases)
- [ARK ARKV6X-RT flight controller](https://docs.px4.io/main/en/flight_controller/ark_v6xrt)
### ROS 2
- [PX4 ROS 2 user guide](https://docs.px4.io/main/en/ros2/user_guide)
- [PX4 ROS 2 offboard control example](https://docs.px4.io/main/en/ros2/offboard_control)
- [px4_msgs](https://github.com/PX4/px4_msgs)
- [px4_ros_com](https://github.com/PX4/px4_ros_com)
- [Micro XRCE-DDS Agent](https://github.com/eProsima/Micro-XRCE-DDS-Agent)
- [ros_gz (ROS 2 and Gazebo bridge)](https://github.com/gazebosim/ros_gz)
- [gz_ros2_control](https://control.ros.org/master/doc/gz_ros2_control/doc/index.html)
### MATLAB
- [MathWorks SAE Aero Design page](https://www.mathworks.com/academia/student-competitions/sae-aero-design.html)
- [MathWorks global competition winners](https://www.mathworks.com/academia/students/competitions/global-competitions/winners.html)




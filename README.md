# robot-navigation

This repository contains a Python prototype of an autonomous navigation system for a garbage-collection robot, designed to run on a Raspberry Pi. It uses the following:
* LiDAR for object detection
* Ultrasonic sensor for object height detection
* Pi cameras for ML classification
* IMU for angle tracking
* Rotary wheel encoders for distance tracking

Unfortunately, Python is not very suitable for embedded development and so this should eventually be redesigned around a PIC24 (or similar) microcontroller in C/C++. Current movement operations are very rudimentary (bitmasks sent over GPIO pins to a PIC24 for controlling motors). A better design might have the sensors run on a secondary controller, e.g., a Raspberry Pi, while the primary controller, e.g., a PIC24, sleeps until interrupted by a sensor input on any of its IOC pins.

**The actual navigation algorithm is quite terrible.** The robot basically drives up and down through a square defined by perimeter constants, periodically checks for garbage, collects it if spotted, and returns to its path. If nothing is spotted, it just keeps driving and checks again later. This is somewhat okay for a prototype but some sort of SLAM implementation would be much more useful. One might even suggest making the whole thing from scratch with ROS 2 (or some other robotics framework), which I probably would not disagree with. 

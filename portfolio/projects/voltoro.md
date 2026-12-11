# Voltoro

[Portfolio](../README.md) · Electronics and motion control · 2024

Voltoro is a gesture-controlled omnidirectional robot. The project combined an MPU-6050 inertial sensor in a glove, ESP32 and ESP8266 hardware, and an ESP-NOW wireless link.

## From gesture to movement

1. The glove senses motion with the MPU-6050.
2. The control system converts gestures into movement commands and communicates wirelessly over ESP-NOW.
3. The KiwiDrive platform coordinates its wheel motors to produce omnidirectional motion.

## My contribution

I wrote the robot-side C++ code that turns incoming movement commands into motor control for the KiwiDrive platform. A key design goal was to smooth transitions between commands to limit current peaks during changes in motion.

Our team combined the glove, wireless link and drive system to demonstrate gesture-controlled movement.

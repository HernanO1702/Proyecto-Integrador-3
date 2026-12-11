# Revolventory

[Portfolio](../README.md) · Embedded systems and IoT · 2025

Our academic team built a dispenser to track the withdrawal and return of electronic components in a laboratory.

## System design

| Layer | Responsibility |
| --- | --- |
| ESP32 firmware in C++ | Read sensors and drive the dispensing mechanism, including the stepper motor. |
| MQTT | Carry inventory information between the device and the monitoring platform. |
| ThingsBoard | Display stock levels and reservations for the operator. |

## My contribution

I was responsible for the complete ThingsBoard implementation. I configured device telemetry and dashboards so an operator could check stock while the ESP32 handled sensing and motor control. The dispenser, device firmware and end-to-end integration were a team effort.

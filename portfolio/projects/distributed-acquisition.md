# Distributed distance measurement

[Portfolio](../README.md) · [Team repository](https://github.com/manueloyh/Obligatorio) · [Acceptance tests](https://github.com/manueloyh/Obligatorio/blob/main/docs/pruebas/26-aceptacion-obligatorio2.md)

How can periodic measurements continue while a web client requests a new reading, the database is busy or a sensor echo is missing?

## Architecture

```mermaid
flowchart TD
    A["Ultrasonic sensor and button"] --> B["STM32 · FreeRTOS"]
    B <-->|"Isolated UART · 4800 baud, 8N1"| C["Raspberry Pi 3 B+ · serial manager"]
    C --> D["Acquisition queue"]
    D --> E["MariaDB writer"]
    F["Web server"] <-->|"JSON over Unix socket"| C
```

The STM32 handles sensor timing and records the source of each attempt. A single serial owner on the Pi correlates requests with responses. The web server sends operations over a local socket. A separate worker handles database writes, keeping a slow insert out of the receive loop.

The team observed errors on the return path at 9600 baud. The documented acceptance run used 4800 baud and two 4N25 optocouplers. Retaining unsuccessful attempts with an empty distance field allows the operator to distinguish a missing echo from a missing record.

## Bench results

The team reviewed a 66-row export on November 12, 2026.

| Trigger | Valid distance | No echo | Total |
| --- | ---: | ---: | ---: |
| Periodic | 31 | 30 | 61 |
| Push button | 2 | 0 | 2 |
| Web request | 2 | 1 | 3 |
| **Total** | **35** | **31** | **66** |

The export contained distinct database IDs. One successful web request followed a restart of the STM32 sequence. The operator also reported that the configured thresholds survived a restart. The CSV records measurements, so it cannot establish what the screen displayed during a disconnection.

## My contribution

I developed the STM32 firmware. My work included [integrating the acquisition, control and LED tasks](https://github.com/manueloyh/Obligatorio/commit/096c90c4371f5445848fac8863bc873fb71bdc50), [completing the FreeRTOS application and documenting the ultrasonic sensor](https://github.com/manueloyh/Obligatorio/commit/62094f2d786ac99f9519263c80bdc2d27b9dbcc5) and [validating the isolated UART link](https://github.com/manueloyh/Obligatorio/commit/5eb0f4dadca5a2834467591f7024290f6e2863ce). The end-to-end system and acceptance results belong to the team.

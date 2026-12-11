# PIC32 digital piano

[Portfolio](../README.md) · Embedded audio and low-level programming · 2025

The mini piano runs on a PIC32MX340F512H. The project uses MIPS assembly in MPLAB X to generate musical notes and update an SSD1306 OLED display.

## Two outputs from one selection

| Output | Implementation | Purpose |
| --- | --- | --- |
| Tone | Timer and GPIO routines in MIPS assembly | Generate the selected musical note. |
| Visual feedback | SPI communication with an SSD1306 OLED | Display the current note or selected function. |

## My contribution

I wrote the MIPS assembly code in MPLAB X. The timer provides a repeatable time base for toggling the audio output, while the SPI interface carries display updates. This lets a single selection produce a tone and a corresponding visual indication.

The instrument and its electronics were a team project.

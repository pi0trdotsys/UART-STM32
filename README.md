# UART STM32

**Control STM32 GPIO with UART commands · Sterowanie GPIO STM32 komendami z UART**

![License](https://img.shields.io/github/license/pi0trdotsys/UART-STM32)

A simple project that lets you control the GPIO pins of a microcontroller with commands sent over the UART interface. Projects like this are especially useful in applications where remote control of digital inputs/outputs is required.

*Opis po polsku: prosty projekt umożliwiający sterowanie pinami GPIO za pomocą poleceń przesyłanych przez UART.*

## Features
- Single-character commands received on USART1 (interrupt driven, 9600 baud, 8N1).
- Controls three on-board LEDs on GPIOD: green (PD12), orange (PD13) and blue (PD15).

| Command | Action |
|---------|--------|
| `b` / `g` / `o` | Blue / green / orange LED on |
| `n` / `h` / `p` | Blue / green / orange LED off |
| `v` / `f` / `i` | Blink blue / green / orange LED (20 toggles, 500 ms each) |

## Tech stack
- STM32F411VE (STM32CubeIDE project in `UART/`), C, STM32 HAL

## Getting started
1. Open the `UART/` folder as a project in STM32CubeIDE, build it and flash it to the board.
2. Connect a serial terminal to USART1 at 9600 baud and send one of the characters above.

## Project status
Stable / low activity

## License
MIT - see [LICENSE](LICENSE)

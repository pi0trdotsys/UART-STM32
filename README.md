<div align="center">

# UART STM32

**Turn the LEDs of an STM32 board on and off by sending single letters over a serial port.**

🇬🇧 English · [🇵🇱 Polski](README.pl.md)

[![CI](https://github.com/pi0trdotsys/UART-STM32/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/UART-STM32/actions/workflows/ci.yml)
![STM32F411VE](https://img.shields.io/badge/STM32-F411VE-03234B?logo=stmicroelectronics&logoColor=white)
[![License](https://img.shields.io/github/license/pi0trdotsys/UART-STM32)](LICENSE)

[Report a problem](https://github.com/pi0trdotsys/UART-STM32/issues)

</div>

A small firmware project that controls the GPIO pins of a microcontroller with commands sent over UART. You type a letter in a serial terminal on your computer, and an LED on the board turns on, turns off or blinks. The same approach is useful wherever digital outputs have to be controlled remotely, and the code is short enough to serve as a first example of UART interrupts on STM32.

## Features

- **One letter, one action:** every command is a single character, so any serial terminal will do.
- **Three LEDs:** green, orange and blue, and each of them can be turned on, turned off or set to blink.
- **Reception by interrupt:** the microcontroller reacts to a character in the USART1 interrupt instead of polling the port.
- **Complete STM32CubeIDE project:** pins and clocks are described in `UART/UART.ioc`, so you can change them in STM32CubeMX.

## Getting started

You need a board with an STM32F411VE, a USB-UART adapter that works at 3.3 V, and [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html). The LED pins are the same as on the STM32F411E-DISCO (Discovery) board.

### Build and flash

1. Download the code:

   ```bash
   git clone https://github.com/pi0trdotsys/UART-STM32.git
   ```

2. Open the `UART/` folder as a project in STM32CubeIDE, build it and flash it to the board.

### Connect and test

1. Connect the adapter to USART1:

   | STM32 pin | Adapter |
   |---|---|
   | PA9 (TX) | RX |
   | PA10 (RX) | TX |
   | GND | GND |

2. Open a serial terminal at 9600 baud, 8 data bits, no parity, 1 stop bit.
3. Send `b`. The blue LED turns on. Send `n` to turn it off.

## Commands

| LED | Pin | On | Off | Blink |
|---|---|---|---|---|
| Green | PD12 | `g` | `h` | `f` |
| Orange | PD13 | `o` | `p` | `i` |
| Blue | PD15 | `b` | `n` | `v` |

- Blinking means 20 changes of state, one every 500 ms, so it takes 10 seconds.
- Letters have to be lowercase. Any other character is ignored.
- The firmware sends nothing back, so the terminal stays empty. Watch the LEDs.

## How it works

The main loop keeps USART1 ready to receive the next character. When one arrives, the interrupt calls `HAL_UART_RxCpltCallback()` in `UART/Core/Src/main.c`, which recognizes the letter and runs the function for that LED (`onBlue()`, `offBlue()`, `blinkBlue()` and so on). To add your own command, add a `case` there.

## Tech stack

- STM32F411VE (Arm Cortex-M4)
- C with the STM32 HAL library
- STM32CubeIDE and STM32CubeMX

## Development

| Path | What is inside |
|---|---|
| `UART/Core/Src/main.c` | commands, LED functions, clock and UART setup |
| `UART/UART.ioc` | STM32CubeMX configuration: pins, clocks, interrupts |
| `UART/Drivers/` | STM32 HAL and CMSIS libraries |

On every pull request and every push to `main`, GitHub Actions compiles all C sources with `arm-none-eabi-gcc`. There are no automated tests of the program's behavior.

## Project status

Stable, with low activity. Known limitation: blinking runs inside the UART interrupt, so for those 10 seconds the firmware does not react to new commands, and some of the characters sent in that time can be lost.

## License

MIT, see [LICENSE](LICENSE). The STM32 HAL and CMSIS files in `UART/Drivers/` come from STMicroelectronics and Arm and keep their own licenses (BSD-3-Clause and Apache-2.0).

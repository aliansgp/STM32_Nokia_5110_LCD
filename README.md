# Nokia 5110 (PCD8544) Graphical LCD Driver (STM32F407VG)

[![MCU](https://img.shields.io/badge/MCU-STM32F407VGTx-03234B.svg)](https://www.st.com/en/microcontrollers-microprocessors/stm32f407vg.html)
[![IDE](https://img.shields.io/badge/Toolchain-STM32CubeIDE%20%7C%20HAL-blue.svg)](https://www.st.com/en/development-tools/stm32cubeide.html)
[![Language](https://img.shields.io/badge/Language-C-555555.svg)](#)

Lightweight, customizable C driver library for the **Nokia 5110 (84x48)** graphical LCD on **STM32F407VG**, easily portable to other STM32 families.

## Features

- Custom bitmapped font rendering (`font.h`)
- Clean display initialization, cursor positioning, string/character rendering, and screen clearing (`nokia5110_LCD.c` / `.h`)
- GPIO-based interface configured via STM32CubeMX (`Nokia_5110.ioc`)

## Repository Structure

```text
├── Core/
│   ├── Inc/          # nokia5110_LCD.h, font.h, gpio.h, main.h
│   └── Src/          # nokia5110_LCD.c, gpio.c, main.c
├── Drivers/          # STM32F4xx HAL & CMSIS drivers
└── Nokia_5110.ioc    # STM32CubeMX pinout & clock configuration
```

## Build & Flash

1. Import into **STM32CubeIDE** and adjust pin mappings in `nokia5110_LCD.h` if targeting another STM32 board.
2. Build and flash via **ST-LINK**.

---

## Author

**Seyed Ali Abdollahian** — B.Sc. Electrical Engineering (Control), Amirkabir University of Technology (Tehran Polytechnic)  
GitHub: [@aliansgp](https://github.com/aliansgp) · Email: `aliansgp@gmail.com`

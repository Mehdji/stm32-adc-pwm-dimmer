![Illustration du projet](assets/dimmable_led.jpeg)

English | [Français](README.fr.md)

# Dimmable LED — STM32F446RE

Embedded STM32 project to control a dimmable LED (brightness control) on **STM32F446RE** using STM32CubeIDE/HAL.

## Overview

This repository includes:
- CubeMX configuration (`Dimmable_led.ioc`)
- application code (`Core/Src`, `Core/Inc`)
- STM32 HAL/CMSIS drivers (`Drivers/`)
- startup files and linker scripts

## Main structure

 - `Core/` : user code and HAL callbacks
- `Drivers/` : HAL + CMSIS
- `Startup/` : startup assembly file
- `Debug/` : build artifacts (ignored via `.gitignore`)

## Requirements

- STM32CubeIDE
- Nucleo/STM32 board based on **STM32F446RE**
- LED wiring (with resistor) according to your hardware schematic

## Build & Flash

1. Open the project in STM32CubeIDE.
2. Generate/update code from `.ioc` if needed.
3. Build the project (`Build`).
4. Flash the target (`Run`/`Debug`) via ST-Link.

## Notes

- Generated build files are excluded from version control via `.gitignore`.
- Add your PWM configuration details here (timer/channel/frequency) based on your setup.

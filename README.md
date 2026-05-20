# STM32 PWM DMA Duty Cycle Control

This project demonstrates PWM (Pulse Width Modulation) signal generation using STM32 Timer 1 with DMA support.  
Different PWM duty cycle values are automatically transferred using DMA without CPU intervention.


# Project Overview

The project uses:

- STM32 Microcontroller
- TIM1 PWM Mode
- DMA (Direct Memory Access)
- STM32 HAL Library

DMA continuously transfers predefined duty cycle values to the PWM register to generate varying PWM outputs automatically.


# Features

- PWM signal generation using TIM1
- DMA-based automatic duty cycle update
- Reduced CPU usage using hardware DMA
- Multiple duty cycle generation
- STM32 HAL based implementation


# Duty Cycle Values

uint32_t DMA_Buf[] = {20,40,60,80,100};

Generated PWM duty cycles:
- 20%
- 40%
- 60%
- 80%
- 100%


# Working Principle

1. TIM1 is configured in PWM mode.
2. DMA stores multiple PWM pulse values.
3. DMA transfers values automatically to TIM1 CCR register.
4. PWM duty cycle changes without CPU control.
5. PWM waveform is generated continuously on the output pin.


# Peripherals Used

- TIM1
- DMA1
- GPIO
- STM32 HAL Drivers


# Software Used

- STM32CubeIDE
- STM32 HAL Library


# PWM Configuration

| Parameter | Value |
|---|---|
| Timer | TIM1 |
| Prescaler | 16000 |
| Period | 100 |
| PWM Mode | PWM1 |
| DMA Mode | Circular |


# Applications

- Motor speed control
- LED brightness control
- Power electronics
- Signal generation
- Embedded automation


# Output

PWM output waveform with changing duty cycles generated automatically using DMA.

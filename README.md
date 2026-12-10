# FOC Motor Controller (STM32G474)

A field-oriented control (FOC) controller for a 3-phase gimbal motor, built from scratch on an STM32G474 with a magnetic encoder and a prebuilt 3-phase driver board. The goal is a closed-loop speed controller with current sensing, plus CAN telemetry and commands, structured as a hard-real-time control path (interrupts) alongside RTOS tasks for everything else.

**Status:** work in progress. Milestone 1 is complete and Milestone 2 (open-loop spin) is in progress. See [Roadmap](#roadmap).

## Hardware

| Part                                 | Role                                            |
| ------------------------------------ | ----------------------------------------------- |
| NUCLEO-G474RE (STM32G474RE, 170 MHz) | Controller                                      |
| X-NUCLEO-IHM07M1                     | 3-phase motor driver expansion board            |
| AS5047P                              | Magnetic rotor-angle encoder (SPI, 14-bit)      |
| 2208 gimbal motor                    | Motor under test (pole pairs: _to be verified_) |
| Bench supply                         | ~12 V bus, with current limit                   |

## Software and toolchain

- STM32CubeIDE 2.0.0, project configured in `FOC.ioc` (CubeMX toolchain set to STM32CubeIDE)
- STM32 HAL
- FreeRTOS (CMSIS-RTOS v2), with TIM7 as the HAL timebase
- Serial debug output over the Nucleo's ST-LINK virtual COM port

## Pin map

| Signal                   | Pin                | Notes                                                                                                                      |
| ------------------------ | ------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| SPI2 SCK                 | PB13               | Encoder clock                                                                                                              |
| SPI2 MISO                | PB14               | Encoder data out                                                                                                           |
| SPI2 MOSI                | PB15               | Encoder data in                                                                                                            |
| `ENC_CS`                 | PB12               | GPIO chip select, idles high                                                                                               |
| TIM1 PWM (phases)        | PA8 / PA9 / PA10   | Center-aligned, ~20 kHz                                                                                                    |
| `EN_U` / `EN_V` / `EN_W` | PC10 / PC11 / PC12 | Phase enables, low at boot                                                                                                 |
| `DIAG_EN`                | PA11               | Open-drain, initial high; the driver board pulls this line up externally, and the driver can pull it low to signal a fault |

PB13/PB14 are also routed to the expansion board's headers; those nets are still to be verified (spare GPIO and break input).

## Peripheral configuration

- **SPI2** (encoder): 16-bit frames, mode 1, prescaler 128 (about 1.33 Mbit/s).
- **TIM1** (PWM): center-aligned mode 1, period 4250, giving a 20 kHz PWM frequency at 170 MHz.
- **FDCAN1** was removed from the CubeMX configuration because its default pins clash with `DIAG_EN` on PA11. CAN pins are to be re-chosen (see roadmap).

## Encoder read

The AS5047P returns the angle on the reply to the _previous_ command, so each read sends `0xFFFF` twice and keeps the second reply. The angle is the lower 14 bits (`reply & 0x3FFF`).

## Firmware architecture

| Layer        | Runs in                        | Responsibilities                                                 |
| ------------ | ------------------------------ | ---------------------------------------------------------------- |
| Control path | TIM1 update interrupt (20 kHz) | Angle stepping, PWM duty updates, later the current loop         |
| Supervisory  | FreeRTOS tasks                 | Serial output, speed loop and CAN, fault handling, state machine |

The TIM1 update interrupt does not call any FreeRTOS functions. Its priority is set numerically below `configMAX_SYSCALL_INTERRUPT_PRIORITY` (5), so it is never masked by the RTOS and can stay deterministic. Anything that needs the RTOS is handled by tasks, not the interrupt.

## Roadmap

| #   | Milestone                                                     | Status      |
| --- | ------------------------------------------------------------- | ----------- |
| 1   | Read encoder angle over SPI                                   | Done        |
| 2   | Open-loop spin                                                | In progress |
| 3   | Current sensing, with the ADC sampled at the PWM valley       | Planned     |
| 4   | Current loop in an interrupt                                  | Planned     |
| 5   | Speed loop, then CAN, faults, and state machine as RTOS tasks | Planned     |

### Milestone 2 details (open-loop spin)

The electrical angle is advanced each PWM period in the TIM1 update interrupt. Three sine-based duty cycles, 120° apart, are written to the PWM compare registers, with the amplitude clamped to between 0 and `AMP_MAX`.

- **Step size per update:** `Δθ = 2π × f_electrical / f_update` radians (about 0.00157 rad at 5 Hz electrical and a 20 kHz update rate).
- **Amplitude limit:** `AMP_MAX = I_max × R_phase / V_bus × 4250`, where `I_max` is the chosen current limit, `R_phase` the measured winding resistance, and `V_bus` the bus voltage.
- The repetition counter is set to 1 so that update events occur at 20 kHz, not 40 kHz (center-aligned mode would otherwise update on both the up and down counts).
- The `DIAG_EN` line is checked for faults and stops the motor if pulled low.

## Bring-up and safety procedure

1. Keep all three phase enables low until the PWM outputs have been verified on a logic analyzer.
2. First power-up with the **motor disconnected** and a low bench-supply current limit.
3. Then connect the motor and run at a small amplitude and 5 Hz electrical frequency.
4. Raise amplitude and speed gradually only after each step behaves as expected.

## Open items

- Measure winding resistance and count pole pairs
- Choose the bus voltage and `I_max`, and compute `AMP_MAX`
- Pick FDCAN pins that don't collide with the driver board, and add a CAN transceiver
- Verify the PB13/PB14 nets on the expansion board

## Results

_To be filled in with measured numbers as each milestone is verified (for example, PWM waveform capture, current-loop step response, and speed regulation under load)._

## Building

1. Open the project in STM32CubeIDE 2.0.0.
2. Keep the `Core` folder in the main project folder, since a duplicate `Core` folder causes multiple-definition errors.
3. Build and flash to the NUCLEO-G474RE, then open the ST-LINK virtual COM port for serial output.

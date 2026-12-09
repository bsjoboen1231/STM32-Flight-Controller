# STM32F405 Flight Controller

Designing a custom STM32 Flight Controller, based on an ICM-42688-P IMU and DPS368 Barometer, made for a fixed-wing drone through KiCad. Planning on designing hardware compatible with the firmware, [INAV](https://github.com/iNavFlight/inav).

This flight controller is being independently developed to gain practical experience in PCB design, embedded systems, power electronics, and power distribution

**Current Status: Revision 1.0 — In Development**

## Features

- **Microcontroller:** STM32F405RGT6, ARM Cortex-M4, 168 MHz
- **IMU:** ICM-42688-P 6-axis accelerometer and gyroscope
- **Barometer:** DPS368
- **Firmware:** INAV (planned)
- **UART:** 6 serial ports
- **I2C:** 2 independent buses
- **SPI:** 1 interface
- **ADC:** 3 analog inputs
- **PINIO:** 2 programmable GPIO outputs
- **Storage:** MicroSD data logging (planned)
- **Power regulation:** 5 V and 3.3 V
- **USB:** USB-C
- **Debugging:** SWD
- **LEDs:** 2 power indicators and 2 programmable status indicators

## Connectivity

| Interface | Quantity | Purpose |
| --- | --- | --- |
| MOTOR INPUTS | 8 | 6 Servo inputs and 2 ESC inputs  |
| UART | 6 | Serial peripherals |
| I2C | 2 | Onboard sensors and external peripherals |
| SPI | 1 | Data storage |
| ADC | 3 | Analog measurements |
| PINIO | 2 | User-configurable GPIO outputs |
| USB | 1 | Computer communication |
| SWD | 1 | Programming and debugging |

## Connectors

This board incorporates external connectors to make the board more general purpose, and enables the use of external sensors and debugging through SWD.

## PCB Design

The hardware is designed using [KiCad](https://www.kicad.org/), with MCU peripheral configuration performed using STM32CubeMX.

### Front View

*PCB render coming soon.*

### Back View

*PCB render coming soon.*

## Firmware

The intended firmware platform is [INAV](https://github.com/iNavFlight/inav).

Board-specific firmware compatibility and hardware functionality have not yet been validated.

Useful links:

- [INAV Source Code](https://github.com/iNavFlight/inav)
- [INAV Documentation](https://inavflight.github.io/)

## Downloads

KiCad project files, schematics, Gerber files, and the bill of materials will be available following completion of Revision 1.0.

## Development Status

- [x] Component selection
- [x] MCU peripheral configuration
- [ ] Core schematic design
- [ ] Final schematic verification
- [ ] PCB layout
- [ ] Manufacturing and assembly
- [ ] Benchtop hardware validation
- [ ] Firmware integration

## References

- [FeroFlyF405](https://github.com/Ozonised/FeroFlyF405)
- Matek F405-WING V2
- SpeedyBee F405 WING
- ATOMRC F405 NAVI

## Author

**Brodie Sjoboen**

University of Washington — College of Engineering

---

This project is experimental hardware currently under development and has not been flight-tested.

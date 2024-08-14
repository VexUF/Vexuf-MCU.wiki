# EEPROM Memory Map

This page details the memory map for the configuration settings stored in the 16Kbit EEPROM on the board. The EEPROM is organized into 16-bit words, and this map outlines the specific addresses and lengths allocated for various configuration parameters.

## Overview

The EEPROM is organized into 16-bit words, with each address corresponding to a specific configuration parameter. The addresses are defined in the project's code, and the data is stored sequentially according to the configuration's requirements.

### Memory Map Layout

| **Address** | **Description**                         | **Length (Words)** | **Details**                                           |
|-------------|-----------------------------------------|--------------------|-------------------------------------------------------|
| 0x0000      | Configuration Flag                      | 1                  | Indicates whether a configuration is present          |
| 0x0001      | Configuration Version                   | 1                  | Version number of the configuration                   |
| 0x0002      | Configuration Count                     | 1                  | Number of configurations stored                       |
| 0x0003      | Serial Number                           | 12                 | Formatted String of MCU serial (22 bytes)             |
| 0x000F      | VexUF serial Number                     | 1                  | uint16 for the VexUF serial no.                       |
| 0x0010      | Registration Number                     | 5                  | Device registration number (10 Bytes)                 |
| 0x0015      | CallSign                                | 11                 | Operator's call sign (22 bytes)                       |
| 0x0020      | RESERVED                                | 16                 | RESERVED FOR FUTURE USE                               |
| 0x0030      | PWM1 Enabled                            | 1                  | Enable/disable PWM1                                   |
| 0x0031      | PWM1 Default                            | 1                  | Default configuration for PWM1                        |
| 0x0032      | PWM2 Enabled                            | 1                  | Enable/disable PWM2                                   |
| 0x0033      | PWM2 Default                            | 1                  | Default configuration for PWM2                        |
| 0x0034      | RESERVED                                | 3                  | RESERVED FOR FUTURE USE                               |
| 0x0037      | Serial Interface                        | 1                  | Serial interface configuration                        |
| 0x0038      | I2C Address                             | 1                  | I2C device address                                    |
| 0x0039      | I2C Type                                | 1                  | Type of I2C interface                                 |
| 0x003A      | LCD Address                             | 1                  | LCD controller address                                |
| 0x003B      | LCD Type                                | 1                  | Type of LCD display                                   |
| 0x003C      | LCD PWM                                 | 1                  | PWM configuration for LCD backlight                   |
| 0x003D      | SPI Type                                | 1                  | SPI interface type                                    |
| 0x003E      | Output Configuration                    | 1                  | Output configuration settings                         |
| 0x003F      | Actuators Default Configuration         | 1                  | Default configuration for actuators                   |
| 0x0040      | RESERVED                                | 96                 | RESERVED FOR FUTURE USE                               |
| 0x00A0      | Alarm Actuators Configuration           | 1                  | Configuration for actuators in alarm mode             |
| 0x00A1      | Alarm Output Configuration              | 1                  | Configuration for output in alarm mode                |
| 0x00A2      | Alarm PWM1 Configuration                | 1                  | PWM1 configuration in alarm mode                      |
| 0x00A3      | Alarm PWM2 Configuration                | 1                  | PWM2 configuration in alarm mode                      |
| 0x00A4      | Alarm TNC Enabled                       | 1                  | Enable/disable TNC in alarm mode                      |
| 0x00A5      | Alarm TNC Path                          | 1                  | Path for TNC in alarm mode                            |
| 0x00A6      | Alarm TNC Message                       | 1                  | TNC message for alarm mode                            |
| 0x00A6      | RESERVED                                | 1                  | RESERVED FOR FUTURE USE                               |
| 0x00A6      | ALARM 2 CONFIGURATION                   | 8                  | Same as 0x00A0 to 0x00A8                              |
| 0x00B0      | AV Enabled                              | 1                  | Enable/disable AV feature                             |
| 0x00B1      | AV LED Configuration                    | 1                  | LED configuration for AV feature                      |
| 0x00B2      | RESERVED                                | 3                  | RESERVED FOR FUTURE USE                               |
| 0x00B5      | AV Slow Rule Enabled                    | 1                  | Enable/disable slow rule for AV feature               |
| 0x00B6      | AV Slow Rule Minimum                    | 1                  | Minimum value for slow rule                           |
| 0x00B7      | AV Slow Rule Maximum                    | 1                  | Maximum value for slow rule                           |
| 0x00B8      | RESERVED                                | 1                  | RESERVED FOR FUTURE USE                               |
| 0x00B9      | AV Fast Rule Enabled                    | 1                  | Enable/disable fast rule for AV feature               |
| 0x00BA      | AV Fast Rule Minimum                    | 1                  | Minimum value for fast rule                           |
| 0x00BB      | AV Fast Rule Maximum                    | 1                  | Maximum value for fast rule                           |
| 0x00BC      | RESERVED                                | 1                  | RESERVED FOR FUTURE USE                               |
| 0x00BD      | AV On Rule Enabled                      | 1                  | Enable/disable "On" rule for AV feature               |
| 0x00BE      | AV On Rule Minimum                      | 1                  | Minimum value for "On" rule                           |
| 0x00BF      | AV On Rule Maximum                      | 1                  | Maximum value for "On" rule                           |
| 0x00C0      | Av2 and AV3 configuration               | 32 (2 AVS)         | Same as 0x00B0 to 0x00BF, twice (for Av2, Av3)        |
| 0x00E0      | Trigger Status                          | 1                  | Status of the trigger                                 |
| 0x00E1      | Trigger From Value                      | 1                  | Start value for trigger                               |
| 0x00E2      | Trigger To Value                        | 1                  | End value for trigger                                 |
| 0x00E3      | Trigger Test                            | 1                  | Test mode for trigger                                 |
| 0x00E4      | Trigger Actuators                       | 1                  | Actuators configuration for trigger                   |
| 0x00E5      | Trigger Output                          | 1                  | Output configuration for trigger                      |
| 0x00E6      | Trigger PWM1                            | 2                  | PWM1 configuration for trigger                        |
| 0x00E8      | Trigger TNC1                            | 4                  | TNC1 configuration for trigger                        |
| 0x00EC      | Trigger TNC2                            | 4                  | TNC2 configuration for trigger                        |
| 0x00F0      | Trigger TNC2                            | 384 (24 TRIGGERS)  | Same as 0x00E0 to 0x00EF, Repeated 24 times.          |
| 0x0270      | TNC Message 0                           | 32                 | TNC message buffer 1                                  |
| 0x0290      | TNC Message 2 - 9                       | 288 (9 messages)   | Same as 0x0270 - 0x028F, 9 times. for messages 1 - 9  |
| 0x03B0      | TNC Path 0                              | 16                 | TNC path buffer 1                                     |
| 0x0360      | TNC Path 1 - 4                          | 64  (4 TNC paths)  | Same as 0x03B0 - 0x03BF, 4 times. for path 1 - 4      |

### Future Extensions

This memory map is subject to updates as new features are implemented or as additional configurations are required. Please refer to this page regularly to stay up to date with the latest memory allocations.
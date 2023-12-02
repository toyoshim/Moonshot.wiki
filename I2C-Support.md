# I2C Support

Moonshot has an I2C connector, and it allows users to access essential data via I2C protocol.
Also burst register read automatically increase the target register address.
If you want to read the register X, X+1, and X+2, you just start read X for 3 bytes.

## Address: 0x58
## Register Map
|Address|Description|
|-|-|
|0x00 | P1 DIGITAL 0|
|0x01 | P1 DIGITAL 1|
|0x02 | P1 ANALOG 0 HIGH|
|0x03 | P1 ANALOG 0 LOW|
|0x04 | P1 ANALOG 1 HIGH|
|0x05 | P1 ANALOG 1 LOW|
|0x06 | P1 ANALOG 2 HIGH|
|0x07 | P1 ANALOG 2 LOW|
|0x08 | P1 ANALOG 3 HIGH|
|0x09 | P1 ANALOG 3 LOW|
|0x0a | P1 ANALOG 4 HIGH|
|0x0b | P1 ANALOG 4 LOW|
|0x0c | P1 ANALOG 5 HIGH|
|0x0d | P1 ANALOG 5 LOW|
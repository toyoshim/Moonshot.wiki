#Moonshot Protocol used over the extended CyberStick protocol
## Command Format
### Basic Format
|Direction| L0 Cycle  | H0      | L1      | H1      | L2        | H2        |
|---------|:---------:|:-------:|:-------:|:-------:|:---------:|:---------:|
|To Device|H          |L        |H        |L        |Command[7] |Command[6] |
|To Host 3|Button A|A'|Button E1|Y Axis[7]|X Axis[7]|Throttle[7]|Reserved[7]|
|To Host 2|Button B|B'|Button E2|Y Axis[6]|X Axis[6]|Throttle[7]|Reserved[7]|
|To Host 1|Button C   |Button F |Y Axis[5]|X Axis[5]|Throttle[7]|Reserved[7]|
|To Host 0|Button D   |Button G |Y Axis[4]|X Axis[4]|Throttle[7]|Reserved[7]|
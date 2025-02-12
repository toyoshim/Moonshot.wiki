# User Data Structure for Moonshot
## Overall Structure

```c
  uint8_t magic[4];  // { 'M', 'S', '6', '8' }
  uint8_t version;   // 1
  uint8_t mode;      // 0
  uint8_t padding[2];
  struct map[2];     // for P1 and P2
```

### mode
Default operation mode.

|value|Name|Description|
|-|-|-|
|0|Normal|ATARI 2B, or CPSF compatible 6B|
|1|Extended|Cyber Stick compatible, with extended Moonshot bi-directional protocol|
|2|MD|Mega Drive compatible 6B|

## Map Structure

```c
  struct {
    uint8_t map1;
    uint8_t map2;
    uint8_t rapid_fire;
    uint8_t padding;
  } digital_map[16];
  uint8_t analog_map[6];
```

### digital_map
Each player can handle 16 digital inputs for each.
Following assignment is an example for a PS controller, and actual assignment may depend on each controller.
|Index|Assignment|
|-|-|
|0|Up|
|1|Down|
|2|Left|
|3|Right|
|4|□|
|5|×|
|6|○|
|7|△|
|8|L1|
|9|R1|
|10|L2|
|11|R2|
|12|SHARE|
|13|OPTION|
|14|L3|
|15|R3|

### map1 / map2
|bit||7|6|5|4|3|2|1|0|
|-|-|-|-|-|-|-|-|-|-|
|map1||Start|Select|Up   |Down |Left |Right|Button 1|Button 2|
|map2||Button 3|Button 4|Button 5|Button 6|Button 7|Button 8|  -  |  -  |

### rapid_fire
|value|description|detailed pattern|
|-|-|-|
|0|OFF|*|
|1|30/s|*-|
|2|20/s|*--|
|3|15/s|**--|
|4|12/s|**---|
|5|10/s|***---|
|6|8.6/s|***----|
|7|7.5/s|****----|

### analog_map
Each player can handle 6 analog inputs for each.
Following assignment is an example for a PS controller, and actual assignment may depend on each controller.
|Index|Assignment|
|-|-|
|0|LX|
|1|LY|
|2|RX|
|3|RY|
|4|LT|
|5|RT|

|value|target|description|
|-|-|-|
|0|X axis|Right Stick (X axis) in CyberStick|
|1|Y axis|Right Stick (Y axis) in CyberStick|
|2|Reserved|Not used in CyberStick, but set in the reserved Left X axis place in the protocol|
|3|Throttle|Left Throttle (Y axis) in CyberStick|
|4(*1)|X axis (reversed)|Right Stick (X axis) revesed polarity in CyberStick|
|5(*1)|Y axis (reversed)|Right Stick (Y axis) revesed polarity  in CyberStick|
|6(*1)|Reserved (reversed)|Not used in CyberStick, but set in the reserved Left X axis place as reversed in the protocol|
|7(*1)|Throttle (reversed)|Left Throttle (Y axis) revesed polarity in CyberStick|

(*1) Supported from 1.02.0
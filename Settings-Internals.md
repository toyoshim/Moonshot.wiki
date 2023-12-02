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

+-------------+-----+-----+-----+-----+-----+-----+-----+-----+
| Byte Offset |  7  |  6  |  5  |  4  |  3  |  2  |  1  |  0  |
+-------------+-----+-----+-----+-----+-----+-----+-----+-----+
|     +0 (1P) |Start|Srvc |Up   |Down |Left |Right|Btn 1|Btn 2|
|     +1 (1P) |Btn 3|Btn 4|Btn 5|Btn 6|Btn 7|Btn 8|  -  |  -  |
|     +2 (2P) |Start|Srvc |Up   |Down |Left |Right|Btn 1|Btn 2|
|     +3 (2P) |Btn 3|Btn 4|Btn 5|Btn 6|Btn 7|Btn 8|  -  |  -  |
+-------------+-----+-----+-----+-----+-----+-----+-----+-----+
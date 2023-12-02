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
|1|Extended Cyber Stick|Cyber Stick compatible, with extended Moonshot bi-directional protocol|
|2|MD 6B|Mega Drive compatible 6B|

## Map Structure

```c
  struct {
    uint8_t map1;
    uint8_t map2;
    uint8_t rapid_fire;
  } digital_map[16];
  uint8_t analog_map[6];
```
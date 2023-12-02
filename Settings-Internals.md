# User Data Structure for Moonshot
## Overall Structure

```c
  uint8_t magic[4];  // { 'M', 'S', '6', '8' }
  uint8_t version;   // 1
  uint8_t mode;      // 0
  uint8_t padding[2];
  struct map[2];     // for P1 and P2
```

## Map Structure

```c
  struct {
    uint8_t map1;
    uint8_t map2;
    uint8_t rapid_fire;
  } digital_map[16];
  uint8_t analog_map[6];
```
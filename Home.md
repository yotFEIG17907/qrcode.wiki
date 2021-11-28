PXN-0082 Arcade Buttons

dev.read returns a 20 byte array

| Button Name | Byte | Bit | Notes |
|-------------|------|-----|-------|
| Options     | 2 | 0x0F | | 
| Share       | 2 | 0x20 | |
| L3/SL       | 2 | 0x40 | |
| R3/SR       | 2 | 0x80 | |
| L1/LB       | 3    | 0x01 |  |
| R1/RB       | 3    |   0x02  | |
| /B          | 3     |   0x20   | |
| Home        | 3  | 0x04 | |
| /A          | 3    | 0x0F | |
| /X          | 3    | 0x40 | |
| /Y          | 3     |  0x80    | |
| L2/LT       | 4    | 0xFF | All bits set when button pressed
| R2/RT       | 5    |  0xFF    | All bits set |

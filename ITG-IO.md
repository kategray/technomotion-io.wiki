# Outputs

First byte 0x00

Second Byte

| Bit | Light |
| --- | --- |
| 0x01 | P1 Right |
| 0x02 | P1 Left |
| 0x04 | P1 Down |
| 0x08 | P1 Up |
|  0x10 | P2 Right |
|  0x20 | P2 Left |
|  0x40 | P2 Down |
|  0x80 | P2 Up |

Third Byte

| Bit | Light |
| --- | --- |
| 0x01 | Marquee Top Left |
| 0x02 | Marquee Bottom Left |
| 0x04 | Marquee Top Right |
| 0x08 | Marquee Bottom Right |
| 0x10 | P2 Cabinet |
| 0x20 | P1 Cabinet |
| 0x40 | Cabinet Coin |
| 0x80 | Subwoofer |

# Bill of Materials

| Part | Company | Description | Purpose |
| ---- | ------- |---- ------- | ------- |
| KK 396 | Molex | Header | For arcade video input |
| 4N32 | Generic | Darlington Optocoupler | Isolation for strobe output |
| CY7C63413C-PVXC | Cypress Semiconductor | USB I/O Controller | Drives inputs and outputs |
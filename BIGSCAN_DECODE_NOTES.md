# BIGSCAN decode notes (from scan logs only, no car reads)

Each PID below was read once, at one moment, so no scale or unit can be confirmed yet. Byte counts come from the ISO-TP length byte. Raw value is big-endian.

| Module | PID | Data bytes | Raw (hex) | Raw (dec) | Note |
|---|---|---|---|---|---|
| 700 | 221004 | 1 | 00 | 0 | |
| 700 | 221010 | 4 | 10383803 | 272119811 | |
| 700 | 221040 | 2 | 0300 | 768 | |
| 700 | 22105B | 2 | 0300 | 768 | |
| 700 | 22105F | 2 | 0700 | 1792 | |
| 700 | 221066 | 2 | 0300 | 768 | |
| 700 | 221067 | 2 | 0100 | 256 | |
| 700 | 221081 | 2 | 0100 | 256 | |
| 700 | 221082 | 1 | 00 | 0 | |
| 700 | 221083 | 1 | 00 | 0 | |
| 700 | 221150 | 1 | 01 | 1 | |
| 700 | 2211A5 | 2 | 0000 | 0 | |
| 700 | 2211AE | 2 | 4855 | 18517 | |
| 700 | 222BFE | 2 | 0000 | 0 | |
| 701 | 220101 | multi-frame | 7091023620101400082|7092119103000000000|7092200000000000000| | - | long block, needs several samples |
| 701 | 220102 | multi-frame | 709100A62010223D400|70921096D9101000000 | - | long block, needs several samples |
| 701 | 221601 | 1 | 14 | 20 | |
| 701 | 221602 | 2 | 2D10 | 11536 | |
| 701 | 221603 | 1 | 0B | 11 | |
| 701 | 221604 | 2 | 4030 | 16432 | |
| 790 | 220100 | multi-frame | 7981023620100E00000|7982100000000000000|7982200000000000000| | - | long block, needs several samples |
| 790 | 220101 | multi-frame | 79810236201016000B0|7982100800000000000|7982200000000000000| | - | long block, needs several samples |

Not decoded: 750 221004/221005/222021/22F197 and 7B3 221004 came back 7F 22 11 (not supported), so they are rejections, not answers.
Reads answered in earlier batches (block 1B on 700, 700 22105x, 2215xx, 222800, 222828, 222B00) were not in the saved log files; they need a log re-pull to decode.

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

## Block 1B on 700 and 2228xx/222Bxx (two reads each, from logs)

Data bytes exclude the 62 and PID echo. 'Changed' = byte positions (0-based) that differ between the two reads taken about 2-3 minutes apart in one session. Nothing can be scaled from two near-identical reads.

| PID | Data bytes | Changed between reads | First 16 bytes (hex) |
|---|---|---|---|
| 221B8B | 108 | different length/frame order, unresolved | 016A02002FFF09001C130000FF310000 |
| 221B90 | 1 | fixed | 00 |
| 221B9B | 108 | different length/frame order, unresolved | 00000000000000000000000000000000 |
| 221B9C | 107 | fixed | 00000000000000000000000000000000 |
| 221B9D | 108 | different length/frame order, unresolved | 06A400000000000000000000093B0000 |
| 221B9E | 106 | different length/frame order, unresolved | 00000000000000000000000000000000 |
| 221BA7 | 106 | different length/frame order, unresolved | 00CE2500000000000000000000030100 |
| 221BAB | 4 | fixed | 021B0628 |
| 221BAD | 14 | [3] | 000003EAFECA00780C86008C0043 |
| 221BC6 | 8 | fixed | 011D0D7A0C5D0B28 |
| 221BC7 | 34 | fixed | 408388418187418085D8877A00000000 |
| 221BCE | 5 | fixed | 43623F3B00 |
| 221BD7 | 2 | fixed | 0006 |
| 221BDC | 107 | different length/frame order, unresolved | A2000000000634000D00000000000000 |
| 221BDD | 109 | fixed | 0EED06A7030F0001CB01450000005300 |
| 221BDE | 108 | different length/frame order, unresolved | 0008000B001D00000000050000000000 |
| 221BDF | 109 | fixed | 00000000007A00000000000000000000 |
| 221BE5 | 4 | fixed | 00B04444 |
| 221BE6 | 4 | fixed | 0017001F |
| 221BE9 | 8 | fixed | D38B0FFFBBFF9500 |
| 221BEA | 59 | [5] | 02FD005E0183031B001D3677134D544D |
| 221BED | 2 | fixed | 1F00 |
| 221BEF | 13 | fixed | 00000000000000000000000000 |
| 221BF0 | 64 | fixed | 423C000000000000020802AD00000000 |
| 221BF1 | 4 | fixed | 00E90C0C |
| 221BF3 | 96 | fixed | 00000000000000000000000000000000 |
| 221BF4 | 109 | fixed | 00000000000000000000000000000000 |
| 221BF5 | 18 | fixed | 07585A0CC50C5DA2A210481A24ED2477 |
| 221BF6 | 33 | fixed | 00000000000000000000000500271901 |
| 221BF7 | 20 | [15] | 00009863A25CA06405A70000000A8B11 |
| 221BF8 | 47 | fixed | 9B6557A40000FF00FF00FFAB5E935D8E |
| 221BF9 | 25 | fixed | 00FF00000000000000005C5E6D6B8300 |
| 221BFA | 18 | fixed | 04F80000000000000000000000000000 |
| 221BFB | 10 | fixed | 03D0FFC200AE0030120B |
| 221BFD | 20 | fixed | 0C801384FECDFECD7FFF00000B420B6B |
| 221BFE | 8 | fixed | 000000007FFF7FFF |
| 221BFF | 10 | fixed | 00000000000000750061 |
| 222800 | 32 | fixed | CA058000079000002300000000000000 |
| 222828 | 2 | fixed | 0100 |
| 222B00 | 32 | fixed | 00000000000000000000000000000000 |
| 222BFE | 2 | fixed | 0000 |

Findings: the 1B block returns long, mostly constant byte strings (up to 109 bytes), which looks like stored data or configuration, not live sensor values. Only 221BAD (byte 3), 221BEA (byte 5) and 221BF7 (byte 15) changed, so those three are the only candidates for live values. A few (221B8B, 221B9B, 221B9D, 221B9E, 221BA7, 221BDC, 221BDE) came back with different frame order between reads, so I could not compare them byte by byte. Meaning of any byte is unconfirmed.

## Decode pass 2: batches 8-10 (790 221220-2213FE, 791 220100-222000)
Source: scan log session 26FB63EC, car running (idle/warm), each PID read 2-4 times about 2 minutes apart. Raw hex only; nothing here is confirmed as a unit or scale.
- 790 (replies from 798): 28 PIDs in 221220-221293 return 3 data bytes `80 00 00` (e.g. 221220, 221260, 221268), with small variations: 221222/221229/22122x end `2C/9C/A8/C8/E8/F8` in the first byte, 221291 returns `1F C0 0`. 221224 and 22122x single-byte-style replies (`46 21 22 40 0`) are 2-byte. All 28 gave identical values on every read, so they look like fixed flags or status words. 221300 is a multi-frame all-zero block; 2213FE returns one byte `08`.
- 791 (replies from 799): 221001 `01 01`, 221002 `80 80`, 221003 `03`, 221005 `80 00`, 221006 `80 80`, 22100A `00 00`, 22100D `00`, 221016 `01`, 22101E `80 80`, 22101F `01`. Identical on every read, so fixed or idle-state values. 220100, 220101, 221000, 221007 and 222000 are multi-frame (mostly zero bytes, 221000 starts `FF FC 1C`, 221007 starts `7F 81 8F`).
- Only one PID changed: 791 22100C. Reads: `0A 6F` (t=722 s) then `0A 58` (t=834 s), i.e. 2671 then 2648 as a 16-bit number (23 apart). The scale and unit are NOT known; a slowly drifting 16-bit value fits a sensor or counter, but two samples cannot show which.
- Many `80 00` / `80 80` values look like the common "centered at 0x80" pattern (0x80 as zero or neutral). That is a pattern seen in other Toyota PIDs, not something confirmed here.

Not confirmed: any name, unit or scale for any PID in this file. To decode further I need repeated reads with the engine running while I change one thing at a time (idle, rev, drive), logging 791 22100C first.

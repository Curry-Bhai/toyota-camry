# BIGSCAN results (Dec 10 2026, engine running, VEEPEAK, session 9118BD91)

Only reads were sent (service 21). Raw replies come from the Pelican scan log, not the parameter values.
Speed: about 3 reads per second, one at a time. Some reads in each batch were dropped and had to be resent.
This is a small slice of BIGSCAN (service 21 probes and bitmask chains), not the full scan.

## Service 21 support per module (read of 21 00)

| Header | 21 00 reply | Meaning |
|---|---|---|
| 700, 701, 790, 791, 7B0, 7C0 | `7F 21 11` | service 21 not supported. Skip all service 21 reads here |
| 705, 724, 726, 741, 793, 7A2, 7A3 | NO DATA | no reply to 21 00 (module absent, asleep or not using service 21) |
| 750 ext 0F 2A 40 41 42 6D 79 7A 7C AD B8 C7 E9 | NO DATA | 21 00 not answered. 750/2A still answers 2116, 2130, so NO DATA on 21 00 does not prove the module is silent |
| 780 | answers | supports service 21 (airbag) |
| 7A1 | answers | supports service 21 |
| 7B3 | answers | supports service 21 |
| 7C4 | answers | supports service 21 |
| 7D0 | answers | supports service 21 |
| 7E0 | not logged | read was dropped or not logged, not tested |

## Supported-PID bitmasks (21 00, 20, 40 ... E0 chains)

Each reply is 4 bytes; bit 1 of the first byte is PID +1 of the block start.
- 780: 01 03 04 05 06 09 0A 0B 0C 0E | 21 22 23 25. Chain ends (2140 = 00000000).
- 7A1: 03-08 09 0A 0C 0E 0F 15 16 17 19 | 24 25 29 | 41 42 44-48 4A 57 5A 5D 5E 5F. 2160 = 00000000.
- 7B3: 03 04 05 06 07 | E1 E2.
- 7C4: 21 22 24 25 26 2B 2C 3C 3D | 41-44 4B 4C 53 55 | 61 7C 7E 7F 80 | 81-84 86 89 91 92 98 9A B3 | DA E1 E2.
- 7D0: 21 22 27 | 41 42 54 | 61-64 | E1 E2.
Caution: the 7A1 mask does not list 98, but 7A1 21 98 is in the fork as working, so a mask does not list everything.

## Reads that answered (this round)

- 780: 2101, 2103, 2106, 2109, 210A, 210B, 210C, 2123, 2125 (2103/2109/210C look like ASCII ID strings; 2123 is a long reply of zeros).
- 780 2100/2120/2140 (the masks above).
- 7A1: 2100, 2119, 2120, 2140, 215F (new, multi-frame), 2160.
- 7B3: 2100 and the 2120-21E0 masks.
- 7C4 and 7D0: all mask reads 2100-21E0.

## Rejected

- 780 210E, 2121, 2122: `7F 21 33` (security access denied). Do not retry.
- 700, 701, 790, 791, 7B0, 7C0: `7F 21 11` for every service 21 read.

## Mask predictions confirmed by live reads (scan log)

Every PID the masks listed for 7C4, 7D0 and 7B3 that was read answered: 7C4 212B 212C 2155 2161 217E 217F 2183 2189 219A 21B3 21E2; 7D0 2121 2122 2127 2141 2142 2154 2161 2163 2164 21E1 21E2; 7B3 2105 2106 2107 21E2. 24 of 24 predicted PIDs answered on first try. Pelican's parameter value was null for some of these even though the car replied, so the scan log is the source of truth. Values are not scaled yet. Reads missing from the log were dropped, not failed.

## Was: candidates the masks pointed to

- 7C4: 21 2B 2C 55 61 7E 7F 80 83 89 9A B3 E2
- 7D0: 21 22 27 41 42 54 61 63 64 E1 E2
- 7B3: 05 06 07 E2
- 7A1: none beyond 215F
- 780: 2121-2125 are partly security-locked

## Not done

Service 22 tiers (7,936 tier 1 + about 98,000 tier 2 reads) not started.

## Run 2 (Dec 10, session 3102646A): service 22, tier 1, 700 block 01, parallel test

- Answered: 220101, 220105, 220107 (all multi-frame, unscaled). Rejected `7F 22 31`: 220104, 220108-220117 and 220118-22015A (checked in the scan log).
- Parallel test: batches of 20, 40 and 80 reads all went out one at a time at about 0.3 s per read (about 3.3 a second), so sending more at once gave no speedup. No reads were dropped at 20, 40 or 80. The scan log lagged behind by tens of seconds at 40 and 80, so the replies had to be read from the log afterwards.
- Pelican's own polling (7DF mode 01, 700/701/7C4/750 reads) runs in between the scan reads.
- Remaining at this speed: about 7,400 tier 1 reads is about 37 minutes of car time, tier 2 is about 8 hours. Not yet run.

## Run 2 batch 1 (scan group BIGSCAN-b0001, 700 blocks 10-11, 15): 304 of 400 reads logged

- Answered (new): 221004, 221010 (multi-frame), 221040, 22105B, 22105F, 221066, 221067, 221081, 221082, 221083, 221150, 2211A5, 2211AE. Unscaled.
- Rejected `7F 22 31`: 291. No NO DATA.
- The other 96 reads of the batch (list in bigscan_batches/batch_0001_unread_tail.txt) were not reached because I switched the group off after about 100 seconds. They still need to be run.
- Cost per 400-read batch in chat: about 22,000 tokens (typing the ids, Pelican echoing them back, reading the log). Reading the log is cheap when the result is large enough to be saved to a file and filtered there.

## Run 2 batch 2 (group BIGSCAN-b0002: batch 1 tail + batch 2, 700 blocks 11, 15, 16)

- Batch 1 tail (2211C9-22152C) is now complete: 0 new answers.
- Answered (new, unscaled): 2215EC (multi-frame), 2215ED (multi-frame), 2215F9, 2215FD, 2215FE, 2215FF, 221601, 22160D, 22162D.
- The car was switched off partway through. Every read from 22165C onward returned NO DATA. That means the car was off, not that the PIDs are unsupported. The 113 reads are in bigscan_batches/batch_0002_redo_after_car_off.txt and must be run again.
- Group BIGSCAN-b0002 is disabled.

## Run 2 batch 3 (group BIGSCAN-b0003: 113 redo reads + batch 3, 700 blocks 16, 1B, 1F)

- All 513 reads logged (new session 6A4CBB1C). 477 rejected `7F 22 31`, 0 NO DATA. The redo reads 22165C-2216CC: all rejected.
- Block 1B is dense on the engine ECU (700). Answered (new, unscaled, most multi-frame), 37 PIDs: 221B8B 221B90 221B9B 221B9C 221B9D 221B9E 221BA7 221BAB 221BAD 221BC6 221BC7 221BCE 221BD7 221BDC 221BDD 221BDE 221BDF 221BE5 221BE6 221BE9 221BEA 221BED 221BEF 221BF0 221BF1 221BF3 221BF4 221BF5 221BF6 221BF7 221BF8 221BF9 221BFA 221BFB 221BFD 221BFE 221BFF.
- 221B9F and 221BA8 only looked answered: the log showed the tail frame of the previous PID, and they were rejected.
- 220103, 221002, 22107B, 221621, 221F2F, 221F5C also appear in the log but Pelican already polls them.
- Group BIGSCAN-b0003 is disabled.

## Run 2 batch 4 (700 blocks 1F, 28, 2B start)
- 367 of 400 logged: 364 rejected, 3 answered (new, unscaled): 222800 (multi-frame), 222828, 222B00 (multi-frame). The last 33 reads (222B1B-222B3B) did not appear in the log and are rerun in the next batch.

## Run 2 batch 5 (700 222B1B-222BFE, 701 220101-2201CE)
- 372 of 433 logged: 369 rejected, 3 answered (new, unscaled): 700 222BFE, 701 220101 (multi-frame), 701 220102 (multi-frame). 701 220192-2201CE (61 reads) were not logged and are rerun next.

## Run 2 batch 6 (701 220192-2201FF, 221601-2216FF; 790 220100-22016E; includes 61 redo from batch 5)
- 461 of 461 logged: 455 rejected, 6 answered (unscaled): 701 221601, 221602, 221603, 221604; 790 220100 and 220101 (790 replies from 798, multi-frame). The 61 batch-5 redo reads were all rejected.

## Run 2 batch 7 (790 22016F-22120B): STOPPED, car turned off
- 790 22016F-2201AD (63 reads) logged: all rejected, 0 answered. From 790 2201AE onward every read returned NO DATA (car off), so those 337 reads are not tested. Redo list: bigscan_batches/batch_0007_redo_after_car_off.txt. Batches 8 onward not started.

## Run 2 batch 7 rerun (790 22016F-22120B, all 400 from scratch, car on)
- 400 of 400 logged: 372 rejected, 28 answered (unscaled, replies from 798): 790 221000 (multi-frame), 221001-221007, 22100B, 22100E, 221011, 221013-221017, 221019, 22101A, 22101D, 221200 (multi-frame), 221203-22120A. 790 22016F-2201FF were all rejected. This replaces the partial batch 7 result above.

## Run 2 batch 8 (790 22120C-22139D)
- 400 of 400 logged: 367 rejected, 33 answered (unscaled, replies from 798): 221220, 221221, 221222, 221223, 221224, 221225, 221226, 221227, 221228, 221229, 22122A, 22122C, 22122E, 22122F, 221260, 221261, 221262, 221263, 221264, 221265, 221266, 221267, 221268, 221269, 22126A, 22126B, 22126D, 22126E, 221290, 221291, 221292, 221293, 221300 (221300 is multi-frame).

## Run 2 batch 9 (790 22139E-2213FE, 791 220100-22103B)
- 400 of 400 logged: 384 rejected, 16 answered (unscaled, replies from 799 for 791): 790 2213FE, 791 220100, 791 220101, 791 221000, 791 221001, 791 221002, 791 221003, 791 221005, 791 221006, 791 221007, 791 22100A, 791 22100C, 791 22100D, 791 221016, 791 22101E, 791 22101F. 791 220100, 220101, 221000 and 221007 are multi-frame.

## Run 2 batch 10 (791 22103C-2220CC)
- 400 of 400 logged: 399 rejected, 0 NO DATA, 1 answered (unscaled): 222000. Unlogged: none.
- Stopped here at the user's request ("Do the final batch and then stop"). Next batch is batch_0011.txt.

## Run 2 batch 11 (791 2220CD-2220FF, 7B0 220101-221095), new log session F4A0789D, car on
- 400 of 400 logged: 388 rejected `7F 22 31`, 0 NO DATA, 12 answered (unscaled): 7B0 220101, 7B0 220105, 7B0 221001, 7B0 221013, 7B0 221017, 7B0 221019, 7B0 22101B, 7B0 22101D, 7B0 22101F, 7B0 221028, 7B0 221030, 7B0 221031. 7B0 replies come from 7B8. 7B0 220101 is multi-frame; 7B0 220105 is multi-frame and its bytes decode as ASCII `8954106500` (reads like a Toyota part number; which module 7B0 is has not been confirmed).

## Batch 12 (7B0 221096-2210FF, 7B0 222800-2228FF, 7C0 220101-22012B; session F4A0789D)
400 of 400 logged, 396 rejected, 0 NO DATA, 4 answered: 7B0 222800 (multi-frame), 7B0 222802, 7C0 220101 (multi-frame), 7C0 220105 (multi-frame). 7B0 replies come from 7B8, 7C0 replies from 7C8. No meaning, unit or scale confirmed.

## Batch 13 (7C0 22012C-2210C7; session F4A0789D)
400 of 400 logged, 397 rejected, 0 NO DATA, 3 answered: 7C0 2210A1 (multi-frame), 2210A2 (multi-frame), 2210A5 (multi-frame). Replies come from 7C8. No meaning, unit or scale confirmed.

## Batch 14 (7C0 2210C8-22125E; session F4A0789D)
400 of 400 logged, 400 rejected, 0 NO DATA, 0 answered.

## Batch 15 (7C0 22125F-2214F1; session 0EB9492D, new session after the car restarted)
400 of 400 logged, 399 rejected, 0 NO DATA, 1 answered: 7C0 221401 (single frame, 7C8 05 62 14 01 60 00, 2 data bytes). No meaning, unit or scale confirmed.

## Batch 16 (7C0 2214F2-222088; session 0EB9492D)
- 400 of 400 logged, 399 rejected (7F22xx), 0 NO DATA, 1 answered.
- Answered: 7C0 222021 -> `7C8 05 62 20 21 00 00` (single frame, 2 data bytes: 00 00). Meaning not confirmed.

## Batch 17 (7C0 222089-222924; session 0EB9492D)
- 400 of 400 logged, 394 rejected (7F22xx), 0 NO DATA, 6 answered.
- Answered (raw, meaning not confirmed):
  - 7C0 222800 (multi-frame, length 0x23): `10 23 62 28 00 E8 00 00 / 21 00 FA 00 80 00 00 00 / 22.. 23.. 24.. 25..` (rest zeros in the log)
  - 7C0 222801 -> `07 62 28 01 FF 00 E0 00` (4 data bytes: FF 00 E0 00)
  - 7C0 222802 -> `07 62 28 02 FF 00 E0 00` (4 data bytes: FF 00 E0 00)
  - 7C0 222822 -> `07 62 28 22 00 00 20 00` (4 data bytes: 00 00 20 00)
  - 7C0 222900 (multi-frame, length 0x23): `10 23 62 29 00 80 00 C0 / 21 00 80 00 00 00 C0 00 / 22 C0 00 ...` (rest zeros)
  - 7C0 222921 -> `07 62 29 21 00 00 20 00` (4 data bytes: 00 00 20 00)

## Batch 18 (7C0 222925-222ABA; session 0EB9492D)
- 400 of 400 logged, 397 rejected (7F22xx), 0 NO DATA, 3 answered.
- Answered (raw, meaning not confirmed):
  - 7C0 222942 -> `07 62 29 42 0E 00 00 00` (4 data bytes: 0E 00 00 00)
  - 7C0 222952 -> `07 62 29 52 0A 00 60 00` (4 data bytes: 0A 00 60 00)
  - 7C0 222A00 (multi-frame, length 0x23): `10 23 62 2A 00 80 00 00 / 21 00 C0 00 00 00 00 00 / 22.. 23.. 24.. 25..` (rest zeros in the log)

## Batch 19 (7C0 222ABB-222AFF, then 700 220001-222303; session 0EB9492D)
- 400 of 400 logged, 393 rejected (7F22xx), 0 NO DATA, 7 answered (all 700; none from 7C0). Meaning not confirmed for any.
- Answered (data bytes after the `62 hi lo` header):
  - 700 221C01 (multi-frame, length 11): 8 data bytes: 00 25 01 2A 03 FE 03 0C
  - 700 221C02 (multi-frame, length 31): 28 data bytes: 00 FD 00 43 00 B1 00 43 00 20 00 43 00 F5 00 43 01 5A 00 43 01 06 00 43 01 13 00 43
  - 700 221C05 (multi-frame, length 15): 12 data bytes: 00 F8 00 7D 00 D4 00 68 00 D1 00 68
  - 700 221C0E (multi-frame, length 11): 8 data bytes: 04 E8 03 0C 00 00 00 00
  - 700 221C21 (multi-frame, length 11): 8 data bytes: 00 00 00 00 02 F3 03 0C
  - 700 222003 (single frame): 1 data byte(s): 0A
  - 700 222005 (single frame): 1 data byte(s): 00

## v2 list (reduced; bigscan_batches_v2/) - batch 20 (700 222903-222A43, 701 22100x-222B, 790 2211-221641, 791 2211-221641), session 941AED43
400/400 logged, 376 rejected, 0 NO DATA, 24 answered:
- 701: 221002 (`2C3C`... 1 data byte pair), 221011 (multi-frame), 221C20 (multi-frame), 221C42 (multi-frame), 221F01, 221F05, 221F11, 221F21, 221F41, 221F42, 222A01 (multi-frame)
- 790: 222001 (`C0`), 222002 (`80`)
- 791: 221201 (multi-frame), 221202, 221203, 221205, 22120E, 221211, 221220, 221221, 221227, 221241, 221242
Note: 791 block 12 answers 10 of 12 probes, so expand it fully (it is in the full-block list). No units or meanings confirmed.

## v4 list - batch 21 (700/701/790/791/7B0 hit-block reads), session D5E008DF
400/400 logged, 330 rejected, 0 NO DATA, 70 answered (17.5%; earlier batches were about 1.5%).
- 700: 220100, 220101, 220102, 220105, 221000, 221011, 221015, 22101B, 22101D, 22101F, 221F01, 221F05, 221F11, 221F21, 221F41, 221F42, 222000, 222801, 222802
- 701: 220100, 221000, 221010, 22101A, 221621, 222A00, 222B00
- 790: 220102, 220103, 22100A, 22100C, 22100D, 221010, 22101B, 22101E, 222000
- 791: 220102, 220103, 221004, 22100B, 22100E, 221014, 221015, 22101D, 221200, 221204, 221206, 221209, 22120A, 221222, 221223, 221224, 221225, 221226, 22122A, 22122C, 22122F, 221260, 221261, 221262, 221263, 221264, 221265, 221266, 221F01, 222001, 222800, 222801
- 7B0: 220100, 220102, 220103
Support bitmasks: reads of xx00 (e.g. 220100, 221000, 221200, 222000) return a 32-byte map of which PIDs in that block exist (MSB first, bit i = low byte i+1). Checked against all known hits in 11 blocks: no known hit lies outside its mask. Example 700 221000 lists 70 PIDs, 701 221000 lists 02, 10, 11, 1A.

## Batches 22-26 (v5 bitmask sweep, 2026-12-11/12)

Sweeps 1-4 read `22xx00` (the 32-byte support map) for blocks 00-FF on 700, 701, 790, 791, 7B0, 7C0: 1,496 reads, 0 NO DATA. Each module's maps decoded as multi-frame replies (3 header bytes then 32 map bytes, MSB first, bit i = PID low byte i+1).

Maps with at least one PID listed (PID counts): 700 01:5, 700 10:70, 700 11:4, 700 15:7, 700 16:6, 700 1A:2, 700 1B:38, 700 1C:27, 700 1F:52, 700 20:4, 700 23:3, 700 F1:2, 701 01:3, 701 10:4, 701 16:8, 701 1B:19, 701 1C:11, 701 1F:18, 701 23:3, 701 2A:1, 701 2B:1, 701 F1:2, 790 02:1, 790 20:2, 790 F1:1, 791 02:1, 791 12:64, 791 1F:3, 791 28:11, 791 F1:1, 7B0 01:4, 7B0 02:2, 7B0 10:35, 7B0 F1:2, 7B0 F3:1, 7C0 01:4, 7C0 02:4, 7C0 04:2, 7C0 05:4, 7C0 10:8, 7C0 11:2, 7C0 12:3, 7C0 14:2, 7C0 15:1, 7C0 20:4, 7C0 F1:2. Total 454 PIDs listed.

Maps also show blocks above 2B exist: 700 and 701 have blocks 1A/1B/1C/1F/23 and F1 (22F1xx: 81, 86); 7B0 has F1 and F3; 7C0 has F1. Blocks not listed returned rejects (7F 22) for their map read.

Batch 27 (mask-driven read of listed PIDs not yet read and not already named signals, 167 reads, session 95828349): 156 answered, 11 rejected, 0 NO DATA, 167/167 logged. Rejected: 701 222303, 7B0 22F301, 7C0 220201, 7C0 220202, 7C0 220203, 7C0 220402, 7C0 220403, 7C0 220501, 7C0 220502, 7C0 220503, 7C0 220504.

Caveat: the maps are the module's own list, so a PID listed but rejected is conditional (e.g. needs a session or a driving state); a PID not listed has never answered. Ids that were already named signals in the signalset (160) were skipped, not re-read. Units and meanings for the new PIDs are not confirmed.

## Decode of the 156 answered masked PIDs (2026-12-12, car running, read-only)
Only 2 polls per id, so "varies" means it changed between two reads; scales below are inferences unless marked confirmed.

**Confirmed by arithmetic (701 22 1F xx = copy of standard Mode 01 PID xx):**
04 load 0x3B->0x6A = 23.1->41.6% (A*100/255); 0C RPM 0x09C7->0x15CD = 625->1395 rpm (/4); 0D speed 0->29 km/h; 1F run time 134->189 s; 31 distance since codes cleared 14409->14410 km; 4E time since codes cleared 22281->22282 min; 0F intake air 0x46 = 30 C; 46 ambient 0x46 = 30 C; 1C OBD standard = 1; 30 warm-ups = 255 (0xFF, capped); 4D MIL-on time = 0. 65 = 0202 (not decoded). All of these share one decode: same formulas as the standard PIDs.

**Identification strings (22F181 = part number, ASCII):** 700 = 89663-06R30 (engine ECU), 701 = 89665-06A10, 7B0 = F1526-06370, 7C0 = 83800-XD211 / XP4213 / XP4312 (cluster-style part numbers, three entries). 22F186 on every module = 01 (active diagnostic session).

**Placeholder values (61 PIDs):** 790/791 reads of 2202xx, 2212xx, 2228xx return 0x8000 (looks like "not available", constant). 8 PIDs (700 221AFE, 2223FC/FD/FF; 701 22101A, 2223FC/FD) return 00. Not useful as signals.

**Likely 0.01 V voltages (unconfirmed):** 700 block 1C and 701 221C1A-1F/2B are lists of 16-bit values around 0x04C0-0x0629 (12.1-15.7 if x0.01) with a repeated 0x030D / 0x0309 (7.81 / 7.77) and 0x0043 tag. 700 221C0B changed 0x0565->0x0566 (13.81->13.82), while the known 12V reading 221002 was 13.69-13.72 V in the same minutes. Close but NOT matching, so unit and meaning are unconfirmed.

**Counter tables (unconfirmed):** 701 221BAE-221BE1 are 59-byte tables of 4-byte little-endian numbers (e.g. 0x000C87->0x000C88 in 221BB6), changing slowly: look like usage/histogram counters. 701 221BE1 (129 bytes) has changing bytes. Meaning unknown.

**Varying single values still undecoded:** 791 22120A 0x042C->0x137F (1068->4991), 701 221F0C-style mirrors handled above. 7B0 220210 and 701 221010 are short constant tables.

Not done: units/scales for 700 block 1C/1B, 701 1BB-series, 791 22120A. These need a logged drive with a known reference (speed, RPM, battery voltage) to correlate.

## 15-minute monitor of the 369 PIDs that have answered (2026-12-12, session 95828349, car driving)
Group BIGSCAN-monitor-15min (369 ids, turbo), run about 15 min, then disabled. 6,293 polled rows read from the log (t 452-1423 s). All 369 ids replied; about 16 reads each (min 1, max 18). Speed during the run: 70-115 km/h, RPM 1442-2526, load 14.5-99.6%, 12V (221002) 13.8-14.0 V.
Results: 88 of the 369 changed value, 281 never changed in any read.
Correlation against 701 22 1F 0D (speed), 1F0C (RPM), 1F04 (load) and 700 221002 (12V), on aligned reads:
- Confirmed as live signals (corr 1.0, same data): 701 221F0D speed, 221F0C RPM, 221F04 load, 700 221002 battery voltage.
- Supported: 701 221F11 (mirror of standard PID 11, throttle) tracks load, corr 0.83.
- Weak, NOT confirmed (corr 0.80-0.87, only 14-25 reads): 700 22107B u16@26 vs RPM 0.87; 701 221603 and 700 22160D vs speed +0.80/+0.82; 701 221627 vs speed -0.81. Too few points and too many fields tested, so these can be chance.
- No other field correlated above 0.8 with speed, RPM, load or voltage. The 1C-block values and 1B counter tables moved slowly and were not tied to any reference.
Caveats: scales for anything beyond the mirrors are still unconfirmed. Reads per PID are about 16, so correlation is rough.

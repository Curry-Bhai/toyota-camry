# BIGSCAN: what the hits have in common, and how to shrink the remaining list

Source: BIGSCAN_RESULTS.md, batches 1 to 19 (about 7,600 reads, 6 modules: 700, 701, 790, 791, 7B0, 7C0). All numbers are from the scan logs. Meanings of the hits are NOT confirmed.

## How the list was built (the method)
- Tier 1: whole blocks (256 reads each) chosen up front. Blocks `22 01`, `10`, `11`, `15`, `16`, `1B`, `1F`, `28`, `2B` on 700; `01`, `10`, `12`, `13`, `20`, `28` and others on the other modules.
- Tier 2 (everything still left, batches 19 to 263): a 12-read probe per block, low bytes `03 02 01 41 11 21 43 20 42 27 05 0E`. The idea was: if a probe answers, expand the block.
- Rejected reads all return `7F 22 31` (out of range); the module is alive.

## What the hits have in common
1. Hits sit in a few blocks only. Blocks with any hit: 01, 10, 11, 12, 13, 14, 15, 16, 1B, 1C, 1F, 20, 28, 29, 2A, 2B (30 module-blocks in total). Block 01 answers on all 6 modules (low byte 01 on every one; 00, 02, 03, 05, 07 on some); block 10 on 5 of 6 (not 701); block 28 on 3 (700: 00, 28; 7B0: 00, 02; 7C0: 00, 01, 02, 22).
2. Inside a block, hits cluster at low bytes. Low bytes by number of hit blocks containing them: 01 (14 of 30), 00 (13), 02 (8), 05 (8), 03 (6), 21 (5), 07, 04, FE (4 each).
3. Hits come in runs aligned to 16/32: 790 block 12 answers 03-0A, 20-2F, 60-6B, 90-93; 790 block 10 answers 00-07, 13-17. The same low bytes repeat across modules (7B0 and 790 both answer 2210 13, 17, 19, 1D; 790 and 791 both answer 2210 00-07 ish).
4. Probe check: the 12-read probe would have caught 20 of the 30 hit blocks. It misses blocks whose hits are `00` or `FE` (700 28 and 2B, 790 13, 791 20, 7C0 2A). Probe bytes 41 and 43 never hit; 11, 20 and 42 each hit once. Only 30 hit blocks in 6 modules, so these rates are rough.

## Where the list can come down
A. Module support test (about 20 reads): service 22 on 7C4 and 750/2A already answered `7F 22 11` (service not supported) in Pelican's own reads (22F197). Those two are 6,139 reads that cannot hit. Other modules (705, 724, 726, 741, 780, 793, 7A1, 7A2, 7A3, 7B3, 7D0, 7E0 and the other 12 extended addresses of 750) have never been sent a service 22 read. One read each would show `7F 22 11` or NO DATA (drop it) or `7F 22 31` / data (keep it). The 13 extended addresses of 750 are 39,897 reads and 7C4 is 3,069: up to 42,966 of 97,519 (44%), but only the 6,139 above are confirmed today.
B. Swap the probe bytes: drop 41, 43, 11, 20, 42, 27 (they gave 0 or 1 block each) and add 00 and FE. Probe becomes 03 02 01 21 05 0E + 00 FE = 8 reads per block instead of 12.
C. Order by block family: scan blocks 01, 10-16, 1B, 1C, 1F, 20, 28-2B on each live module first; the other blocks only get probes.
D. Seed from other modules: for a new module, read first the exact PIDs that hit on 790, 791, 7B0 and 7C0 (about 140 reads).

Not confirmed: whether modules not yet read support service 22 at all; whether hits exist outside the blocks above (no module has had a full scan beyond block 2B).

## Applied (2026-12-11)
Support test (1 read per untested module, session 941AED43): 7F 22 11 (service unsupported) from 7A1, 7B3, 7C4, 7D0 and 750/2A; 7F 22 10 from 780; NO DATA from 705, 724, 726, 741, 793, 7A2, 7A3, 7E0 and 750 addresses 0F, 40, 41, 42, 6D, 79, 7A, 7C, AD, B8, C7, E9. Dropped all of them (NO DATA = no reply; that it means "absent or silent to service 22" is inference). 750/2A answers service 21 reads, but those are not part of this list.
New list in `bigscan_batches_v2/` (batches 20 to 91, 28,622 reads, was 97,519): modules 700, 701, 790, 791, 7B0, 7C0 only; full blocks 01, 10-16, 1B, 1C, 1F, 20, 28-2B; other blocks probed at low bytes 00 01 02 03 05 0E 21 FE. Old `bigscan_batches/` unchanged.

## v3 reduction (offline, 2026-12-11, car off, nothing sent)
Evidence (batches 1-20, 6 modules): 36 module-blocks have hits. 63 blocks were only probed (<=12 reads): 8 had a hit (700 1C, 700 20, 701 10, 701 1C, 701 1F, 701 2A, 790 20, 791 12), 55 had none. Every hit block is between 01 and 2B. No block from 2C to FF has been read on any module, so "no hits above 2B" is NOT confirmed, only untested.
Runnable list (9,380 ids in the signalset) split into:
- A: 448 reads in blocks that already have a hit
- B: 1,301 probe reads in blocks 00-2B with no hit yet
- Sentinel: 1,272 probe reads (low bytes 01, 02, 05) in blocks 2C-FF on 700 and 790 only
- Held back: 6,359 reads in blocks 2C-FF on the other modules and the other low bytes. Run them only if the sentinel finds a hit above 2B; if it finds none, drop them.
v3 batches 21-28 (3,021 reads) are in `bigscan_batches_v3/`; held-back ids in `held_back_until_sentinel.txt`. Still not in the signalset: 18,842 ids (needs_new_ids.txt), which include the full expansion of live blocks like 791 12.

## v4 reduction (rule-based, car off, nothing sent)
Rules, each from the data above:
1. Only blocks that hit on at least one module (01, 10-16, 1B, 1C, 1F, 20, 28-2B) are read further. 55 probed blocks outside this set had 0 hits.
2. Priority 1 (632 reads): low bytes that hit on a sibling module in the same block (same block layout across modules: 7B0/790/791 share 2210, 2201, 2228).
3. Priority 2 (155): +/-3 around the module's own hits (hits come in aligned runs).
4. Priority 3 (330): 10 probe low bytes (00-07, 21, FE) in hit blocks the module has barely read.
5. Priority 4 (882): finish blocks whose hit density is 25% or more (791 12, 701 1F, ...).
6. Sentinel (636): 790 blocks 2C-FF, low bytes 01, 02, 05. If it finds nothing, blocks above 2B are dropped for good.
Total 2,635 reads in `bigscan_batches_v4/` (batches 21-27), down from 97,519. 1,442 of them were not in the signalset; they were added to `signalsets/v3/default.json` (115,588 ids now).

## Support bitmask (confirmed 2026-12-12)
A read of `22 xx 00` returns a 32-byte map of the PIDs in block xx that the module supports. Across all six live modules every known hit is inside its map, and 156 of 167 listed-but-unread PIDs answered when read (93%). This replaces pattern-based guessing: read `xx00` for the block, then read only the listed PIDs. Blocks 2C-FF are not empty: 1A, 1B, 1C, 1F, 23 and F1 have maps on 700/701; F1/F3 on 7B0; F1 on 7C0.

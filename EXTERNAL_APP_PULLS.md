# External app pulls

Source: a Car Scanner (ELM327 app) debug log from the user's 2023 Camry (VIN 4T1C11AK6PU098627), 5-6 Jan 2025, profile "Toyota OBD-II / EOBD ~2016 - present CAN + extra sensors", Bluetooth LE adapter "OBDBLE".
Only reads were sent. Nothing here is a write or control command.

## What the app sent

| Header | Extended addr | Command | Count in log | Meaning (fork id) |
|---|---|---|---|---|
| 7DF (broadcast) | none | Mode 01: 00 01 03 04 05 06 07 0C 0D 0E 0F 11 1F 20 21 31 40 45 5C 60 63 80 9D A0 | ~2,174 batches | standard OBD, engine answers from 7E8, transmission from 7E9 |
| 7DF | none | Mode 09 (VIN, ECU names) | once | VIN decodes to 4T1C11AK6PU098627 |
| 700 | none | 22: 107B 1074 2848 1043 105C 1017 1018 1019 102A 105E 1062 1046 106F 1071 1078 | once each | all already in fork (CAMRY_EOT, EOP, EOP_CONTROL_VALVE, EWP_TARGET_VSS, KNOCK_CORRECT_LEARNED_VALUE, INJ_VOL, INJECTOR_PORT, INJECTION, A_F_RATIO_LEARNED_IDLE_BANK_1, ECU_INTERNAL_T, EXHAUST_VVT_OCV_CONTROL_DUTY, COOLING_FAN_DUTY_RATIO, INTAKE/EXHAUST_VVT_TARGET_ANGLE_B1, IDLE_SAC_CYL_1) |
| 750 | 2A | 2130 | 2,159 | tire pressures (CAMRY_TIRE_P_FL...). Answered 2,097 times, NO DATA 54, UNABLE TO CONNECT 8 |
| 750 | 2A | 2116 | 10 | tire temperatures (CAMRY_TIRE_T_FL...). Answered 9, UNABLE TO CONNECT 1 |
| 750 | 2A | 2115 | 14 | second tire-pressure set. `7F 21 12` (serviceNotSupported) 12 times, UNABLE TO CONNECT 2. Never answers on this car |

No new PIDs: all 18 manual reads are already in the fork.

## How the 750 reads work (the part that matters)

The tire module is not a plain header. The app sets up the adapter like this before each read:

1. `ATSH750` request header 750
2. `ATCEA2A` CAN extended addressing, extended address byte 2A (request goes out as 750 [2A, length, 21, 30])
3. `ATTA2A` tester address 2A
4. `ATFCSH750`, `ATFCSD2A300000`, `ATFCSM1` custom flow control: when the module sends a multi-frame reply, the adapter answers with the flow-control frame `2A 30 00 00` so the module keeps sending
5. `ATCEA` and `ATFCSM0` afterwards to go back to normal

The reply comes from 758 with 2A as its first data byte. Example (2130, shortened): `758 2A 10 07 61 30 ...` first frame (7 bytes total), then `758 2A 21 ...` the rest. The 7-byte reply is multi-frame, so without the flow-control frame the module sends only the first frame and the read times out or returns partial data.

## What this means for the fork

- The three working 750 entries in `default.json` already carry the matching settings: `"eax": "2A"`, `"fcm1": true`, and for 2116/2130 `"tst": "2A"`, `"tmo": "96"`. That is the same setup Car Scanner uses, so they should keep working.
- The other 750/2A commands in the fork (about 3,300 candidates plus BIGSCAN) do NOT have `fcm1` or `tst`/`tmo`. Any of them that give a multi-frame reply will look like a failure when the PID is actually fine. A single-frame reply or a `7F` error still shows up correctly.
- Likely cause of the earlier "didn't work" results on 750 reads: failed or missing flow control, not a wrong PID. Not confirmed.
- Failures seen in the log itself, and their causes: `NO DATA` and `UNABLE TO CONNECT` on 2130 happened in short bursts mixed with thousands of good reads, which fits the car or adapter going to sleep, not the PID. `7F 21 12` on 2115 is a real answer from the car: that PID is not supported on this Camry.

## Not done yet (needs your OK)

Add `"fcm1": true`, `"tst": "<ext>"`, `"tmo": "96"` to the 750 extended-address candidates in `signalsets/v3/default.json`, then retest them. I have not changed `default.json` for this.

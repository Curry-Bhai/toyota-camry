# Duet finds

Commands and websites found by Claude Duet while searching for Toyota PID lists (Dec 2026). For information only: nothing here has been tested on the 2023 Camry, and Pelican does not read this file.

Compared against: OBDb/Toyota-Camry `signalsets/v3/default.json`, this fork's Main `signalsets/v3/default.json`, `Project/ALL_CANDIDATES_default.json`, `Project/BIGSCAN_update.txt` and `Project/NOT_WORKING.md`.

Source of the commands: 70 OBDb Toyota, Lexus and Scion signalsets (https://github.com/OBDb). OBDb data is CC BY-SA 4.0.

## Summary

- New: header and command not in OBDb Toyota-Camry, Main, ALL_CANDIDATES or BIGSCAN: 213
- Address already hit by BIGSCAN, but OBDb gives it a meaning you do not have: 75
- A PID you have, listed by OBDb under another header: 29
- Already in NOT_WORKING.md (listed so you can skip them): 50

51 of the new ones use header 6F1 (Supra and Land Cruiser, BMW-style addressing) and are unlikely to answer on a Camry.

## New: header and command not in OBDb Toyota-Camry, Main, ALL_CANDIDATES or BIGSCAN

| Header | Command | Signals | Models in OBDb | Count |
|---|---|---|---|---|
| 7D2 | 220102 | Key cycle | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 33 |
| 7D2 | 221040 | Transaxle oil temperature | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 33 |
| 7D2 | 221069 | Motor regenerative brake torque; Motor regenerative brake torque, requested; Motor regenerative break torque; Motor regenerative break torque, requested | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 33 |
| 7D2 | 22106E | Air conditioning power consumption; Climate power | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 33 |
| 7D2 | 2210A1 | Motor RPM; Motor torque | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 33 |
| 7D2 | 2210B2 | Inverter coolant temperature | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 33 |
| 7D2 | 221F42 | 12V battery voltage smoothed | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 33 |
| 7D2 | 221F5B | HV battery charge; State of charge | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 33 |
| 7D2 | 221F9A | HV battery current; HV battery voltage | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 33 |
| 7D2 | 221039 | Front/rear motor torque ratio | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 32 |
| 7D2 | 22107E | 12V battery voltage before system main relay | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 32 |
| 7D2 | 221F05 | Coolant temperature | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 32 |
| 7D2 | 221F49 | Accelerator pedal, position 1 | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 32 |
| 7D2 | 221F4A | Accelerator pedal, position 2 | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 32 |
| 7D2 | 2210B0 | Boost converter voltage after boosting; Boost converter voltage before boosting; Vh-voltage after boosting; Vl-voltage before boosting | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross | 31 |
| 7D2 | 2210A6 | Motor inverter, maximum temperature; Rear motor inverter, coolant temperature | Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 30 |
| 7D2 | 2210A8 | Generator inverter temperature; Generator inverter temperature after ignition on; Maximum generator inverter temperature | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 30 |
| 7D2 | 2210A4 | Generator inverter temperature | Lexus-ES-300h Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 29 |
| 7D2 | 22111C | DC-DC converter output current | Lexus-ES-300h Lexus-RX Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 29 |
| 7D2 | 22111D | DC-DC converter low side voltage | Lexus-ES-300h Lexus-RX Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 29 |
| 7D2 | 22111E | DC-DC converter high side voltage | Lexus-ES-300h Lexus-RX Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 29 |
| 7D2 | 221802 | Auxiliary battery current; Hybrid battery 1 fan | Lexus-ES-300h Lexus-RX Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 29 |
| 7D2 | 221814 | Hybrid battery temperature 1; Hybrid battery temperature 2; Hybrid battery temperature 3 | Lexus-ES-300h Lexus-RX Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 29 |
| 7D2 | 221829 | HV battery maximum temperature | Lexus-NX Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 29 |
| 7D2 | 22182A | HV battery minimum temperature | Lexus-NX Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 29 |
| 7D2 | 221112 | Inverter water pump duty | Lexus-ES-300h Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 28 |
| 7D2 | 22111F | DC-DC converter, target voltage before charging | Lexus-ES-300h Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 28 |
| 7D2 | 221609 | HV battery charge voltage | Lexus-NX Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 28 |
| 747 | 22182E | HV battery cell #01 voltage; HV battery cell #02 voltage; HV battery cell #03 voltage; HV battery cell #04 voltage; HV battery module 01 voltage; HV battery module 02 voltage | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 24 |
| 747 | 221814 | Battery temperature 01; Battery temperature 02; Battery temperature 03; Battery temperature 04 | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 22 |
| 747 | 221824 | Battery heater temperature | Lexus-ES-300h Lexus-NX Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 19 |
| 747 | 221819 | Hybrid battery block 1 average voltage; Hybrid battery block 2 average voltage; Hybrid battery block 3 average voltage; Hybrid battery block 4 average voltage | Lexus-NX Lexus-NX-350h Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Hybrid Toyota-GR-Corolla Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Tacoma Toyota-Venza Toyota-bZ4X | 17 |
| 747 | 221F9A | Hybrid battery current | Lexus-NX Lexus-NX-350h Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Hybrid Toyota-GR-Corolla Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Tacoma Toyota-Venza Toyota-bZ4X | 17 |
| 747 | 22106E | Air conditioning power consumption | Lexus-NX-350h Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Hybrid Toyota-GR-Corolla Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Tacoma Toyota-Venza Toyota-bZ4X | 16 |
| 747 | 221802 | Hybrid battery 1 fan; Hybrid battery fan | Lexus-NX-350h Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Hybrid Toyota-GR-Corolla Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Tacoma Toyota-Venza Toyota-bZ4X | 16 |
| 747 | 22180B | Hybrid battery intake air temperature; Hybrid battery intake air temperature 1; Hybrid battery intake air temperature 2 | Lexus-NX-350h Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Hybrid Toyota-GR-Corolla Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Tacoma Toyota-Venza Toyota-bZ4X | 16 |
| 747 | 221825 | Hybrid battery heater temperature 2 | Lexus-NX Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza Toyota-bZ4X | 13 |
| 7D2 | 221076 | Ready to drive | Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Grand-Highlander Toyota-Mirai Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris-Cross Toyota-bZ4X | 13 |
| 7D2 | 221FA6 | Distance counter; Odometer | Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Grand-Highlander Toyota-Mirai Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris-Cross Toyota-bZ4X | 13 |
| 7E2 | 2161 | MG1 revolution; MG1 temperature; MG1 temperature at ignition on; MG1 temperature max; Motor generator 1 temperature | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 13 |
| 7E2 | 2170 | Inverter MG1 temperature; Inverter MG1 temperature at ignition on; Inverter MG1 temperature max; Inverter temperature, MG1; MG1 gate status | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 13 |
| 7E2 | 2171 | Inverter MG2 temperature; Inverter MG2 temperature at ignition on; Inverter MG2 temperature max; Inverter temperature, MG2; MG2 gate status | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 13 |
| 7E2 | 2174 | Boost converter temperature at ignition on; Boost converter temperature max; Boost converter temperature, lower; Boost converter temperature, upper | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 13 |
| 7E2 | 2175 | A/C gate status; Air conditioning gate status; Inverter coolant pump speed; Inverter coolant temperature; Inverter water pump revolution; Prohibit DC/DC converter signal; Water pump running | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 13 |
| 7E2 | 217D | A/C electric power; Air conditioning consumption power, w; Air conditioning power consumption; Boost ratio; Converter carrier frequency, 9.55khz=0,9.13khz=1,8.71khz=2,8.29khz=3,7.87khz=4,7.45khz=5,4.8khz=6 | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 13 |
| 7E2 | 2187 | Battery temperature TB1; Battery temperature TB2; Battery temperature TB3; HV battery intake air temperature; HV battery temperature 1; HV battery temperature 2; HV battery temperature 3; High voltage battery intake air temperature | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 13 |
| 7E2 | 218E | Cooling fan 0; Cooling fan relay status; HV battery fan | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 13 |
| 7E2 | 2192 | Battery block number with, maximum voltage; Battery block number with, minimum voltage; Battery block with the maximum voltage; Battery block with the minimum voltage; Battery block, maximum voltage; Battery block, minimum voltage; HV battery DC inhibit counter; HV battery high-charge counter; HV ba | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 13 |
| 7E2 | 2195 | HV battery block 1 internal resistance; HV battery block 2 internal resistance; HV battery block 3 internal resistance; HV battery block 4 internal resistance; Internal resistance R01; Internal resistance R02; Internal resistance R03; Internal resistance R04 | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 13 |
| 7E2 | 2198 | Battery pack current; Delta SOC; HV battery charge power limit; HV battery current; HV battery discharge power limit; High voltage battery charge control, kw; High voltage battery discharge control, kw | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 13 |
| 7E2 | 219B | Cooling fan mode 1; Engine control module control mode, driving control mode=1,current sensor offset mode=2,external charge control mode=3,power supply end mode=4; HV battery fan mode; Short circuit wave highest value; Standby blower request status | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 13 |
| 747 | 221F5B | Hybrid battery SOC; State of charge, battery ECU | Lexus-NX Lexus-NX-350h Lexus-UX Toyota Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris-Cross Toyota-bZ4X | 12 |
| 7D2 | 221060 | Accelerator pedal position | Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Grand-Highlander Toyota-Mirai Toyota-Sienna-Hybrid Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris-Cross Toyota-bZ4X | 12 |
| 7D2 | 221061 | Shift position | Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Grand-Highlander Toyota-Mirai Toyota-Sienna-Hybrid Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris-Cross Toyota-bZ4X | 12 |
| 7E2 | 2167 | MG1 control mode, pwm=0,variable pwm=1,rectangular wave=2; MG1 torque; MG1 torque execution value | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 12 |
| 7E2 | 2178 | MG1 inverter fail; MG1 inverter shutdown; MG2 inverter fail; MG2 inverter shutdown | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 12 |
| 7E2 | 2179 | Converter fail; Converter shutdown; DC-DC converter target pulse duty; DC/DC converter, target pulse duty; Water pump run control duty | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 12 |
| 7E2 | 217C | MG1 carrier frequency; MG2 carrier frequency | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 12 |
| 7E2 | 218A | Power resource IB | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 12 |
| 745 | 221739 | HV battery charge (displayed); HV battery charge, displayed | Lexus-ES-300h Toyota Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius-Prime Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Venza-Hybrid Toyota-bZ4X | 11 |
| 7E2 | 21C2 | Engine control module code, raw count | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 11 |
| 7E2 | 21C3 | MG1 rpm; MG1 torque; MG2 rpm; MG2 torque; Motor generator 2 speed; Motor generator 2 torque; Regenerative brake torque; Regenerative brake torque requested | Lexus-RX Toyota Toyota-Aqua Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 9 |
| 7E2 | 21C4 | Driving pattern 1; Driving pattern 2; Driving pattern 3; Loading condition; MGR inverter temperature; MGR rpm; MGR temperature; MGR torque | Lexus-RX Toyota Toyota-Aqua Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 9 |
| 7E3 | 21CE | HV battery block 1 voltage; HV battery block 2 voltage; HV battery charge; HV battery current | Toyota Toyota-Aqua Toyota-Corolla Toyota-Crown Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 9 |
| 7E3 | 21CF | Auxiliary battery voltage; HV battery charge power limit; HV battery fan motor voltage; HV battery intake air temperature | Toyota Toyota-Aqua Toyota-Corolla Toyota-Crown Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 9 |
| 7E3 | 21D0 | HV battery DC inhibit time; HV battery block count; HV battery high charge time; HV battery low charge time | Toyota Toyota-Aqua Toyota-Corolla Toyota-Crown Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 9 |
| 7E2 | 21CE | Battery block 1 voltage; Battery block 2 voltage; Battery block 3 voltage; Battery block vol -V01; Battery block vol -V02; Battery block vol -V03; Battery pack, current value | Lexus-RX Toyota Toyota-Aqua Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 8 |
| 7E2 | 21CF | Temperature of battery 1; Temperature of battery 2; Temperature of battery 3; Temperature of battery 4 | Lexus-RX Toyota Toyota-Aqua Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 8 |
| 7E2 | 21D0 | Internal resistance 1; Internal resistance 2; Internal resistance 3; Internal resistance 4 | Lexus-RX Toyota Toyota-Aqua Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 8 |
| 7E0 | 221279 | Intake temperature sensor voltage; Main accelerator sensor | Lexus-GX Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 Toyota-Yaris-iA | 6 |
| 747 | 22F19A | Hybrid battery voltage | Lexus-UX Toyota Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v | 5 |
| 7D2 | 22F19A | Hybrid battery voltage | Lexus-UX Toyota Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v | 5 |
| 7E0 | 22101E | Trip counter | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 2210A3 | Fuel injection 1 pulse width | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 2210E5 | Odometer | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 2210E7 | Engine oil temperature | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 2210EC | Exhaust VVT retard angle right | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 2210ED | Exhaust VVT retard angle left | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221155 | Estimated distance to oil change | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 2211BE | Intake VVT cleaning self-recovery counter | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 2211BF | Exhaust VVT cleaning self-recovery counter | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221275 | Throttle motor voltage | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221276 | Sub throttle sensor | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221277 | Main throttle sensor | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221278 | Sub accelerator sensor | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221289 | Idle mass air flow | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 22128A | Idle mass air flow feedback correction | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 22128B | Idle speed control learning value | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 22128C | Idle A/C load correction | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 22128D | Electric load feedback value | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 22128E | Idle dirty throttle correction | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 22128F | Intake VVT advance, target angle right | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221290 | Intake VVT advance, target angle left | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221291 | Exhaust VVT retard, target angle right | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221292 | Exhaust VVT retard, target angle left | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221295 | Purge density learn value | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221298 | Transmission turbine speed | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221299 | Transmission lock-up | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 2212CE | Ambient temperature for sensor signal | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 2212D1 | Ambient temperature for control | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221352 | Split ratio of fuel injection 1 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221353 | Split ratio of fuel injection 2 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221354 | Split ratio of fuel injection 3 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221355 | Split ratio of fuel injection 4 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221357 | Direct fuel injection time 1 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221358 | Direct fuel injection time 2 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 221359 | Direct fuel injection time 3 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 22135A | Direct fuel injection time 4 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E1 | 221067 | Turbine speed | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E1 | 2211CB | Turbine revolution speed | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 22002F | Fuel level | Scion-FR-S Toyota Toyota-GR86 | 3 |
| 7E0 | 220307 | Low pressure fuel pump commanded duty cycle | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 220316 | Intake camshaft solenoid duty cycle | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 220317 | Exhaust camshaft solenoid duty cycle | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 220318 | Intake camshaft timing, actual | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 220319 | Exhaust camshaft timing, actual | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 220324 | High pressure fuel rail sensor voltage | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22035F | Rear O2 voltage | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 2203BA | Ambient air temperature sensor voltage | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 2203BD | Closed loop lambda correction | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 2203DC | High pressure fuel pressure desired | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 2203E8 | Octane adjust ratio | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 2203EC | Ignition correction, cylinder 1 | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22057D | Ambient temperature, alternate | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 220700 | Intake temperature fault | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 220914 | APP sensor 1 voltage | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 220915 | APP sensor 2 voltage | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 220917 | Throttle position 1 voltage | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 220918 | Throttle position 2 voltage | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22091A | Throttle control desired | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22093C | Throttle position actual | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22099B | A/C compressor, state | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 221166 | Evaporative purge | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22122F | Clutch pedal position | Toyota Toyota-GR86 Toyota-GT86 | 3 |
| 7E0 | 221233 | Brake pedal position | Toyota Toyota-GR86 Toyota-GT86 | 3 |
| 7E0 | 2216E8 | Generator field coil control duty | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 2216E9 | Generator output voltage | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 229800 | A/C compressor pressure sensor voltage | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 6F1 | 221700 | Odometer variant | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 224201 | Barometric pressure | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 224205 | Boost pressure | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22420C | Estimated range remaining; Estimated range remaining in comfort mode; Estimated range remaining in economy mode | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 224408 | Engine oil temperature | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22442C | Oil level | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22480C | Engine load, target | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 224A2D | Intake manifold pressure | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 224A2E | Rev limiter | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 224A49 | Ignition timing, cylinder 1 | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 224A4A | Ignition timing, cylinder 2 | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 224A4B | Engine load 2 | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 224A4C | Ignition timing, cylinder 3 | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 224A4D | Ignition timing, cylinder 4 | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 224AB0 | Boost pressure, set point | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 224AB1 | Vehicle speed | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22558E | Odometer, engine computer | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22558F | Engine operating hours | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 2256D7 | Fuel rail pressure | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22580F | Intake air temperature | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 225813 | Engine load | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 225822 | Engine oil temperature (engine computer) | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22582C | Lambda 2 | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22582F | Catalyst temperature | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22586F | Engine oil pressure | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 225889 | Lambda | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 2258BA | Crank torque | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 2259FA | Ignition angle | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22D031 | Current gear | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22D107 | Vehicle speed | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22D10D | Odometer #1; Odometer #2 | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22D111 | Current electric range; Current fuel range; Maximum electric range; Maximum fuel range | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22D112 | Ambient air temperature | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22D240 | Vehicle speed, instrument cluster | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DA12 | Transmission fluid temperature | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DA1F | Kickdown | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DA22 | Torque converter lockup | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DA23 | Odometer | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DA25 | Engine oil temperature | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DA28 | Brake switch | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DA2A | Torque converter speed; Transmission output shaft speed | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DA2E | Gear | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DA37 | Time in d; Time in m; Time in s | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DB32 | Front axle, actual torque; Front axle, set point torque | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DBE4 | Front left wheel speed; Front right wheel speed; Rear left wheel speed; Rear right wheel speed | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DC98 | Front left tire pressure; Front left tire pressure, set point; Front left tire sensor position; Front left tire temperature | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DC99 | Front right tire pressure; Front right tire pressure, set point; Front right tire sensor position; Front right tire temperature | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DC9A | Rear left tire pressure; Rear left tire pressure, set point; Rear left tire sensor position; Rear left tire temperature | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DC9B | Rear right tire pressure; Rear right tire pressure, set point; Rear right tire sensor position; Rear right tire temperature | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DCDD | Driver door open; Passenger door open; Rear driver door open; Rear passenger door open | Toyota-GR-Supra Toyota-Supra | 2 |
| 6F1 | 22DFE7 | Distance since last oil change; Variable geometry turbocharger calibration angle | Toyota-GR-Supra Toyota-Supra | 2 |
| 745 | 22106E | Climate power, charging control | Toyota Toyota-bZ4X | 2 |
| 745 | 2210D1 | Control system mode | Toyota Toyota-bZ4X | 2 |
| 745 | 2210D4 | Battery charging power | Toyota Toyota-bZ4X | 2 |
| 745 | 221619 | AC current limit; AC target power; Charger operation status | Toyota Toyota-bZ4X | 2 |
| 745 | 22161C | Charger supply voltage type | Toyota Toyota-bZ4X | 2 |
| 745 | 22161D | Charger input power | Toyota Toyota-bZ4X | 2 |
| 745 | 22161E | Charger output power; Charger output power, target | Toyota Toyota-bZ4X | 2 |
| 745 | 221625 | Charging lid open | Toyota Toyota-bZ4X | 2 |
| 745 | 221665 | AC usable power | Toyota Toyota-bZ4X | 2 |
| 745 | 221666 | DC high level communication state | Toyota Toyota-bZ4X | 2 |
| 745 | 221667 | Charge stop request code | Toyota Toyota-bZ4X | 2 |
| 745 | 221669 | Plug-in switch status | Toyota Toyota-bZ4X | 2 |
| 745 | 22166A | DC charger maximum power | Toyota Toyota-bZ4X | 2 |
| 745 | 22166B | DC charger present voltage | Toyota Toyota-bZ4X | 2 |
| 745 | 22166C | DC charger present current | Toyota Toyota-bZ4X | 2 |
| 745 | 22166D | Target charging current | Toyota Toyota-bZ4X | 2 |
| 745 | 221679 | DC charger maximum current | Toyota Toyota-bZ4X | 2 |
| 745 | 221681 | DC charger maximum voltage | Toyota Toyota-bZ4X | 2 |
| 745 | 221684 | AC charging operation status | Toyota Toyota-bZ4X | 2 |
| 745 | 221688 | Last charge outcome code | Toyota Toyota-bZ4X | 2 |
| 745 | 221692 | Cabin mode active while parked | Toyota Toyota-bZ4X | 2 |
| 745 | 2216A1 | Minimum permission power | Toyota Toyota-bZ4X | 2 |
| 745 | 221738 | State of charge, charging control | Toyota Toyota-bZ4X | 2 |
| 747 | 221D3E | Full charge capacity 1; Full charge capacity 2; Full charge capacity 3; Full charge capacity 4 | Toyota Toyota-bZ4X | 2 |

## Address already hit by BIGSCAN, but OBDb gives it a meaning you do not have

| Header | Command | Signals | Models in OBDb | Count |
|---|---|---|---|---|
| 7E0 | 21CD | ICE, actual torque | Lexus-CT-200h Lexus-GX Lexus-IS Lexus-UX Toyota Toyota-4Runner Toyota-Aqua Toyota-Camry-Hybrid Toyota-Corolla Toyota-FJ-Cruiser Toyota-Hilux Toyota-Land-Cruiser Toyota-Prius Toyota-Prius-v Toyota-RAV4 Toyota-Sequoia Toyota-Sienna Toyota-Tacoma Toyota-Tundra Toyota-Yaris | 20 |
| 700 | 221F7A | Diesel particulate filter differential pressure | Lexus-IS Lexus-RC Lexus-UX Toyota Toyota-Fortuner Toyota-Hilux Toyota-Yaris-Cross | 7 |
| 7E0 | 2138 | Diesel particulate filter accumulation level | Lexus-IS Lexus-RC Toyota Toyota-Fortuner Toyota-Hiace Toyota-Hilux | 6 |
| 700 | 22119B | Diesel particulate and nitrogen oxide reduction regeneration status | Lexus-IS Lexus-RC Toyota Toyota-Fortuner Toyota-Hilux | 5 |
| 701 | 22162A | Transmission belt clamping force sensor | Lexus-IS Toyota Toyota-Corolla Toyota-Matrix | 4 |
| 7A2 | 220023 | Fuel rail pressure | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210A1 | Mass airflow sensor voltage | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210A4 | Fuel injector #2 pulse width | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210A5 | Odometer | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210AB | Radiator fan control | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210AE | Canister purge control valve duty cycle | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210B1 | Exhaust gas recirculation steps | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210B2 | Alternator duty | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210B3 | Fuel pump duty | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210B4 | Intake VVT advance angle right | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210B5 | Intake VVT advance angle left | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210B6 | Oil control valve duty right | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210B7 | Oil control valve duty left | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210BE | A/F sensor #1 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210DE | Throttle motor duty | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210E3 | Cruise speed, set | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210E5 | Odometer | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210E6 | Fuel tank air pressure | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210E8 | Oil supply value, duty right | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210E9 | Oil supply value, duty left | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210EE | Exhaust OCV duty right | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2210EF | Exhaust OCV duty left | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 22110B | Roughness monitor #1 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 22110C | Roughness monitor #2 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 22110D | Roughness monitor #3 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 22110E | Roughness monitor #4 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 221118 | Target intake manifold pressure | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 22111B | Exhaust gas recirculation target valve opening angle | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 22111C | Exhaust gas recirculation valve opening angle | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 22111F | Inlet air temperature, after air filter | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 221121 | Target engine speed | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 22112C | Interior heater | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 22114B | Estimated catalyst temperature | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 2211D0 | Knocking signal | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 22122F | Clutch switch | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 221230 | Stop light switch | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 221231 | Cruise control set/coast switch | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 221232 | Cruise control resume/accelerate switch | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 221233 | Brake switch | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 221234 | Cruise control main toggle switch | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 22124A | Cruise control cancel switch | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 22124C | Oil level switch | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 221251 | Sub fuel pump relay switch | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 22129C | Engine starting time | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 221314 | Cylinder monitor #1 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 221315 | Cylinder monitor #2 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 221316 | Cylinder monitor #3 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 221317 | Cylinder monitor #4 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 221321 | Battery terminal voltage | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 221322 | Battery charge/discharge current | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 221323 | Estimated battery temperature | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 221324 | Remaining battery capacity | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 22307A | Inlet air temperature | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A3 | 2210C8 | Lock up duty ratio | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A3 | 2210CB | Turbine speed | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7E0 | 220005 | Coolant temperature | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 7A2 | 220005 | Coolant temperature | Scion-FR-S Toyota Toyota-GR86 | 3 |
| 7A2 | 2210A6 | Accelerator pedal position | Scion-FR-S Toyota Toyota-GR86 | 3 |
| 7A2 | 221135 | 12V battery current | Scion-FR-S Toyota Toyota-GR86 | 3 |
| 7A2 | 221136 | 12V battery temperature | Scion-FR-S Toyota Toyota-GR86 | 3 |
| 7A2 | 221155 | Estimated distance to oil change | Scion-FR-S Toyota Toyota-GR86 | 3 |
| 7A2 | 2212ED | Mass air flow, average | Scion-FR-S Toyota Toyota-GR86 | 3 |
| 7A3 | 2210D2 | Transmission fluid temperature | Toyota Toyota-GR86 Toyota-GT86 | 3 |
| 7B0 | 221024 | Front right wheel speed | Scion-FR-S Toyota Toyota-GR86 | 3 |
| 7B0 | 221025 | Front left wheel speed | Scion-FR-S Toyota Toyota-GR86 | 3 |
| 7B0 | 221026 | Rear right wheel speed | Scion-FR-S Toyota Toyota-GR86 | 3 |
| 7B0 | 221029 | Steering wheel angle | Scion-FR-S Toyota Toyota-GR86 | 3 |
| 7E0 | 220202 | Number of DTCs | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 220301 | Manifold absolute pressure sensor voltage | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 793 | 22D901 | Distance from bumper to target | Toyota Toyota-Yaris-iA | 2 |

## A PID you have, listed by OBDb under another header

| Header | Command | Signals | Models in OBDb | Count |
|---|---|---|---|---|
| 7D2 | 221F46 | Ambient temperature | Lexus-ES-300h Lexus-IS Lexus-NX Lexus-NX-350h Lexus-RC Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 34 |
| 7D2 | 220103 | Odometer unit; Odometer, in the cluster's unit | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 33 |
| 7D2 | 221075 | Front left wheel speed; Front right wheel speed; Rear left wheel speed; Rear right wheel speed | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 33 |
| 7D2 | 2215EE | 12V battery voltage | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 33 |
| 7D2 | 2215F7 | 12V battery current | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 33 |
| 7D2 | 2215F8 | 12V battery temperature | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 33 |
| 7D2 | 221F0D | Vehicle speed | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 33 |
| 7D2 | 22106C | HV battery charge (max); HV battery charge (min); HV battery charge, max; HV battery charge, maximum; HV battery charge, min; HV battery charge, minimum | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 32 |
| 7D2 | 2210A2 | Rear motor speed; Rear motor torque; Rear motor torque, requested | Lexus-ES-300h Lexus-IS Lexus-NX Lexus-NX-350h Lexus-RC Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 32 |
| 7D2 | 221002 | Aux battery voltage; Auxiliary battery voltage | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross | 31 |
| 7D2 | 22106A | Rear motor regenerative brake torque; Rear motor regenerative brake torque, requested; Rear motor regenerative break torque; Rear motor regenerative break torque, requested | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 31 |
| 7D2 | 2210A5 | Maximum motor inverter temperature; Motor inverter temperature; Motor inverter temperature after ignition on | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross | 31 |
| 7D2 | 2210A7 | Boosting converter temperature, lower; Boosting converter temperature, upper | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Crown Toyota-Grand-Highlander Toyota-Grand-Highlander-Hybrid Toyota-Highlander Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Sequoia Toyota-Sienna Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 31 |
| 747 | 220103 | Odometer unit; Odometer, in the cluster's unit | Lexus-ES-300h Lexus-NX Lexus-NX-350h Lexus-UX Toyota Toyota-Avalon-Hybrid Toyota-C-HR Toyota-Camry-Hybrid Toyota-Corolla Toyota-Corolla-Cross Toyota-Corolla-Hybrid Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Mirai Toyota-Prius Toyota-Prius-Prime Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-RAV4-Prime Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris Toyota-Yaris-Cross Toyota-bZ4X | 24 |
| 7D2 | 2215E5 | 12V battery full charge capacity | Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Grand-Highlander Toyota-Mirai Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris-Cross Toyota-bZ4X | 13 |
| 7D2 | 2215E8 | 12V battery charge, total; 12V battery discharge, total; Ready-on time, total | Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Grand-Highlander Toyota-Mirai Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris-Cross Toyota-bZ4X | 13 |
| 7E2 | 2162 | MG2 revolution; MG2 temperature; MG2 temperature at ignition on; MG2 temperature max; Motor generator 2 temperature | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 13 |
| 7E2 | 2181 | Battery block 1 voltage; Battery block 2 voltage; Battery block 3 voltage; Battery block 4 voltage; HV battery block 1 voltage; HV battery block 2 voltage; HV battery block 3 voltage; HV battery block 4 voltage | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 13 |
| 7E2 | 2101 | Ambient temperature; Calculated load; Calculated load_7e2; Intake air temperature; Intake air temperature_7e2; Manifold air pressure; Manifold air pressure_7e2 | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 12 |
| 7E2 | 2121 | Cruise control; Cruise control remembered vehicle speed; Cruise control set speed; Cruise control vehicle speed; Cruise operation status | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 12 |
| 7E2 | 2141 | Shift sensor main; Shift sensor select main; Shift sensor select sub; Shift sensor sub | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 12 |
| 7E2 | 2168 | MG2 control mode, pwm=0,variable pwm=1,rectangular wave=2; MG2 torque; MG2 torque execution value | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 12 |
| 7E2 | 21E1 | Number of current DTCs; Number of current code; Number of history DTCs; Number of history code | Lexus-CT-200h Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius-v Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 12 |
| 7E2 | 21C1 | Destination code; Engine code, P410, raw count; Model code, raw count; Model code_7e2, raw count | Lexus-ES-300h Toyota Toyota-Aqua Toyota-Avalon-Hybrid Toyota-Camry-Hybrid Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 10 |
| 7E2 | 21D3 | Cruise control active; Cruise control set speed; Cruise control throttle opening; Shift in drive | Toyota Toyota-Aqua Toyota-Corolla Toyota-Land-Cruiser Toyota-Land-Cruiser-Hybrid Toyota-Prius Toyota-RAV4-Hybrid Toyota-Venza-Hybrid | 8 |
| 7D2 | 221004 | Drive mode | Lexus-NX Lexus-UX Toyota Toyota-Yaris-Cross Toyota-bZ4X | 5 |
| 7D2 | 221087 | All-wheel drive mode | Toyota Toyota-bZ4X | 2 |
| 812A | 2115 | Tire pressure, sensor 1; Tire pressure, sensor 2; Tire pressure, sensor 3; Tire pressure, sensor 4 | Toyota Toyota-4Runner | 2 |
| 812A | 2116 | Tire temperature, sensor 1; Tire temperature, sensor 2; Tire temperature, sensor 3; Tire temperature, sensor 4 | Toyota Toyota-4Runner | 2 |

## Already in NOT_WORKING.md (listed so you can skip them)

| Header | Command | Signals | Models in OBDb | Count |
|---|---|---|---|---|
| 7B0 | 22104C | Brake pedal stroke | Lexus-GX Lexus-IS Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Aygo Toyota-Grand-Highlander Toyota-Mirai Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Veloz Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris-Cross Toyota-bZ4X | 17 |
| 7B0 | 221045 | Parking brake actuator status | Lexus-GX Lexus-IS Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Aygo Toyota-Grand-Highlander Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Veloz Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris-Cross Toyota-bZ4X | 16 |
| 7C4 | 221001 | Cabin temperature | Lexus-ES Lexus-ES-300h Lexus-GX Lexus-IS Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Grand-Highlander Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris-Cross Toyota-bZ4X | 16 |
| 7C4 | 221002 | Ambient temperature, climate | Lexus-ES Lexus-ES-300h Lexus-GX Lexus-IS Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Grand-Highlander Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris-Cross Toyota-bZ4X | 16 |
| 7C4 | 221036 | Climate set point code | Lexus-ES Lexus-ES-300h Lexus-GX Lexus-IS Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Grand-Highlander Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris-Cross Toyota-bZ4X | 16 |
| 7C4 | 222801 | Blower level | Lexus-ES Lexus-ES-300h Lexus-GX Lexus-IS Lexus-NX Lexus-NX-350h Lexus-RX Lexus-UX Toyota Toyota-Grand-Highlander Toyota-Sienna-Hybrid Toyota-Tundra Toyota-Venza Toyota-Venza-Hybrid Toyota-Yaris-Cross Toyota-bZ4X | 16 |
| 746 | 221032 | Steering wheel angle, v2 | Scion-FR-S Toyota Toyota-GR86 Toyota-GT86 | 4 |
| 753 | 221022 | Front left tire pressure; Front right tire pressure; Rear left tire pressure; Rear right tire pressure | Scion-FR-S Toyota Toyota-GR86 | 3 |
| 753 | 221028 | Tire 1 id; Tire 2 id; Tire 3 id; Tire 4 id | Scion-FR-S Toyota Toyota-GR86 | 3 |
| 7B0 | 221027 | Rear left wheel speed | Scion-FR-S Toyota Toyota-GR86 | 3 |
| 7C4 | 221086 | Electric heater power count | Lexus-IS Toyota Toyota-bZ4X | 3 |
| 7E0 | 22032B | Accelerator pedal position | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 220393 | A/C compressor pressure | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 220415 | Engine oil pressure | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 221310 | Engine oil temperature | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 221E1F | Gear, engaged | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22DD01 | Odometer | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F404 | Engine load | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F406 | Fuel trim, short term | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F407 | Fuel trim, long term | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F40B | Manifold pressure | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F40C | Engine speed | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F40D | Vehicle speed | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F40F | Intake temperature, alternate | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F41F | Engine run time | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F421 | Distance with MIL | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F42F | Fuel level | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F430 | Warm-ups since DTC clear | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F431 | Distance since DTC clear | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F43C | Catalyst temperature | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F443 | Engine load, actual | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F462 | Actual engine percent torque | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F463 | Engine reference torque | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E0 | 22F4A6 | Vehicle odometer | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 7E1 | 221E1C | Transmission temperature | Lexus-GX Toyota Toyota-Yaris-iA | 3 |
| 720 | 222A05 | Tire pressure, wheel 1 | Toyota Toyota-Yaris-iA | 2 |
| 720 | 222A06 | Tire pressure, wheel 2 | Toyota Toyota-Yaris-iA | 2 |
| 720 | 222A07 | Tire pressure, wheel 3 | Toyota Toyota-Yaris-iA | 2 |
| 720 | 222A08 | Tire pressure, wheel 4 | Toyota Toyota-Yaris-iA | 2 |
| 720 | 2261B1 | Fuel level | Toyota Toyota-Yaris-iA | 2 |
| 720 | 22DD01 | Odometer, instrument cluster | Toyota Toyota-Yaris-iA | 2 |
| 760 | 222B00 | Parking brake | Toyota Toyota-Yaris-iA | 2 |
| 760 | 222B06 | Front right wheel speed | Toyota Toyota-Yaris-iA | 2 |
| 760 | 222B07 | Front left wheel speed | Toyota Toyota-Yaris-iA | 2 |
| 760 | 222B08 | Rear right wheel speed | Toyota Toyota-Yaris-iA | 2 |
| 760 | 222B09 | Rear left wheel speed | Toyota Toyota-Yaris-iA | 2 |
| 760 | 222B0C | Lateral angle, raw count | Toyota Toyota-Yaris-iA | 2 |
| 760 | 222B0D | Brake hydraulic pressure, raw count | Toyota Toyota-Yaris-iA | 2 |
| 760 | 222B11 | Lateral acceleration, raw count | Toyota Toyota-Yaris-iA | 2 |
| 760 | 22DD01 | Odometer, stability control module | Toyota Toyota-Yaris-iA | 2 |

## Other sources with PIDs

- parhipov/OBDScanner `core/data/cars/toyota.json`: 7E3 21CE, 21CF, 21D0 (Prius HV battery), not in OBDb.
- Forums checked (tacomaworld, torque-bhp, camryforums, newhilux, priuschat) only repeat 7E0 21D9, 2182, 2185 and 701 221627/221628, which Main already has.

## Websites

| Link | Language | What it shares | Compared with this repo | Read? |
|---|---|---|---|---|
| https://github.com/OBDb/Toyota-Camry | English | Toyota Camry (all gens) | Baseline (what you have) | Yes, downloaded |
| https://github.com/OBDb/Toyota | English | Toyota make-wide (shared by all Toyota models) | 162 NEW + 75 meaning-new for addresses you scanned; new headers 745, 747, 7D2, 7E2, 7E3 | Yes, compared |
| https://github.com/OBDb/Toyota-Camry-Hybrid | English | Camry Hybrid | 56 NEW + 22 new-header (mostly hybrid ECUs 7D2, 7E2, 747) | Yes, compared \| |
| https://github.com/OBDb/Toyota-RAV4 | English | RAV4 2019+ (same A25A engine family) | 208 already in your set, 1 meaning-new | Yes, compared \| |
| https://github.com/OBDb/Toyota-Corolla | English | Corolla | 64 NEW + 23 new-header | Yes, compared \| |
| https://github.com/OBDb/Toyota-Highlander | English | Highlander | 28 NEW (7D2) + 13 new-header | Yes, compared \| |
| https://github.com/OBDb/Lexus-ES | English | Lexus ES (Camry platform) | 130 already have; 4 in your NOT_WORKING | Yes, compared \| |
| https://github.com/OBDb/Lexus-ES-300h | English | Lexus ES 300h (Camry Hybrid platform) | 46 NEW + 22 new-header | Yes, compared \| |
| https://github.com/OBDb/Toyota-Avalon | English | Avalon (Camry platform) | All 152 already in your set | Yes, compared \| |
| https://github.com/OBDb/Toyota-Sienna | English | Sienna | 28 NEW + 13 new-header + 1 meaning-new | Yes, compared \| |
| https://github.com/OBDb/Toyota-Venza | English | Venza | 42 NEW + 16 new-header | Yes, compared \| |
| https://github.com/OBDb/Toyota-Tacoma | English | Tacoma | 5 NEW (747) | Yes, compared \| |
| https://github.com/OBDb/Toyota-Tundra | English | Tundra | 30 NEW + 15 new-header | Yes, compared \| |
| https://github.com/OBDb/Toyota-Prius | English | Prius | 57 NEW + 17 new-header | Yes, compared \| |
| https://github.com/OBDb/Toyota-Crown | English | Crown | 31 NEW + 13 new-header | Yes, compared \| |
| https://github.com/OBDb/Toyota-C-HR | English | C-HR | 37 NEW + 14 new-header | Yes, compared \| |
| https://github.com/OBDb/Toyota-Grand-Highlander | English | Grand Highlander | 32 NEW + 15 new-header | Yes, compared \| |
| https://github.com/OBDb/Lexus-UX | English | Lexus UX | 44 NEW + 17 new-header + 2 meaning-new | Yes, compared \| |
| https://github.com/chintito4ever/vehiclehub-wican-profiles | English | Toyota Camry 2020 XSE (gas) WiCAN profile | Nothing new: 7C4 2122 and 701 221627 already have | Yes, read file |
| https://github.com/parhipov/OBDScanner | English/Russian | Toyota/Lexus family file (toyota.json) with ECU names in Russian and English | 7E3 21CE/21CF/21D0 NEW (Prius HV battery, not Camry gas); 7E0 2138/213D meaning new (diesel); rest already have | Yes, read file |
| https://github.com/allhusen/glitchshift | English | ATF temp PID observations by model, incl. Camry 2018-2024 (701 221627) | Already have 701 221627 | Yes \| |
| https://github.com/proatwork/toyota-1kd-ftv-obd2-pids | English | Prado J150 1KD-FTV/A750F, every value the ECUs expose | to check | No \| |
| https://github.com/gerdbremer/Prius-gen2-torque-PIDs | English | Prius NHW20 | to check | No \| |
| https://github.com/kutasg/Prius-gen1-torque-PIDs | English | Prius NHW11 | to check | No \| |
| https://github.com/Siogun0/CarScannerToTorquePro | Russian/English | Converter from Car Scanner CSP to Torque csv | n/a | No |
| https://www.tacomaworld.com/threads/transmission-fluid-temperature-pids-for-torque-pro-and-now-apple.513531/ | English | Tacoma ATF temp PIDs; page 10 lists 221627 and 221628 on header 701 | 701 221627/221628 already have | Yes, page 10 \| |
| https://www.priuschat.com/goto/post?id=2872762 | English | 2018 Camry LE Hybrid PIDs request; Lexus ES300h PID zip attached | Not checked (zip not readable) | Yes |
| https://www.priuschat.com/goto/post?id=2775394 | English | PIDs for 2018 Camry LE Hybrid; points to Hybrid Assistant | none posted | Yes |
| https://priuschat.com/goto/post?id=2966524 | English | Complete List of Toyota OBD2 Parameter IDs (Gen3 Prius) | none | Yes |
| https://www.toyotanation.com/threads/torque-pro-custom-pids.1645034/ | English | Torque Pro Custom PIDs (Toyota) | Not checked | No, site turned fetch away \| |
| https://docs.google.com/spreadsheets/d/1Mmlb-SHATQBuTa_3tORdKQatSbvdIouEdMZcasXJghk | English | Prius ZVW30 custom PIDs for Torque | Not checked | Partly (only change log loaded) \| |
| https://scithings.id.au/OBD_PID.pdf | English | 2019 RAV4 hybrid custom PID notes | none | Yes |
| https://alflash.com.ua/OBDII/PIDs.pdf | English/Ukrainian site | Toyota/Lexus generic OBD items with Toyota names | none | Yes |
| https://alflash.com.ua/RX/ScannerPID.pdf | English/Ukrainian site | Toyota Live Data by scan tool display | Not checked | No \| |
| https://www.carscanner.info/custompids/ | Russian/English | How to make Car Scanner custom PIDs | n/a | Yes |
| https://prado-club.su/forum/index.php?topic=162845.0 | Russian | Torque PIDs for Prado 120 (ATF temp Trans1-4) | Not comparable (no codes in text) | Yes \| |
| https://prado-club.su/forum/index.php?topic=108293.0 | Russian | TLCP 150 and Torque PRO | Not checked | No \| |
| https://4pda.to/forum/index.php?showtopic=193433 | Russian | Torque Pro main thread (hundreds of pages, PID files posted) | Not checked | No, human check blocked my browser \| |
| https://4pda.to/forum/index.php?showtopic=885383 | Russian | Car Scanner ELM OBD2 thread | Not checked | No, human check \| |
| https://www.drive2.ru/l/572926648127594083/ | Russian | Camry XV70 2019 2.5: asks Torque formula for ATF temp | Not checked | No, drive2 blocks my browser (403) \| |
| https://www.drive2.ru/l/475843069929849685/ | Russian | Camry XV50 2017 2.5: how to see ATF temp in Torque | Not checked | No, 403 \| |
| https://www.drive2.ru/l/509386695792133303/ | Russian | Camry XV40 2.4 ATF temp Torque PID | Not checked | No, 403 \| |
| https://www.drive2.ru/l/533774963207833509/ | Russian | PIDs for Torque, Camry XV40 3.5 2008 | Not checked | No, 403 \| |
| https://www.drive2.ru/l/657360070169866211/ | Russian | Camry XV70 2021: first research with Car Scanner and ELM327 | Not checked | No, 403 \| |
| https://www.drive2.ru/l/645483970200353919/ | Russian | Camry XV70: hidden functions via ELM327 | Not checked | No, 403 |
| https://www.drive2.ru/l/641921552526361103/ | Russian | Camry XV70 tire pressure sensors | Not checked | No, 403 \| |
| https://www.drive2.ru/l/670194119645085634/ | Russian | Camry Hybrid XV70 2023 | Not checked | No, 403 \| |
| https://www.drive2.ru/l/706976906762798682/ | Russian | Torque Pro settings for Toyota FJ Cruiser 4.0 | Not checked | No, 403 \| |
| https://www.drive2.ru/b/2182035/ | Russian | How to add your car's PID codes to Torque | Not checked | No, 403 \| |
| https://www.drive2.ru/b/1315191/ | Russian | Set of extended PIDs for TorquePro | Not checked | No, 403 \| |
| https://www.drive2.ru/l/7812355/ | Russian | Ford PID list: hidden extended PIDs (Focus I) | Not checked | No, 403 \| |
| https://www.drive2.ru/l/7173316/ | Russian | Working PIDs for Torque, Ford Mondeo V | Not checked | No, 403 \| |
| https://www.drive2.ru/l/544467164032139495/ | Russian | Torque PIDs for Hyundai Creta | Not checked | No, 403 \| |
| https://www.drive2.ru/l/541162306956951793/ | Russian | Extra Torque PIDs, Renault Duster | Not checked | No, 403 \| |
| https://www.drive2.ru/l/575324408109858962/ | Russian | Extra PIDs for CarScanner/Torque, Opel Zafira Tourer | Not checked | No, 403 \| |
| https://www.drive2.ru/l/478994270255055354/ | Russian | PIDs for Torque Pro, Chevrolet Captiva | Not checked | No, 403 \| |
| https://www.drive2.ru/l/481822489039602187/ | Russian | PID codes for Torque Pro, Volvo XC70 | Not checked | No, 403 \| |
| https://www.drive2.ru/l/8477765/ | Russian | PID update for Torque, Renault Grand Scenic III | Not checked | No, 403 \| |
| https://www.drive2.ru/l/471068165808325139/ | Russian | Torque PIDs, Mitsubishi Cedia | Not checked | No, 403 \| |
| https://sorento.kia-club.ru/forum/viewtopic.php?f=87&t=26608 | Russian | Kia Sorento ELM327 thread with PIDs | Not checked | No \| |
| https://carmasters.org/topic/1371-torque/page/2/ | Russian/Ukrainian | Torque thread, automotive masters forum | Not checked | No \| |
| https://www.qashqai-club.ru/forum/topic/8804/?page=18 | Russian | Qashqai self-diagnosis, logs | Not checked | No \| |
| http://x-trail-club.ru/forums/topic/25586-programmy-dlya-obd-2-elm327/page/8/ | Russian | X-Trail ELM327 programs | Not checked | No \| |
| https://www.bmwclub.ru/threads/f-serija-temperatura-masla-akpp-v-torque-cherez-elm327.1377390/ | Russian | BMW F-series ATF temp in Torque | Not checked | No, fetch turned away \| |
| https://minkara.carview.co.jp/userid/3193088/blog/44917604/ | Japanese | Torque Pro PID explanations (Mazda CX-5 diesel) | n/a (no codes) | Yes \| |
| https://minkara.carview.co.jp/userid/221146/car/1774199/3550341/note.aspx | Japanese | Torque Pro multimeter, Toyota 86 ZN6 | Not checked | No \| |
| https://www.audizine.com/threads/torque-non-standard-pids.920460/ | English | Audi non-standard Torque PIDs | n/a | No \| |
| https://www.ford-trucks.com/forums/1322163-updated-torque-pids.html | English | Ford Super Duty Torque PIDs (15+ pages) | n/a | No \| |
| https://gmtnation.com/forums/threads/more-pids-for-torque-app.20176/ | English | GM trucks Torque PIDs (17+ pages) | n/a | No \| |
| https://www.f150gen14.com/forum/threads/torque-pro-custom-pids.14061/ | English | F-150 Gen14 Torque PIDs | n/a | No \| |
| https://www.f150lightningforum.com/forum/threads/f150-lightning-torque-app-and-pid-list.28216/ | English | F-150 Lightning PID list | n/a | No \| |
| https://www.insideevsforum.com/community/threads/torque-pro-on-the-kona-overview-and-setup-for-interested-owners.6970/ | English | Hyundai Kona EV Torque PIDs | n/a | No \| |
| https://github.com/JejuSoul/OBD-PIDs-for-HKMC-EVs | English | Hyundai/Kia EVs | n/a | No \| |
| https://www.aulro.com/afvb/archive/index.php/t-268467.html | English | Land Rover custom PIDs for Torque | n/a | No \| |
| https://www.berlingoforum.com/post-113966.html | English | Citroen Berlingo 1.6HDi Torque PIDs | n/a | No \| |
| https://www.civicx.com/forum/threads/pids-for-torque-torque-pro.23291/ | English | Honda Civic X Torque PIDs | n/a | No \| |
| https://ls1tech.com/forums/pcm-diagnostics-tuning/1353121-list-pids-ls1-cars.html | English | GM LS1 PID list | n/a | No \| |
| https://torque-bhp.com/community/main-forum/guide-for-pid-csv-file/ | English | Torque official forum: PID csv guide and shared files | Not checked | No \| |
| https://www.goingelectric.de/forum/viewtopic.php?p=1771702 | German | Hyundai/Kia EV PIDs (German EV forum) | n/a | No \| |
| https://community.autopi.io/t/hyundai-kona-ionic-ev/723 | English | Kona/Ioniq EV PIDs for AutoPi | n/a | No \| |
| https://www.newhilux.net/forum/viewtopic.php?p=455737 | English | Hilux/Prado 1GD: 7E0 mode 21 ATF temp, gear, DPF, injector corrections | 7E0 2182/2185 already have; 213D/2138 meaning new (diesel) | No (cited by parhipov/OBDScanner) \| |
| https://www.tacomaworld.com/threads/custom-pids-for-torque-pro-app.438689/ | English | Tacoma custom PIDs for Torque Pro (ATF temps 7E0 2182 etc.) | Not checked | No \| |
| https://forum.hptuners.com/showthread.php?94196-knock-feedback-amp-KCLV | English | Toyota knock feedback / KCLV 7E0 21B2 | 7E0 21B2 already have | No \| |
| https://github.com/allhusen/glitchshift/blob/main/web/profiles/japan.js | English | ATF temp PID per model; Camry 2018-2024 = 701 221627 | Already have | Yes \| |
| https://www.camry-club.ru/showthread.php/44789 | Russian | Camry ATF temperature | not checked | No, site did not answer my fetch |
| http://toyota-club.kz/forum/index.php?showtopic=14796 | Russian (Kazakhstan) | Camry 30/40 automatic transmission | not checked | No, fetch refused |
| http://toyota-club.kz/forum/lofiversion/index.php/t15444.html | Russian (Kazakhstan) | Toyota OBD/Torque | not checked | No, not fetched |
| https://www.drive2.ru/b/565673994552869056/ | Russian | RAV4 2013+ | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/650828971100879727/ | Russian | Land Cruiser Prado 150 ATF | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/637890193143115582/ | Russian | Prado 120 4.0 | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/643984511217985015/ | Russian | Camry XV70 2021 | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/584442658039023504/ | Russian | Camry XV50 | not checked | No, drive2 blocks my browser (403) |
| https://carmasters.org/topic/1371-torque/ | Russian | Lada (Январь ECUs), Kia | not Camry | Yes, page 2 |
| https://github.com/OBDb (all 70 Toyota, Lexus and Scion repos) | English | every Toyota, Lexus and Scion model OBDb has | 213 NEW, 75 meaning-new at scanned addresses, 29 new header, 50 in NOT_WORKING | Yes, downloaded and compared |
| https://github.com/spidero/obdruid | English/Polish | Toyota (40 OBDb repos merged) | nothing beyond OBDb (it is converted from OBDb) | Yes |
| https://github.com/NewspeedyNL/PidLane | Dutch | many makes incl. Toyota (from OBDb) | nothing beyond OBDb | Yes, partly |
| https://github.com/SenseiIssei/Caruspex | German/English | Toyota and Lexus about 2016+ (opendbc, passive CAN listening) | different kind: broadcast CAN messages, not request PIDs | Yes, partly |
| https://github.com/miskibin/obd2-dashboard/blob/main/docs/research-multibrand-extended-pids.md | English | many makes, Toyota section | 21 51, 21 82, 22 1002 and hybrid 1F5B/1F9A/10B2 rows come from OBDb; nothing new | Yes |
| https://github.com/ieepirzy/hudson | English | 2AZ-FE Camry/RAV4 2006-2011 | 7E0 2110 and 21D9 already have; 22 01xx IDs unproven | Yes |
| http://www.priusfreunde.de/portal/index.php?Itemid=117&catid=13&func=view&id=173950&option=com_kunena | German | Prius, Auris/Yaris hybrid | not checked | No, the site's robots rules block my fetch |
| https://www.priusfreunde.de/portal/index.php?option=com_kunena&Itemid=117&func=view&catid=80&id=642945 | German | Toyota hybrids, maker-specific diagnosis | not checked | No, robots rules block my fetch |
| https://www.motor-talk.de/forum/interessanter-ansatz-obd-mit-smartphone-app-torque-t3061967.html?page=17 | German | mixed makes, Torque app | not checked | No |
| https://www.elektroda.pl/rtvforum/topic2560791.html | Polish | OBD2 live data terminology | not a PID list | No |
| https://forocoches.com/foro/showthread.php?page=2&t=2122649 | Spanish | Torque app official thread, mixed makes | not checked | No |
| https://club.autohome.com.cn/bbs/thread/e48814e3132935d3/106797577-1.html | Chinese | Camry hybrid 2021 (XV70) gearbox oil temp | nothing comparable | Yes |
| https://club.autohome.com.cn/bbs/thread/8147b5e091d2a759/42931554-1.html | Chinese | Toyota CAN bus incl. Camry | nothing comparable | Yes |
| https://minkara.carview.co.jp/userid/2518503/blog/42244499/ | Japanese | Subaru Levorg | n/a | Yes |
| https://community.headlightmag.com/index.php?topic=56467.0 | Thai | gearbox oil temp, Nissan | n/a | Yes |
| https://torque-bhp.com/community/main-forum/camry-pid-transmission-temp-sensor/ | English | 2010 Camry 4-cyl | 21D9 and 2182 already have | Yes |
| https://torque-bhp.com/community/main-forum/help-with-tacoma-transmission-temp/ | English | Tacoma | not checked | No |
| https://priuschat.com/threads/geniii-prius-custom-pids-for-torque-app.98693/ | English | Prius gen 3 | not compared (zip not readable to me) | Yes, first post |
| https://pelican.clutch.engineering/scanning/extended-pids/ | English | all OBDb makes | n/a | Yes |

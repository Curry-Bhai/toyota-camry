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

## Russian websites

101 different Russian websites (77 of them forums) with threads on ELM327, Torque Pro or Car Scanner PID lists, 193 pages in all. Few show PIDs in the page text: the lists are mostly attached files, and drive2.ru, 4PDA and drom.ru block automated reads. Readable codes were 2182 (4rav.ru, RAV4) and 21D9 (prado-club.su), which Main already has. Russian pages are listed first below.

## Which country is best for finding PIDs

Short answer: it is close to a tie between Russian-speaking and English-speaking (mostly US) sites, and Russia is slightly ahead on PIDs that are new to this repo. English pages now show more readable PIDs (about 120 against about 97), but most are repeats of codes the repo already has; Russian pages gave more that are new to it (14 against 3). For the Camry itself, both only repeat 21D9 and 2182, which Main already has. 4PDA could not be read: it rate-limited my browser and Chrome too (HTTP 429), and I was not allowed to open it again.

| Language | Pages found | Pages read | Pages with PIDs in the text | PIDs readable | New to this repo | Camry pages | Notes |
|---|---|---|---|---|---|---|---|
| Russian (Russia, Ukraine, Belarus, Kazakhstan) | 202 | 36 | 10 | about 97 | 14 | 19 | drive2 FJ Cruiser write-up (about 45 PIDs, 6 ECU headers), Toyota Vista csv (42 lines); most other lists are attachments; drive2 shows only 3 comments per post without sign-in |
| English (US, UK, India, Australia) | 96 (34 on GitHub) | 58 | 19 | about 125, many repeats | 3 | 20 | priuschat Prius list (62), GR Yaris lists on gr-zoo and 2m.lt (19 pairs), obd2australia.com.au (12 Toyota entries, Camry 7E0 2182); OBDb itself is US |
| Japanese | 7 | 5 | 0 | 0 in text | 0 | 0 | minkara posts show codes only in screenshots |
| Spanish (Spain, Argentina) | 5 | 1 | 1 | 3 | 0 | 0 | foro.toyobaru.es GT86, codes already in Main |
| German, Polish, French, Italian, Dutch, Czech, Hungarian and others | 57 | 12 | 0 | 0 | 0 | 4 | mostly shops and thread titles; motor-talk.de blocked |

New to this repo from Russian pages: 726 2813 to 2816 (tyre pressure, FJ Cruiser 2010+), 7E1 2185 as a header, and 9 old Toyota mode 01 codes from the Vista list (01B2, 01B3, 01E4, 01E7, 01E8, 01F7, 01F8, 01F9, 01FE), which likely only work on pre-CAN Toyotas. From English pages: 700 221F87, 221BE1 and 221F07 (GR Yaris; the 2m.lt blog lists the same three and names 221F87 Intake Manifold Absolute Pressure).

Copies: 21 of the 26 header and PID pairs in the Russian FJ Cruiser write-up are already in OBDb; its author says the pre-2010 codes came from Car Scanner Pro's built-in database. The same four Toyota Torque file sets (Prius 2, Corolla 1CD-FTV, Cami/Terios, Sienta ABS) appear in both a 2015 drive2 catalog and the Ukrainian e-diag.com.ua catalog. Many Russian Camry owners use Car Scanner profiles instead of writing PIDs out. A Ukrainian Renault K9K list (199 PIDs, Russian names) shares 161 PIDs with a Turkish repo; which came first is not confirmed.

## Websites

| Link | Language | What it shares | Compared with this repo | Read? |
|---|---|---|---|---|
| https://github.com/parhipov/OBDScanner | English/Russian | Toyota/Lexus family file (toyota.json) with ECU names in Russian and English | 7E3 21CE/21CF/21D0 NEW (Prius HV battery, not Camry gas); 7E0 2138/213D meaning new (diesel); rest already have | Yes, read file |
| http://alflash.narod.ru/toyota.htm | Russian | Toyota/Lexus PIDs (al tech page) | unknown | No; site returned an error |
| http://astraclub.ru/threads/85494-Torque-Pro-для-Android-OBD2-ELM327-Bluetooth | Russian | Opel Astra Torque Pro + ELM327 | nothing comparable | Yes |
| http://duster-clubs.ru/forum/archive/index.php/t-1887-p-3.html | Russian | Renault Duster DP8 AT | not checked | No, title from search |
| http://fluence-club.ru/forum/showthread.php?t=4161 | Russian | Renault Fluence ELM327 and OBD diagnostics, 80+ pages | not comparable | No; robots file did not answer |
| http://forum.automistake.ru/viewtopic.php?t=1019 | Russian | mixed | not checked | No, the site did not answer my fetch |
| http://forum.crvclub.ru/index.php?topic=143656.0 | Russian | Honda CR-V ELM327 adapter | not checked | No, title from search |
| http://highlander-autoclub.ru/forum/index.php?threads/elm-327-проверка-температуры-АКПП.14073/ | Russian | Highlander AT temp via ELM327 | nothing comparable | Partly, the link opened the forum index |
| http://lacetti-club.ru/vb_forum/showthread.php?t=54218 | Russian | Chevrolet Lacetti Bluetooth OBD-II adapter as trip computer | not comparable | No, title from search \| |
| http://lacetti-club.ru/vb_forum/showthread.php?t=79960 | Russian | Chevrolet Lacetti ELM327 diagnostics | not comparable | No, title from search \| |
| http://lacetti-club.ru/vb_forum/showthread.php?t=80047 | Russian | Chevrolet Lacetti self-diagnosis with ELM327 | not comparable | No, title from search \| |
| http://prius-club.su/index.php?topic=2007.0 | Russian | Prius ELM327 + Torque Pro | not checked | No, site did not answer my fetch earlier |
| http://prius-club.su/index.php?topic=3318.0 | Russian | Prius, translating Torque PIDs | not checked | No, site did not answer my fetch |
| http://sy-club.com/forum/topic/9327-otopitel-s-polozhitelnim-temperaturnim-koaff/ | Russian | SsangYong Actyon heater | n/a | No, title from search |
| http://www.clubcx7.ru/forum/showthread.php?t=16679 | Russian | Mazda CX-7 2.3T ATF temp | not checked | No, title from search |
| http://www.forum.lancer-club.ru/index.php?showtopic=209898 | Russian | Mitsubishi Lancer CVT | not checked | No, the site did not answer my fetch |
| http://www.lada-granta.net/showthread.php?t=9331 | Russian | Lada Granta coolant temp | not checked | No, title from search |
| http://www.lada-vesta.net/showthread.php?t=1413 | Russian | Lada Vesta trip computer and ELM327 (91+ pages) | not checked | No, the site did not answer my fetch |
| http://www.lada-vesta.net/showthread.php?t=9790 | Russian | Lada Vesta CAN bus, ELM327 | not checked | No, title from search |
| http://www.passat-club.ru/forum/threads/23904 | Russian | VW Passat engine and AT oil temp while driving | not checked | No, title from search |
| http://x-trail-club.ru/forums/topic/25586-programmy-dlya-obd-2-elm327/page/8/ | Russian | X-Trail ELM327 programs | Not checked | No \| |
| https://4pda.to/forum/index.php?showtopic=193433 | Russian | Torque Pro main thread (hundreds of pages, PID files posted) | Not checked | No, 429 rate-limited in your Chrome too |
| https://4pda.to/forum/index.php?showtopic=639908 | Russian | ELM327 general | not checked | No, 4PDA shows a human check |
| https://4pda.to/forum/index.php?showtopic=885383 | Russian | Car Scanner ELM OBD2 thread | Not checked | No, 429 rate-limited in your Chrome too |
| https://4pda.to/forum/index.php?showtopic=970443 | Russian | Elm327Chat app | not checked | No, 4PDA shows a human check |
| https://4rav.ru/forums/toyota-rav4-Resurs-variatorov-t20217-st340 | Russian | RAV4 CVT life | not checked | No, title from search |
| https://4rav.ru/forums/toyota-rav4-Temperatura-dvigatelya-cherez-obd-t50712 | Russian | RAV4 4th gen (2013-2019) CVT | 2182 already have (no header given) | Yes |
| https://appvisor.ru/app/ios/car-scanner-elm-obd2-41961/ | Russian | Car Scanner iOS | n/a | No, title from search |
| https://astraclub.ru/threads/116002-Диагностика-через-ELM327 | Russian | Opel Astra ELM327 diag | not checked | No, title from search |
| https://autodata.ru/catalog/tovar/plagin-motordata-elm327-obd-diagnostika-avtomobiley-toyota-i-toyota-hybrid/ | Russian | MotorData Toyota and Toyota Hybrid plugin | n/a | No, title from search |
| https://autoludi.ru/programm/450-pid-torque.html | Russian | many makes | not checked | No, the site did not answer my fetch |
| https://avto-blogger.ru/trans/temperatura-akpp-elm327.html | Russian | AT temp via ELM327 how-to | not checked | No, title from search |
| https://c4-sedan.ru/forum/viewtopic.php?t=1580&start=75 | Russian | Citroen C4 Sedan ELM327/Torque | not checked | No, title from search |
| https://carmasters.org/topic/1371-torque/ | Russian | Lada (Январь ECUs), Kia | not Camry | Yes, page 2 |
| https://carmasters.org/topic/33320-car-scanner-elm-obd2/ | Russian | Car Scanner ELM OBD2 discussion | not checked | No, title from search |
| https://chery-clubs.ru/forums/topic/2094-rabochaya-temperatura-variatora-chery-tiggo-4/ | Russian | Chery Tiggo 4 CVT temp | not checked | No, title from search |
| https://chery-tiggo7pro.ru/threads/po-temperature-variatora-proexal-bolee-6000km-za-neskolko-dnej-k-mestu-otdyxa-i-obratno-pri-dvizhenii-po-trasse-so-skorostju-110-120km-ch-obgony-do.895/ | Russian | Chery Tiggo 7 Pro CVT | not checked | No, title from search |
| https://club-lexus.ru/forum/viewtopic.php?t=21378&start=110 | Russian | Lexus OBD2 scanning how-to | not checked | No, title from search |
| https://club-lexus.ru/forum/viewtopic.php?t=87742&start=0 | Russian | Lexus RX 350 scanner values | not checked | No, page showed "topic not found" |
| https://clubmurano.ru/index.php?/topic/11627-чтение-ошибок-вариатора-через-elm327/&page=205 | Russian | Nissan Murano CVT via ELM327 (205+ pages) | not checked | No, title from search |
| https://clubvolvo.ru/threads/obd-skaner-na-chipe-elm327.26883/page-16 | Russian | Volvo ELM327 | not checked | No, title from search |
| https://corolla-club.ru/showthread.php?t=4363 | Russian | Corolla engine temp via OBD | not checked | No, fetch refused |
| https://diag82.ru/stroki-initsializatsii-elm327 | Russian | ELM327 init strings | n/a | No, title from search |
| https://elantra-club.ru/forum/showthread.php?t=40792 | Russian | Hyundai Elantra/i30 J4 ELM327 scanner | not checked | No, title from search |
| https://elm3.ru/instruktsii/stroki-initsializatsii-elm327 | Russian | ELM327 init strings for Torque | n/a | No, title from search |
| https://elmscan.ru/blog/diagnostika-pravorulnyh-avtomobilej-toyota-programmoj-elmscan-toyota | Russian | right-hand-drive Toyota diag with ELMScan Toyota | n/a | No, title from search |
| https://ffclub.ru/topic/302511/jump_9560/ | Russian | Ford Focus 2 ELM327 diag programs (319+ pages) | not checked | No, title from search |
| https://forester.club/threads/zamena-variatora-forester-vladivostok.70832/ | Russian | Subaru Forester CVT | not checked | No, title from search |
| https://forum.110km.ru/1/728014.html | Russian | SsangYong Kyron | n/a | No, title from search |
| https://forum.crvclub.ru/index.php?topic=161607.105 | Russian | Honda CR-V 5 CVT | not checked | No, title from search |
| https://forum.kia-club.ru/viewtopic.php?t=30905&p=1788503 | Russian | Kia AT use | not checked | No, title from search |
| https://forum.skoda-club.ru/viewtopic.php?f=16&t=91767&start=105 | Russian | Skoda oil temp | not checked | No, title from search |
| https://forum.toyota-club-russia.ru/forums/toyota-avensis.8/ | Russian | Toyota Avensis | not checked | No, title from search |
| https://forums.drom.ru/hybrid-eco-cars/t1152329365.html | Russian | Harrier Hybrid / Lexus RX400h | not checked | No, drom.ru robots rules block my fetch |
| https://forums.drom.ru/toyota-harrier-highlander-kluger-lexus-rx/t1151739389.html | Russian | Harrier classic OBD II scanner | not checked | No, drom.ru robots rules block my fetch |
| https://gmaxbu.livejournal.com/109961.html | Russian | Prius battery, temps, TPMS via Torque | nothing comparable | Yes |
| https://habr.com/ru/articles/444726/comments/ | Russian | OBD2 reader build | n/a | No, title from search |
| https://haval-club.ru/index.php?showtopic=2750 | Russian | Great Wall Hover OBD diagnostics | not comparable | No, title from search \| |
| https://haval-club.ru/index.php?showtopic=46343 | Russian | Haval/Great Wall Hover H2 and ELM327 | not comparable | No, title from search |
| https://jewelryexpert.ru/b/kak-ispolzovat-pid-v-prilozenii-car-scanner-dlya-bolee-tocnoi-diagnostiki-avtomobilya/ | Russian | Car Scanner PID how-to | n/a | No, title from search |
| https://kalina-forum.ru/threads/lada-granta-nagrevaetsja-do-70-dalshe-ne-greetsja-v-xoloda-i-v-poehtomu-v-mashine.48213/ | Russian | Lada Granta warm-up | n/a | No, title from search |
| https://kaptur.su/threads/diagnostika-i-programmirovanie.491/page-143 | Russian | Renault Kaptur diagnostics | not checked | No, title from search |
| https://kiarioclub.ru/obsluzhivanie/5026-programmy-dlya-diagnostiki-kia-rio-3.html | Russian | Kia Rio 3 diagnostic apps | n/a | No, title from search |
| https://korandovod.ru/forum/topic/13168-сканер-elm327-вопросы-и-ответы/page/7/ | Russian | SsangYong Korando | not checked | No, title from search |
| https://kypikluchi.ru/articles/article_post/elmscan_toyota | Russian | ELMScan Toyota | n/a | No, title from search |
| https://land-cruiser.ru/index.php?/topic/359322-obdii-kody/ | Russian | 4Runner, Hilux, Prado, GX, FJ, Fortuner, Tacoma | not checked | Partly, the link opened the forum index |
| https://logan-club.ru/forum/viewtopic.php?f=97&t=45661 | Russian | Renault Logan OBD/ELM327 diagnostics | not comparable | No, title from search \| |
| https://m.4rav.ru/forums/toyota-rav4-Variator-aisin-k120-na-novom-rav-4-tehdetali-t50847-st100 | Russian | RAV4 5th gen K120 CVT | nothing comparable | Yes |
| https://m.priusforum.ru/forums/toyota-prius-Bolshaya-batareya-VVB-t2951-st780 | Russian | Prius HV battery (780+ posts) | not checked | No, title from search |
| https://m.priusforum.ru/forums/toyota-prius-TorqueElm-327-t18266-st200 | Russian | Torque + ELM327 on Prius, later page | not comparable | Yes, 0 PIDs in text; PID links shown only as placeholders \| |
| https://mazdaclub.ru/forums/topic/147224-obd-2-i-elm-327/ | Russian | Mazda 3 OBD2 and ELM327 DIY | nothing comparable | Yes |
| https://mazdaclub.ru/forums/topic/85227-android-obd-2/ | Russian | Mazda Android + OBD2 | not checked | No, title from search |
| https://mazdagroup.ru/threads/aktivnym-polzovateljam-elm-327-kupil-sej-devajs-podkljuchil-k-avto-konektitsja-s-torkju-kar-skaner-s-forskanom-nikak-ne-xochet-pishet-adapter-ne.47170/ | Russian | Mazda ELM327 with Torque and Car Scanner | not checked | No, title from search |
| https://megane-club.ru/forum/index.php?showtopic=44791 | Russian | Renault Megane OBD diagnostics | not comparable | No, title from search \| |
| https://megane-club.ru/forum/lofiversion/index.php/t36671.html | Russian | Renault Megane ELM327 diagnostics | not comparable | No, title from search \| |
| https://mikrob.ru/viewtopic.php?t=188186&start=105 | Russian | Nissan CVT C25/C26/C27 oil temps | not checked | No, title from search |
| https://mikrob.ru/viewtopic.php?t=219461 | Russian | Toyota ATH10 (Alphard hybrid) diag program | not checked | No, title from search |
| https://mitsubishi-org.ru/threads/podskazhite-kakaja-temperatura-variatora-normalnaja-dolzhna-byt-95-ehto-norm.5060/ | Russian | Mitsubishi CVT temp | not checked | No, title from search |
| https://mondeoclub.ru/forums/topic/129396/ | Russian | Ford Mondeo 1-2 ELM327 | not checked | No, title from search |
| https://motorist.expert/chery/service-chery/chery-tiggo-4-peregrev.html | Russian | Chery Tiggo 4 temps | n/a | No, title from search |
| https://mustangclub.ru/forum/topic/24217-pid%D1%8B-%D0%B4%D0%BB%D1%8F-torque-pro/ | Russian | PIDs for Torque Pro, Ford Mustang 2005+ | not comparable | Yes, 0 complete PIDs; files referenced \| |
| https://mysku.club/blog/misc/109085.html | Russian | Daihatsu K3-VE JDM, ELM327 v1.5 with Torque and custom init | not comparable | Yes, 0 PIDs in text (last part of page not read) |
| https://myteana.ru/forums/nissan-teana-Temperatura-variatora-t19280-st20 | Russian | Nissan Teana CVT temp | not checked | No, title from search |
| https://nissan-org.ru/threads/muzhiki-kakaja-rabochaja-temperatura-variatora-exal-s-rybalki-s-lodkoj-na-pricepe-temp-podnjalas-do-86-pri-chem-podnimalas-kak-doroga-shla-v-goru-to.4281/ | Russian | Nissan CVT temp | not checked | No, title from search |
| https://o-b-d.ru/pidy-dlya-torue-pro-avto-bryansk/ | Russian | Torque PIDs | not checked | No, title from search |
| https://o-b-d.ru/torue-pro-instruktsiya-na-russkom/ | Russian | Torque guide | n/a | No, title from search |
| https://out-club.ru/board/showthread.php?t=65510 | Russian | Mitsubishi Outlander 2013-2015 CVT temp, ELM327, Torque (224+ pages) | not checked | No, the page shows "thread not specified" to my fetch |
| https://out-club.ru/board/showthread.php?t=90456&page=15 | Russian | Mitsubishi Outlander CVT JF016E | not checked | No, title from search |
| https://pajero4x4.ru/bbs/phpBB2/viewtopic.php?t=125568 | Russian | Mitsubishi Pajero ATF temp via Torque | not checked | No, title from search |
| https://pajero4x4.ru/bbs/phpBB2/viewtopic.php?t=77651&start=2685 | Russian | Pajero ELM327 (135+ pages) | not checked | No, title from search |
| https://prado-club.ru/threads/diagnostika-samostojatelno-kak-sdelat.7030/ | Russian | Land Cruiser Prado do-it-yourself diagnostics | unknown | No, title from search |
| https://prado-club.su/forum/index.php?topic=108293.0 | Russian | TLCP 150 and Torque PRO | Not checked | No \| |
| https://prado-club.su/forum/index.php?topic=162845.0 | Russian | Torque PIDs for Prado 120 (ATF temp Trans1-4) | Not comparable (no codes in text) | Yes \| |
| https://priusforum.ru/forums/index.php?showtopic=18266 | Russian | Prius 30 (ZVW30) | not compared (zip not readable to me) | Yes |
| https://priusforum.ru/forums/toyota-prius-OBD2-Bluetooth-t13423-st20 | Russian | Prius OBD2 Bluetooth | not checked | No, title from search |
| https://renault-com.ru/threads/mozhet-komu-prigoditsja-sdelal-rasshirennye-pidy-dlja-programmy-torque-pro-dlja-duster-akpp-restajl-rabotaet-s-adapterom-obd-v-1-5-bluetooth.11251/ | Russian | Renault Duster AT | not Toyota | Yes |
| https://shamrin.ru/pid-datchiki-dlya-torque-pro/ | Russian | mixed | not checked | No, title from search |
| https://skoda-kodiaq.ru/forum/viewtopic.php?t=4384 | Russian | Skoda Kodiaq DSG heating | not checked | No, title from search |
| https://solaris-club.net/forum/showthread.php?p=1145869&styleid=5 | Russian | Hyundai Solaris ELM327/OBD2 (21+ pages) | not checked | No, title from search |
| https://solaris-club.net/forum/showthread.php?t=30883&page=2 | Russian | Hyundai Solaris AT Tool (ELM327) | not checked | No, title from search |
| https://sorento.kia-club.ru/forum/viewtopic.php?f=87&t=26608 | Russian | Kia Sorento ELM327 thread with PIDs | Not checked | No \| |
| https://torque-pro.ru/pidy-dlja-torque/ | Russian | many makes | not checked | Yes, in Chrome; one download archive, no codes in text |
| https://toyota-org.ru/threads/skazhite-pozhalujsta-cherez-kakoe-prilozhenie-mozhno-smotret-temperaturu-masla-variatora-mozhet-kto-to-polzuetsja.61150/ | Russian | Toyota CVT oil temp app | not checked | No, title from search |
| https://toyotacamry.ru/showthread.php?t=13692&page=6 | Russian | Camry ELM327 uses | not checked | No, the site refused my fetch |
| https://toyotacamry.ru/showthread.php?t=18696 | Russian | Camry AT temperature check | not checked | No, the site refused my fetch |
| https://vk.ru/@fusionck-obnovlenie-torque | Russian | Ford Fusion | not checked | No, title from search |
| https://vwts.ru/forum/topic/208749/ | Russian | VW 01M AT oil temp | not checked | No, title from search |
| https://www.antara-club.ru/topic/3797-torque-pro-elm327-bluetooth/page/11/ | Russian | Opel Antara Torque Pro, DPF pressure 223273 | not comparable | Yes, 1 PID in text |
| https://www.bmwclub.ru/threads/f-serija-temperatura-masla-akpp-v-torque-cherez-elm327.1377390/ | Russian | BMW F-series ATF temp in Torque | Not checked | No, fetch turned away \| |
| https://www.bmwclub.ru/threads/temperatura-masla-v-akpp.1038180/ | Russian | BMW E53 AT oil temp | not checked | No, fetch refused for bmwclub |
| https://www.camry-club.ru/archive/index.php/t-10319.html | Russian | Camry V40 self-diagnosis over OBD-II | unknown | No, title from search; robots file did not answer |
| https://www.camry-club.ru/forum/showthread.php?t=19824 | Russian | Camry diagnostics with ELM327, own tools | unknown | No, title from search; site's robots file did not answer |
| https://www.camry-club.ru/forum/showthread.php?t=20575 | Russian | ELM327 OBD-II on Camry V6 3.0 2003 | unknown | No, title from search |
| https://www.camry-club.ru/showthread.php/44789 | Russian | Camry ATF temperature | not checked | No, site did not answer my fetch |
| https://www.car72.ru/forum/viewtopic.php?t=121113 | Russian | mixed, "ELM327. PID's" | not checked | No, the site refused my fetch |
| https://www.civic-club.ru/f/ekspluataciya-i-obsluzhivanie/128891-diagnostika-s-pomoschyu-smartfona-na/ | Russian | Honda Civic smartphone diagnostics | not checked | No, title from search |
| https://www.clubcaptiva.ru/forum/viewtopic.php?t=37455&start=165 | Russian | Chevrolet Captiva Torque Pro settings | not checked | No, title from search |
| https://www.drive2.com/l/583196636486831001/ | Russian | Jeep Commander XK AT temp in Torque Pro | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/b/1315191/ | Russian | Set of extended PIDs for TorquePro | Not checked | Yes, in Chrome; 42-line Torque csv in text |
| https://www.drive2.ru/b/2182035/ | Russian | How to add your car's PID codes to Torque | Not checked | Yes, in Chrome; file catalog, no codes in text |
| https://www.drive2.ru/b/519536287628133020/ | Russian | Renault Duster | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/b/520948060558196747/ | Russian | Car Scanner review | n/a | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/b/565673994552869056/ | Russian | RAV4 2013+ | not checked | Yes, in Chrome; 1 PID in text |
| https://www.drive2.ru/c/452146395328020920/ | Russian | Skoda Octavia AT oil temp | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/461482073681559837/ | Russian | Citroen C5 2G | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/466413658210042215/ | Russian | VW Tiguan 2016 | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/466735815116980760/ | Russian | Mitsubishi Pajero 4G ATF temp | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/469957384186364678/ | Russian | Peugeot 4007 2.4 | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/471068165808325139/ | Russian | Torque PIDs, Mitsubishi Cedia | Not checked | No, 403 \| |
| https://www.drive2.ru/l/475843069929849685/ | Russian | Camry XV50 2017 2.5: how to see ATF temp in Torque | Not checked | Yes, in Chrome; 1 PID in text |
| https://www.drive2.ru/l/478994270255055354/ | Russian | PIDs for Torque Pro, Chevrolet Captiva | Not checked | No, 403 \| |
| https://www.drive2.ru/l/481604235981488372/ | Russian | Lexus GS S190 3.0 ATF temp | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/481822489039602187/ | Russian | PID codes for Torque Pro, Volvo XC70 | Not checked | No, 403 \| |
| https://www.drive2.ru/l/485054778347356178/ | Russian | Renault Duster 4WD | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/509386695792133303/ | Russian | Camry XV40 2.4 ATF temp Torque PID | Not checked | Yes, in Chrome; 1 PID in text |
| https://www.drive2.ru/l/517960137709715948/ | Russian | Renault Duster DP2/DP8 AT | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/519198737558406200/ | Russian | SsangYong Korando Sports Torque Pro setup | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/524248244708966787/ | Russian | Hyundai/Kia Ceed | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/528595988563099796/ | Russian | Suzuki Grand Vitara 2G AT temp sensor | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/532818662969576277/ | Russian | Land Cruiser 200 diesel ATF temp | not checked | Yes, in Chrome; 0 PIDs in text |
| https://www.drive2.ru/l/533774963207833509/ | Russian | PIDs for Torque, Camry XV40 3.5 2008 | Not checked | Yes, in Chrome; 0 PIDs in text |
| https://www.drive2.ru/l/541162306956951793/ | Russian | Extra Torque PIDs, Renault Duster | Not checked | No, 403 \| |
| https://www.drive2.ru/l/544467164032139495/ | Russian | Torque PIDs for Hyundai Creta | Not checked | No, 403 \| |
| https://www.drive2.ru/l/555410878141300860/ | Russian | Volvo XC70 III diesel | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/570886229424341225/ | Russian | Subaru Forester SJ CVT temp | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/572709494581102099/ | Russian | Camry XV40 3.5 ATF temp | not checked | Yes, in Chrome; 0 PIDs in text |
| https://www.drive2.ru/l/572926648127594083/ | Russian | Camry XV70 2019 2.5: asks Torque formula for ATF temp | Not checked | Yes, in Chrome; 0 PIDs in text |
| https://www.drive2.ru/l/575324408109858962/ | Russian | Extra PIDs for CarScanner/Torque, Opel Zafira Tourer | Not checked | No, 403 \| |
| https://www.drive2.ru/l/584369815393682622/ | Russian | RAV4 5G 2020 2.5: Car Scanner vs Carista on Toyota | none | Yes, in Chrome; 0 PIDs in text |
| https://www.drive2.ru/l/584442658039023504/ | Russian | Camry XV50 | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/587992431329304306/ | Russian | Geely Emgrand X7 2.4 | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/588391554050176193/ | Russian | Corolla E210 1.6 CVT temp | not checked | Yes, in Chrome; 0 PIDs in text |
| https://www.drive2.ru/l/589172757061698419/ | Russian | Lada Vesta | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/601221755234693678/ | Russian | Toyota Mark II 100 Car Scanner OBD2 | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/637890193143115582/ | Russian | Prado 120 4.0 | not checked | Yes, in Chrome; 2 PIDs in text |
| https://www.drive2.ru/l/641921552526361103/ | Russian | Camry XV70 tire pressure sensors | Not checked | No, 403 \| |
| https://www.drive2.ru/l/643984511217985015/ | Russian | Camry XV70 2021 | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/645483970200353919/ | Russian | Camry XV70: hidden functions via ELM327 | Not checked | Yes, in Chrome; 0 PIDs in text |
| https://www.drive2.ru/l/650828971100879727/ | Russian | Land Cruiser Prado 150 ATF | not checked | Yes, in Chrome; 2 PIDs in text |
| https://www.drive2.ru/l/657360070169866211/ | Russian | Camry XV70 2021: first research with Car Scanner and ELM327 | Not checked | Yes, in Chrome; 0 PIDs in text |
| https://www.drive2.ru/l/663443393128452219/ | Russian | Chery Tiggo 7 Pro CVT | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/670194119645085634/ | Russian | Camry Hybrid XV70 2023 | Not checked | No, 403 \| |
| https://www.drive2.ru/l/676850013283813469/ | Russian | Suzuki SX4 head and AT temps | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/706976906762798682/ | Russian | Torque Pro settings for Toyota FJ Cruiser 4.0 | Not checked | Yes, in Chrome; about 45 PID entries in text |
| https://www.drive2.ru/l/7173316/ | Russian | Working PIDs for Torque, Ford Mondeo V | Not checked | No, 403 \| |
| https://www.drive2.ru/l/7561594/ | Russian | Toyota Ipsum 21 OBD self-diagnosis | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/7812355/ | Russian | Ford PID list: hidden extended PIDs (Focus I) | Not checked | No, 403 \| |
| https://www.drive2.ru/l/7905021/ | Russian | Chevrolet Cruze 1.8 | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/8328514/ | Russian | Toyota Vista 50 OBD | not checked | No, drive2 blocks my browser (403) |
| https://www.drive2.ru/l/8477765/ | Russian | PID update for Torque, Renault Grand Scenic III | Not checked | No, 403 \| |
| https://www.drive2.ru/l/9611793/ | Russian | Infiniti FX 1G AT oil temp | not checked | No, drive2 blocks my browser (403) |
| https://www.drom.ru/faq/toyota | Russian | Toyota owner questions incl. diagnostics | unknown | No, title from search; drom blocks automated reads \| |
| https://www.elm327club.ru/programs.html | Russian | ELM327 programs list | n/a | No, title from search |
| https://www.forumsdrom.ru/hybrid-eco-cars/t1152438226.html | Russian | ELM327 for Hybrid Assistant | n/a | No, title from search |
| https://www.ixbt.com/live/comments/3186920 | Russian | ELM327 mini on Hyundai Solaris | not comparable | Yes, 0 PIDs |
| https://www.land-cruiser.ru/index.php?/topic/408642-akpp-tupit-posle-korotkoy-stoyanki-na-svetofore-na-tormoze/ | Russian | LC200, LX570, Sequoia, Tundra AT | not checked | No, title from search |
| https://www.mbclub.ru/forum/threads/722-6-izmerenie-temperatury-masla-akpp.49414/ | Russian | Mercedes 722.6 AT oil temp measuring | not checked | No, title from search |
| https://www.mitsubishi-asx.net/forum/viewtopic.php?t=7713&start=180 | Russian | Mitsubishi ASX CVT | not checked | No, title from search |
| https://www.needworld.ru/threads/plaginy-dlja-torque-pro.10553/ | Russian | Torque plugins, mixed | not checked | No, title from search |
| https://www.niva4x4.ru/t/crhWZVF6SrijfBAbcxcKAA/4 | Russian | Niva injector diagnostics equipment | not checked | No, title from search |
| https://www.octavia-club.ru/f/a5fl/8371-gidrotransformatornaya-akpp-na-1-8tsi/p367 | Russian | Skoda Octavia 1.8TSI AT (367+ pages) | not checked | No, title from search |
| https://www.offroadmaster.com/topic/58450-fj-cruiser-какая-рабочая-температура-масла-в-акпп/ | Russian | FJ Cruiser ATF temp | not checked | No, title from search |
| https://www.qashqai-club.ru/forum/topic/8804/?page=18 | Russian | Qashqai self-diagnosis, logs | Not checked | No \| |
| https://www.rustore.ru/prostore/car-scanner-elm-obd2 | Russian | Car Scanner review | n/a | No, title from search |
| https://www.syclub.ru/showthread.php?p=591893 | Russian | SsangYong warm-up temps | not checked | No, title from search |
| https://www.touareg-club.net/forum/archive/index.php/t-120187.html | Russian | VW Touareg | not checked | No, title from search |
| https://www.tucsonforum.ru/forum/showthread.php?t=585&page=7 | Russian | Hyundai Tucson ATF cooler | not checked | No, title from search |
| https://x-trail-club.ru/forums/topic/32535-uroven-stareniya-masla-cvt/page/2/ | Russian | Nissan X-Trail CVT oil aging | not checked | No, title from search |
| https://xc60-club.ru/xcforum/topic/4106-novyie-vozmozhnosti-dlya-teh-kto-polzuetsya-obd-skanerom-elm327/ | Russian | Volvo XC60 ELM327 | not checked | No, title from search |
| http://www.peugeot-citroen.by/phpbb3/viewtopic.php?f=51&start=40&t=695 | Russian (Belarus) | Peugeot/Citroen engine temps | not checked | No, title from search |
| https://ffclub.ru/topic/174591/jump_400 | Russian (Belarus) | Ford, all about ELM327 | not checked | No, title from search |
| http://toyota-club.kz/forum/index.php?showtopic=14796 | Russian (Kazakhstan) | Camry 30/40 automatic transmission | not checked | No, fetch refused |
| http://toyota-club.kz/forum/lofiversion/index.php/t15444.html | Russian (Kazakhstan) | Toyota OBD/Torque | not checked | No, not fetched |
| https://forum.geely-club.com.ua/viewtopic.php?f=23&t=7539&start=500 | Russian (Ukraine) | Geely/Emgrand trip computer on ELM327, 500+ posts | not comparable | No, title from search \| |
| https://github.com/MeganeClubUkraine/k9k_pids | Russian (Ukraine) | Renault K9K diesel Torque PIDs with Russian names, 199 PIDs in one file | not comparable | Yes, read file |
| https://smartclub.org.ua/viewtopic.php?t=1539 | Russian (Ukraine) | ELM327 adapter, Smart cars | not comparable | No, title from search \| |
| https://vagcom.com.ua/clauses/nabory-pid-dlya-prilozheniya-torque/ | Russian (Ukraine) | PID sets for Torque | not checked | No, title from search |
| https://github.com/Siogun0/CarScannerToTorquePro | Russian/English | Converter from Car Scanner CSP to Torque csv | n/a | No |
| https://github.com/shlyahten/CVT | Russian/English | Mitsubishi Lancer X CVT temperature monitor app | not comparable | Yes, README read \| |
| https://www.carscanner.info/custompids/ | Russian/English | How to make Car Scanner custom PIDs | n/a | Yes |
| https://carmasters.org/topic/1371-torque/page/2/ | Russian/Ukrainian | Torque thread, automotive masters forum | Not checked | No \| |
| http://www.fiatforum.bg/archive/index.php/t-104805.html | Bulgarian | Fiat Torque Pro with ELM327 USB, wrong data | not comparable | No, title from search \| |
| https://forum.vwclub.bg/viewtopic.php?f=88&t=491213 | Bulgarian | VW live data, ELM327 or other | not comparable | No, title from search \| |
| https://skodaclub.bg/forum/topic/47521-elm327-torque/ | Bulgarian | Škoda Octavia 2 ELM327 + Torque | not comparable | No, title from search \| |
| https://club.autohome.com.cn/bbs/thread/8147b5e091d2a759/42931554-1.html | Chinese | Toyota CAN bus incl. Camry | nothing comparable | Yes |
| https://club.autohome.com.cn/bbs/thread/e48814e3132935d3/106797577-1.html | Chinese | Camry hybrid 2021 (XV70) gearbox oil temp | nothing comparable | Yes |
| https://github.com/mival/carscanner-manual | Czech | Car Scanner manual and Škoda Octavia Torque csv files | not comparable | Yes, one file read (12 PIDs) \| |
| https://www.c5club.cz/diskuze/diagnostika-software-navigace/2630206-adapter-elm327-torque-apod-applikace/ | Czech | Citroën C5 ELM327 and Torque apps | not comparable | No, title from search \| |
| https://www.ford-focus.cz/forum/viewtopic.php?t=34725&start=900 | Czech | Ford Focus ELM327 + elmconfig, 60+ pages | not comparable | No, title from search \| |
| https://www.honda-club.cz/forum/viewtopic.php?p=1213730 | Czech | Honda 1.6 i-DTEC DPF monitoring over ELM327 | not comparable | No, title from search \| |
| http://www.meganeclub.nl/fora/index.php?topic=18002.0 | Dutch | Renault Megane oil temperature in ELM327/Torque | not comparable | No, title from search \| |
| https://forum.lexusforum.nl/threads/oliedruk-en-olie-temperatuur-meter.179157/ | Dutch | Lexus oil pressure and oil temperature gauge | unknown | No, title from search \| |
| https://github.com/NewspeedyNL/PidLane | Dutch | many makes incl. Toyota (from OBDb) | nothing beyond OBDb | Yes, partly |
| https://toyotahybrideforum.nl/viewtopic.php?t=3135&start=135 | Dutch | OBDKey on Toyota hybrids, 10+ pages | unknown | No, title from search |
| https://www.audiforum.nl/forum/techniek/vag-com/59043-android-applicatie-torque.html | Dutch | Audi Torque Android app | not comparable | No, title from search \| |
| https://auto-diagnostics.info/tocom | English | ToCOM Toyota/Lexus/Scion diagnostic program | no addresses | Yes, read; names only |
| https://clublexus.com/forums/es-6th-gen-2013-2018/992786-torque-app-settings-for-at-temperature.html | English | Lexus ES 7E1 2182 AT temp with formula | have | Yes, 1 PID in text \| |
| https://community.autopi.io/t/hyundai-kona-ionic-ev/723 | English | Kona/Ioniq EV PIDs for AutoPi | n/a | No \| |
| https://docs.google.com/spreadsheets/d/170B2vGlnXKNjIKXPrC6po_4HUEVRe40OthNOUJYHLLI/edit | English | NHP10 Prius C / Aqua custom PIDs for Torque (Nov 2012) | unknown | Partly; only the change log tab loaded |
| https://docs.google.com/spreadsheets/d/1Mmlb-SHATQBuTa_3tORdKQatSbvdIouEdMZcasXJghk | English | Prius ZVW30 custom PIDs for Torque | Not checked | Partly (only change log loaded) \| |
| https://docs.google.com/spreadsheets/d/1XfML_Rco29MDkUfYrssnC9WVi1eSZK5ivH6upvF-cpE | English | Prius 2004-2009 | not checked | No, title from search \| |
| https://euro.lexusownersclub.com/forums/index.php?/topic/40923-torque-pro-pids/ | English | Lexus (Europe) | not checked | No, title from search |
| https://forum.hptuners.com/showthread.php?94196-knock-feedback-amp-KCLV | English | Toyota knock feedback / KCLV 7E0 21B2 | 7E0 21B2 already have | No \| |
| https://forum.ih8mud.com/threads/100-series-and-lx470-pids-odb2-gauges.986326/page-2 | English | Land Cruiser 100 / LX470 21D9 trans temp | have 21D9 | Yes, 2 PIDs in text \| |
| https://forum.ih8mud.com/threads/200-series-obd-pids-for-atf-temp.1070270/ | English | Toyota Land Cruiser 200 | have (7E1 21D9, 7E1 2182) | Read \| |
| https://forum.ih8mud.com/threads/anyone-know-the-pid-for-trans-temp.900459/ | English | Toyota Land Cruiser 200 | have (7E0 2182, 7E0 2101, 7E1 2182) | Read \| |
| https://forum.ih8mud.com/threads/custom-pid-for-1kd-ftv-injector-feedback-car-scanner-torque.1384815/ | English | Land Cruiser 150 1KD-FTV injector feedback request | not comparable | Yes, 0 PIDs, question with no answer \| |
| https://forum.ih8mud.com/threads/torque-pro-custom-pids-for-transmission-temps.1213468 | English | Torque Pro custom PIDs for transmission temps (Land Cruiser) | unknown | No, title from search \| |
| https://github.com/DaSonOfPoseidon/OBDCracker/issues/96 | English | Toyota Camry 2014 | none | Read (stored copy) |
| https://github.com/JejuSoul/OBD-PIDs-for-HKMC-EVs | English | Hyundai/Kia EVs | n/a | No \| |
| https://github.com/OBDb (all 70 Toyota, Lexus and Scion repos) | English | every Toyota, Lexus and Scion model OBDb has | 213 NEW, 75 meaning-new at scanned addresses, 29 new header, 50 in NOT_WORKING | Yes, downloaded and compared |
| https://github.com/OBDb/Lexus-ES | English | Lexus ES (Camry platform) | 130 already have; 4 in your NOT_WORKING | Yes, compared \| |
| https://github.com/OBDb/Lexus-ES-300h | English | Lexus ES 300h (Camry Hybrid platform) | 46 NEW + 22 new-header | Yes, compared \| |
| https://github.com/OBDb/Lexus-UX | English | Lexus UX | 44 NEW + 17 new-header + 2 meaning-new | Yes, compared \| |
| https://github.com/OBDb/Toyota | English | Toyota make-wide (shared by all Toyota models) | 162 NEW + 75 meaning-new for addresses you scanned; new headers 745, 747, 7D2, 7E2, 7E3 | Yes, compared |
| https://github.com/OBDb/Toyota-Avalon | English | Avalon (Camry platform) | All 152 already in your set | Yes, compared \| |
| https://github.com/OBDb/Toyota-C-HR | English | C-HR | 37 NEW + 14 new-header | Yes, compared \| |
| https://github.com/OBDb/Toyota-Camry | English | Toyota Camry (all gens) | Baseline (what you have) | Yes, downloaded |
| https://github.com/OBDb/Toyota-Camry-Hybrid | English | Camry Hybrid | 56 NEW + 22 new-header (mostly hybrid ECUs 7D2, 7E2, 747) | Yes, compared \| |
| https://github.com/OBDb/Toyota-Corolla | English | Corolla | 64 NEW + 23 new-header | Yes, compared \| |
| https://github.com/OBDb/Toyota-Crown | English | Crown | 31 NEW + 13 new-header | Yes, compared \| |
| https://github.com/OBDb/Toyota-Grand-Highlander | English | Grand Highlander | 32 NEW + 15 new-header | Yes, compared \| |
| https://github.com/OBDb/Toyota-Highlander | English | Highlander | 28 NEW (7D2) + 13 new-header | Yes, compared \| |
| https://github.com/OBDb/Toyota-Prius | English | Prius | 57 NEW + 17 new-header | Yes, compared \| |
| https://github.com/OBDb/Toyota-RAV4 | English | RAV4 2019+ (same A25A engine family) | 208 already in your set, 1 meaning-new | Yes, compared \| |
| https://github.com/OBDb/Toyota-Sienna | English | Sienna | 28 NEW + 13 new-header + 1 meaning-new | Yes, compared \| |
| https://github.com/OBDb/Toyota-Tacoma | English | Tacoma | 5 NEW (747) | Yes, compared \| |
| https://github.com/OBDb/Toyota-Tundra | English | Tundra | 30 NEW + 15 new-header | Yes, compared \| |
| https://github.com/OBDb/Toyota-Venza | English | Venza | 42 NEW + 16 new-header | Yes, compared \| |
| https://github.com/allhusen/glitchshift | English | ATF temp PID observations by model, incl. Camry 2018-2024 (701 221627) | Already have 701 221627 | Yes \| |
| https://github.com/allhusen/glitchshift/blob/main/web/profiles/japan.js | English | ATF temp PID per model; Camry 2018-2024 = 701 221627 | Already have | Yes \| |
| https://github.com/chintito4ever/vehiclehub-wican-profiles | English | Toyota Camry 2020 XSE (gas) WiCAN profile | Nothing new: 7C4 2122 and 701 221627 already have | Yes, read file |
| https://github.com/gerdbremer/Prius-gen2-torque-PIDs | English | Prius NHW20 | to check | No \| |
| https://github.com/ieepirzy/hudson | English | 2AZ-FE Camry/RAV4 2006-2011 | 7E0 2110 and 21D9 already have; 22 01xx IDs unproven | Yes |
| https://github.com/kutasg/Prius-gen1-torque-PIDs | English | Prius NHW11 | to check | No \| |
| https://github.com/meatpiHQ/wican-fw/discussions/509 | English | Toyota RAV4 Hybrid 2020 | have (7C0 221022 fuel level) | Read \| |
| https://github.com/miskibin/obd2-dashboard/blob/main/docs/research-multibrand-extended-pids.md | English | many makes, Toyota section | 21 51, 21 82, 22 1002 and hybrid 1F5B/1F9A/10B2 rows come from OBDb; nothing new | Yes |
| https://github.com/proatwork/toyota-1kd-ftv-obd2-pids | English | Prado J150 1KD-FTV/A750F, every value the ECUs expose | to check | No \| |
| https://github.com/rogerneumann/autovakt | English | App with Toyota profiles incl. camry.json | have (standard mode 01 only) | Yes, camry.json read |
| https://gmtnation.com/forums/threads/more-pids-for-torque-app.20176/ | English | GM trucks Torque PIDs (17+ pages) | n/a | No \| |
| https://ls1tech.com/forums/pcm-diagnostics-tuning/1353121-list-pids-ls1-cars.html | English | GM LS1 PID list | n/a | No \| |
| https://pelican.clutch.engineering/scanning/extended-pids/ | English | all OBDb makes | n/a | Yes |
| https://priuschat.com/goto/post?id=2966524 | English | Complete List of Toyota OBD2 Parameter IDs (Gen3 Prius) | none | Yes |
| https://priuschat.com/posts/3582276 | English | Corolla Touring Sports hybrid (EU) custom PIDs; list in attached txt | not comparable | Yes, 0 PIDs in text; list only in an attachment \| |
| https://priuschat.com/threads/corolla-ts-hybrid-custom-torque-pids.253928/ | English | Corolla TS hybrid | not checked | No, title from search |
| https://priuschat.com/threads/gen-iv-prius-prime-custom-pids-for-torque-app.176099/ | English | Prius Prime gen 4 | not checked | No, title from search \| |
| https://priuschat.com/threads/gen2-prius-custom-pids-for-torque-android-app-with-formulas.95370/ | English | Prius gen 2 | not checked | No, title from search \| |
| https://priuschat.com/threads/geniii-prius-custom-pids-for-torque-app.98693/ | English | Prius gen 3 | not compared (zip not readable to me) | Yes, first post |
| https://scithings.id.au/OBD_PID.pdf | English | 2019 RAV4 hybrid custom PID notes | none | Yes |
| https://torque-bhp.com/community/main-forum/2016landcruiser-200-trans-temp-pid/ | English | Land Cruiser 200 2016+ | not checked | No, title from search |
| https://torque-bhp.com/community/main-forum/camry-pid-transmission-temp-sensor/ | English | 2010 Camry 4-cyl | 21D9 and 2182 already have | Yes |
| https://torque-bhp.com/community/main-forum/guide-for-pid-csv-file/ | English | Torque official forum: PID csv guide and shared files | Not checked | No \| |
| https://torque-bhp.com/community/main-forum/help-with-tacoma-transmission-temp/ | English | Tacoma | not checked | No |
| https://www.audizine.com/threads/torque-non-standard-pids.920460/ | English | Audi non-standard Torque PIDs | n/a | No \| |
| https://www.aulro.com/afvb/archive/index.php/t-268467.html | English | Land Rover custom PIDs for Torque | n/a | No \| |
| https://www.berlingoforum.com/post-113966.html | English | Citroen Berlingo 1.6HDi Torque PIDs | n/a | No \| |
| https://www.camryforums.com/forum/general-tech-8/transmission-temperature-obdii-port-50389/ | English | Toyota Camry 2014.5 2.5L | have (21D9, 2182) | Read |
| https://www.civicx.com/forum/threads/pids-for-torque-torque-pro.23291/ | English | Honda Civic X Torque PIDs | n/a | No \| |
| https://www.clublexus.com/forums/rx-3rd-gen-2010-2015/896807-need-help-with-reading-transmission-temperature-from-obd2.html | English | Lexus RX 2010-2015 ATF temp | have (2182, 21D9) | Yes, 5 PID entries in text |
| https://www.f150gen14.com/forum/threads/torque-pro-custom-pids.14061/ | English | F-150 Gen14 Torque PIDs | n/a | No \| |
| https://www.f150lightningforum.com/forum/threads/f150-lightning-torque-app-and-pid-list.28216/ | English | F-150 Lightning PID list | n/a | No \| |
| https://www.ford-trucks.com/forums/1322163-updated-torque-pids.html | English | Ford Super Duty Torque PIDs (15+ pages) | n/a | No \| |
| https://www.gr-zoo.com/threads/pids-reverse-engineered-revisited.186/ | English | GR Yaris reverse-engineered PIDs on 700, 7C0, 7D0, 7B1 | 9 you have; 700 221F87 MAP, 221BE1, 221F07 are new meanings at an address you scanned; 7C0 221023 is in NOT_WORKING | Yes, 13 PIDs in text \| |
| https://www.insideevsforum.com/community/threads/torque-pro-on-the-kona-overview-and-setup-for-interested-owners.6970/ | English | Hyundai Kona EV Torque PIDs | n/a | No \| |
| https://www.lexusownersclub.co.uk/forum/topic/117898-obd2-pids/ | English | Lexus RX hybrid | 7E2 21C3 MG1 inverter temp: NEW to you (hybrid ECU) | Yes |
| https://www.newhilux.net/forum/viewtopic.php?p=455737 | English | Hilux/Prado 1GD: 7E0 mode 21 ATF temp, gear, DPF, injector corrections | 7E0 2182/2185 already have; 213D/2138 meaning new (diesel) | No (cited by parhipov/OBDScanner) \| |
| https://www.priuschat.com/goto/post?id=2775394 | English | PIDs for 2018 Camry LE Hybrid; points to Hybrid Assistant | none posted | Yes |
| https://www.priuschat.com/goto/post?id=2872762 | English | 2018 Camry LE Hybrid PIDs request; Lexus ES300h PID zip attached | Not checked (zip not readable) | Yes |
| https://www.siennachat.com/threads/torque-pro-pid-to-display-transmission-temp.69610/ | English | Sienna Torque ATF temp PID | not checked | No, robots.txt unreachable \| |
| https://www.siennachat.com/threads/transmission-temperature-without-dealer-scanner.77419/ | English | Sienna ATF temp without dealer scanner | not checked | No, not read (same site) \| |
| https://www.tacomaworld.com/threads/custom-pids-for-torque-pro-app.438689/ | English | Tacoma custom PIDs for Torque Pro (ATF temps 7E0 2182 etc.) | Not checked | No \| |
| https://www.tacomaworld.com/threads/tech-question-pid-values-for-veepeak-transmission-temperture.730670/ | English | Toyota Tacoma 2016 and 2021, Tundra 2020 | have (701 221627, 221628) | Read |
| https://www.tacomaworld.com/threads/transmission-fluid-temperature-pids-for-torque-pro-and-now-apple.513531/ | English | Tacoma ATF temp PIDs; page 10 lists 221627 and 221628 on header 701 | 701 221627/221628 already have | Yes, page 10 \| |
| https://www.tacomaworld.com/threads/transmission-fluid-temperature-pids-for-torque-pro-and-now-apple.513531/page-3 | English | Tacoma 701 221627 and 221628 transmission temps with formula | have | Yes, 2 PIDs in text \| |
| https://www.toyota-4runner.org/5th-gen-t4rs/154351-5th-gen-extended-pids-torque-app.html | English | Toyota 4Runner 5th gen | not checked (no codes in text) | Read |
| https://www.toyota-4runner.org/engines-suspension-wheels-tires-audio-accessories/146434-trying-make-sense-t4r-obd-can-pid-codes.html | English | Toyota 4Runner 3rd to 5th gen | have (21D9, 2182, 2101) | Read |
| https://www.toyota-4runner.org/threads/finding-custom-pid-info-for-torque-app-how.198131/ | English | 4Runner 5th gen custom PIDs for Torque | have (2182) | Yes, 1 PID in text |
| https://www.toyotanation.com/threads/torque-pro-custom-pids.1645034/ | English | Torque Pro Custom PIDs (Toyota) | Not checked | No, site turned fetch away \| |
| https://www.toyotanation.com/threads/transmission-temp-pid-for-torquepro.1716419/ | English | Transmission temp PID for Torque Pro | unknown | No, title from search \| |
| https://obd2australia.com.au/auto-transmission-temperature-pids/ | English (Australia) | 13 brands, 12 Toyota entries incl. Camry, Hilux, Prado, LC100/200, FJ | Toyota: have, except 700 221AAA (in NOT_WORKING) | Read |
| https://obd2australia.com.au/obd2-pids/ | English (Australia) | Many brands; 15 Toyota entries (2016+ diesel, Land Cruiser, Prado, Hilux) | Toyota: have, except 7E0 2138 (DPF soot load, diesel; address scanned but unnamed in repo) and 700 221AAA (in NOT_WORKING) | Read (first 100,000 characters) \| |
| https://www.team-bhp.com/forum/technical-stuff/125767-obd2-parameter-ids-pids-what-they-mean.html | English (India) | OBD2 PIDs and what they mean | unknown | No, title from search \| |
| https://www.team-bhp.com/forum/technical-stuff/20803-obd-board-diagnostics-indian-cars-47.html | English (India) | OBD for Indian cars, 47+ pages | unknown | Yes, 0 PIDs in text; links to other pages |
| https://n-cars.net/forums/threads/i-finally-found-the-oil-temperature-pid.8469/page-2 | English (Korean cars) | Hyundai N oil temperature PID | not comparable | No, title from search \| |
| https://2m.lt/blog/reverse-engineering-pids/ | English (Lithuania) | Toyota GR Yaris | 15 have, 1 in NOT_WORKING (7C0 221023), 3 addresses scanned but unnamed in repo: 700 221F87 (named Intake Manifold Absolute Pressure, no formula), 700 221BE1, 700 221F07 (both unnamed) | Read |
| https://www.gr-yaris.co.uk/threads/reverse-engineering-pids.4680/page-8 | English (UK) | Toyota GR Yaris | not checked | Blocked (paywall redirect) \| |
| https://github.com/Zariweya/OBD-PIDs-for-HKMC-EVs | English/Korean | Hyundai/Kia EV PIDs | not comparable | No, from search \| |
| https://github.com/spidero/obdruid | English/Polish | Toyota (40 OBDb repos merged) | nothing beyond OBDb (it is converted from OBDb) | Yes |
| https://alflash.com.ua/OBDII/PIDs.pdf | English/Ukrainian site | Toyota/Lexus generic OBD items with Toyota names | none | Yes |
| https://alflash.com.ua/RX/ScannerPID.pdf | English/Ukrainian site | Toyota Live Data by scan tool display | Not checked | No \| |
| http://www.amperiste.fr/article/OBD-ELM327-torque-observer-Volt-Ampera | French | Chevrolet Volt/Opel Ampera PIDs in Torque | not comparable | No, title from search \| |
| https://forum.hardware.fr/hfr/Discussions/Auto-Moto/interfaces-diagnostics-automobiles-sujet_100586_32.htm | French | OBD interfaces and software, ELM327, 30+ pages | unknown | No, title from search \| |
| https://github.com/jazalizil/toyotaobd | French | Toyota and Lexus 2008+, hybrids (7E2, 7D2, 747) | not checked | Partly (README from stored copy; repo no longer reachable) |
| https://opel-mokka.forumpro.fr/t1875-tuto-1-6-cdti-surveiller-l-etat-de-son-fap-avec-torque-pro | French | Opel Mokka 1.6 CDTi DPF in Torque Pro | not comparable | No, title from search \| |
| https://www.208gti.fr/archive/index.php/t-6050.html | French | Torque Pro on Peugeot 208 GTi | not comparable | No, title from search \| |
| http://www.priusfreunde.de/portal/index.php?Itemid=117&catid=13&func=view&id=173950&option=com_kunena | German | Prius, Auris/Yaris hybrid | not checked | No, the site's robots rules block my fetch |
| https://amaroker.de/forum/thread/4581-obd-torque-pro-tipps-und-tricks/ | German | VW Amarok Torque tips | not comparable | Yes, 0 PIDs in text \| |
| https://forum.gps-laptimer.de/viewtopic.php?t=1364 | German | Oil temp PID for GT86/FR-S/BRZ | unknown | No, title from search \| |
| https://peugeottalk.de/index.php?thread%2F4887-suche-torque-pro-pid-liste= | German | Request for a Torque PID list, Peugeot 308 II | not comparable | No, title from search \| |
| https://www.goingelectric.de/forum/viewtopic.php?p=1771702 | German | Hyundai/Kia EV PIDs (German EV forum) | n/a | No \| |
| https://www.mondeomk3.de/index.php/Thread/15858-Anleitung-DPF-Temperatur-und-Differenzdruck-in-Torque-einstellen/ | German | Ford Mondeo DPF temperature and pressure in Torque | not comparable | No, title from search \| |
| https://www.motor-talk.de/forum/interessanter-ansatz-obd-mit-smartphone-app-torque-t3061967.html?page=17 | German | mixed makes, Torque app | not checked | No |
| https://www.motor-talk.de/forum/torque-pro-pid-editor-t4797004.html?page=3 | German | Torque Pro PID editor, many cars | unknown | No; motor-talk's robots rules block my fetch |
| https://www.motor-talk.de/forum/zusaetzliche-messwerte-ueber-obd-auslesen-pid-torque-app-golf-vi-t4687506.html | German | Extra OBD values with Torque, Golf VI | not comparable | No; robots rules block my fetch \| |
| https://www.priusfreunde.de/portal/index.php?option=com_kunena&Itemid=117&func=view&catid=80&id=252328 | German | Which Torque values make sense (Prius) | unknown | No; robots rules block priusfreunde.de \| |
| https://www.priusfreunde.de/portal/index.php?option=com_kunena&Itemid=117&func=view&catid=80&id=642945 | German | Toyota hybrids, maker-specific diagnosis | not checked | No, robots rules block my fetch |
| https://github.com/SenseiIssei/Caruspex | German/English | Toyota and Lexus about 2016+ (opendbc, passive CAN listening) | different kind: broadcast CAN messages, not request PIDs | Yes, partly |
| https://forum.4troxoi.gr/comment/3209947 | Greek | LPG cars (from an ELM327 search) | not comparable | No, title from search |
| https://carsforum.co.il/topic/452933-%D7%97%D7%99%D7%91%D7%95%D7%A8-%D7%9C%D7%9E%D7%97%D7%A9%D7%91-%D7%A8%D7%9B%D7%91-torque-application/ | Hebrew | Connecting to the car computer + Torque app | unknown | No, title from search |
| https://carsforum.co.il/topic/462213-%D7%A9%D7%99%D7%9E%D7%95%D7%A9-%D7%91%D7%9E%D7%9B%D7%A9%D7%99%D7%A8-elm327-obd-ii/ | Hebrew | Using an ELM327 OBD II device | unknown | No, title from search \| |
| http://mondeo.hu/index.php?topic=61.3850 | Hungarian | Ford Mondeo diagnostics, very long thread | not comparable | No, title from search \| |
| https://forum.toyotaclub.hu/index.php?topic=1292.45 | Hungarian | Torque real-time engine data over ELM327 (Toyota) | unknown | No, title from search |
| https://forum.toyotaclub.hu/index.php?topic=185.120 | Hungarian | Toyota diagnostic tool (OBD) | unknown | No, title from search \| |
| https://logout.hu/tema/re_autodiagnosztika_a_gyakorlatban/hsz_301-350.html | Hungarian | Car diagnostics in practice | unknown | No, title from search \| |
| https://forum.clubalfa.it/threads/elm327-diagnosi-fai-da-te-e-accenni-e-spiegazione.81448/page-46 | Italian | Alfa ELM327 DIY diagnostics, 46+ pages | not comparable | No, title from search \| |
| https://www.toyotaclubitalia.it/threads/obd2-torque.49604/ | Italian | OBD2 + Torque, Toyota diesel DPF | not comparable | Yes, 0 PIDs in text \| |
| https://www.toyotaclubitalia.it/threads/pid-chiusura-centralizzata.80783/ | Italian | PID for central locking (Toyota) | unknown | No, title from search \| |
| https://minkara.carview.co.jp/summary/13262/61356/ | Japanese | Torque Pro PID explanations part 2 | unknown | No, title from search \| |
| https://minkara.carview.co.jp/userid/1437359/car/1370504/2440223/note.aspx | Japanese | Toyota 86 oil temp with Torque | not comparable | Yes, codes only in screenshots \| |
| https://minkara.carview.co.jp/userid/1505826/car/1107290/2009991/note.aspx | Japanese | Toyota Aqua Torque setup: SOC and battery current | not comparable | Yes, 0 full PIDs; author says the data came from an overseas fan site and won't publish it \| |
| https://minkara.carview.co.jp/userid/221146/car/1774199/3550341/note.aspx | Japanese | Torque Pro multimeter, Toyota 86 ZN6 | Not checked | No \| |
| https://minkara.carview.co.jp/userid/2485848/car/2021941/3747677/note.aspx | Japanese | Toyota Aqua outside temp and fuel level | not comparable | Yes, codes only in screenshots \| |
| https://minkara.carview.co.jp/userid/2518503/blog/42244499/ | Japanese | Subaru Levorg | n/a | Yes |
| https://minkara.carview.co.jp/userid/3193088/blog/44917604/ | Japanese | Torque Pro PID explanations (Mazda CX-5 diesel) | n/a (no codes) | Yes \| |
| https://cafe.daum.net/_c21_/home?grpid=v5ZP | Korean | Korean car cafe from a Torque PID search | unknown | No, title from search |
| http://toyotaclub.lt/forumas/index.php?topic=1099.30 | Lithuanian | Toyota diagnostic cable | unknown | No, title from search |
| https://autogidas.lt/auto-forumas/paieska/elm327 | Lithuanian | ELM327 topics on autogidas | unknown | No, title from search \| |
| https://forum.toyotaklub.org.pl/index.php?topic=17739.0 | Polish | Toyota automatic gearbox oil level and shifting | unknown | No, title from search |
| https://tlc.org.pl/viewtopic.php?t=20133 | Polish | Land Cruiser A/T oil temperature | unknown | No; site returned an error |
| https://www.elektroda.pl/rtvforum/topic2560791.html | Polish | OBD2 live data terminology | not a PID list | No |
| https://www.elektroda.pl/rtvforum/topic3094663.html | Polish | ELM327 / Torque PID topic | unknown | No, title from search |
| https://citroenclube.com.br/forum/viewtopic.php?t=2840&start=15 | Portuguese (Brazil) | OBD-II on Citroën | not comparable | No, title from search \| |
| https://github.com/HerculesSP/obd-br | Portuguese (Brazil) | Brazilian OBD tool with example PIDs | not comparable | Yes, example file has 4 rows \| |
| https://www.4x4brasil.com.br/forum/toyota/161211-scanner-digital-elm327-numa-sw4-97-funciona.html | Portuguese (Brazil) | ELM327 on a 1997 Toyota SW4 | not comparable | No, title from search \| |
| https://github.com/gdincu/DaciaLodgy-K9K-OBD2-PIDs | Romanian | Dacia Lodgy K9K PIDs | not comparable | Yes, read file |
| https://github.com/gdincu/HyundaiElantraCN7_OBD2_PIDs | Romanian | Hyundai Elantra CN7 PIDs | not comparable | Yes, file downloaded (152 lines) \| |
| https://foro.toyobaru.es/index.php?topic=957.0 | Spanish | GT86 oil temperature: 7E0 2101 A-40, 7C0 2129 A/2 fuel level | 7E0 2101 not in Main | Yes, 3 PIDs in text |
| https://forocoches.com/foro/showthread.php?page=2&t=2122649 | Spanish | Torque app official thread, mixed makes | not checked | No |
| https://www.alfistas.es/foro-alfistas/threads/torque-pro-elm327.31855/ | Spanish | Alfa Romeo Torque Pro + ELM327 | not comparable | No, title from search \| |
| https://www.clubtoyota.es/viewtopic.php?t=17832 | Spanish | OBDII reader, Torque and the ECU (Toyota) | unknown | No; site returned an error |
| https://foro.club-toyota.com.ar/viewtopic.php?t=1539 | Spanish (Argentina) | OBD2 gadgets, Club Toyota Argentina | unknown | No; site returned an error \| |
| http://www.mitsubishiclubsweden.se/forum/viewtopic.php?f=40&t=25544 | Swedish | Mitsubishi OBD2/ELM327 | not comparable | No, title from search |
| https://community.headlightmag.com/index.php?topic=56467.0 | Thai | gearbox oil temp, Nissan | n/a | Yes |
| https://github.com/hakandinger/Renault-Nissan-PID-Set | Turkish | Renault/Nissan K9K DPF PID set | not comparable | Yes, read file |
| https://e-diag.com.ua/ua/a389059-nabory-pid-dlya.html | Ukrainian | 70 Torque csv sets for about 29 brands, 6 Toyota (Axio, Corolla 2.0D, Passo, Prius, Sienta ABS, Vitz) | unknown | Yes, page read; csv files hosted on vagcom.com.ua came back as binary I can't read |
| https://motorstate.com.ua/ua/info/prohramy-diahnostyky-instruktsiyi-k-line-409-elm327-avtokom-delphi-chast1 | Ukrainian | Diagnostic software guide | n/a | No, title from search \| |
| https://oto-hui.com/threads/camry-2010-loi-c2126.58030/ | Vietnamese | Camry 2010 fault code C2126 | not comparable | No, title from search |
| https://www.otofun.net/threads/co-bac-da-lap-thiet-bi-nay-o-viet-nam-chua-a.656766/unread | Vietnamese | OBD device question (otofun) | not comparable | No, title from search |

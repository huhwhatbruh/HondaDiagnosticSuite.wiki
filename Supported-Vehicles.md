# Supported vehicles

> [!IMPORTANT]
> **Every Honda is supported.** hondascan is a generic Honda diagnostic scanner: it supports all Honda vehicles that speak the
> diagnostic protocols it covers, and it finds a car's control units by asking for them instead of checking a list of models.
> The table below is only what has been **tested on real cars** so far; a car that is not listed is untested, not unsupported.

"Confirmed" means it was run on a real car and the results were checked; "Partial" means some systems were read and others were not;
"Reported" means a user's report, written by them or sent by the app's [opt-in sharing](Privacy), says it was read, and the values have not been checked.
Reports fill this table in.

| Vehicle | Engine | Adapter | What works | Status |
|---|---|---|---|---|
| 2015 Honda Accord | 2.4 L (K24W1), CVT | GODIAG GD101, J2534 mode | Scan (engine/CVT, SRS, meter), trouble codes, freeze frame, emissions readiness, live data, recorded drives | **Confirmed** |
| 2014 Honda Odyssey | 3.5 L V6, automatic | GODIAG GD101, J2534 mode | Engine, transmission, ACM, airbags and camera were read: trouble codes, live data and two recorded drives of about 1 hour 45 minutes each (version 0.8.1). ABS/VSA, power steering and the instrument cluster did not answer | **Partial** |
| 2015 Honda Accord | | ELM327 | Engine, CVT, tyre pressure, ABS, power steering, airbags, instrument cluster and gateway answered; trouble codes and data were read with no failed reads in one session of about 17 minutes (version 0.8.1, macOS) | Reported |
| 2018 Honda CR-V | | ELM327 | Engine, CVT, ABS, power steering, airbags and instrument cluster answered, plus one control unit the app could not identify; trouble codes and data were read, with under 1% of reads failing (version 0.8.1, Linux) | Reported |
| 2017 Honda CR-V Touring (RW2, US) | 1.5 L turbo, CVT | OBDLink EX (ELM327 v1.4b, FTDI) on macOS (`elm:`) | 10 control units answered including PGM-FI, CVT, E-DPS (real-time AWD), ABS, power steering, airbags, instrument cluster, gateway and IDAS (`0xB0`); one more unit (`0x2B`) answered without matching a rule; codes and live data were read in the app (7,597 good reads, 38 rejected data groups, 0 unanswered in one session; version built from source at `ca33524`, macOS 27.3). One confirmed IDAS code `B2A60-99` (multipurpose camera alignment out of automatic correction range) persisted after a user-run `clear IDAS`; IDAS history groups `A860`/`A861` refused with NRC `0x22` ([report](https://github.com/huhwhatbruh/HondaDiagnosticSuite/issues/29)) | Reported |
| 2018 Honda Fit/Jazz (UK) | 1.3 L i-VTEC | XHorse M-VCI clone | Engine, ABS, power steering, airbags, instrument cluster and camera were found; trouble codes and live data were read (version 0.8.1, macOS, [report](https://github.com/huhwhatbruh/HondaDiagnosticSuite/issues/15)). Recorded drives not tried. The adapter had to be plugged in before the app was started; fixed in 0.8.2 | Reported |
| 2015 Honda Fit (JDM) | 1.3 L (L13B), CVT | XHorse M-VCI clone (`mvci:`) | CVT/EVPS/PGM-FI, power steering, airbags, instrument cluster and BBC were found; no stored trouble codes; live data (470 values), self-tests and a 38-minute drive (16.5 km, 35.7 mpg US) were read, with 7 failed reads of 13,588 (version 0.10.0, Ubuntu 26.04.1, [report](https://github.com/huhwhatbruh/HondaDiagnosticSuite/issues/21)). ABS/VSA (0x28) did not answer the all-ECU wakeup or any `abs-probe` step; VIN is `UNKNOWN` because the car returned a JDM chassis number. Two follow-up 0.11.0 drives on the same car (9 and 12.5 minutes, issue [#27](https://github.com/huhwhatbruh/HondaDiagnosticSuite/issues/27)) again had 0 stored codes and kept completing self-tests (CVT 27 down to 10 then 7; engine 33 down to 9 then 7), while ABS/VSA (0x28) and TPMS (0x26) still sent no frames; `abs-probe` on 0.11.0 still printed EPS `22 4800` silent in its last step even though EPS answered that same multi-frame read during both session scans | Reported |
| 2020 Honda Clarity Fuel Cell | | ELM327 | 15 control units answered including PGM-FI, transmission (EAT), ABS, power steering, airbags, instrument cluster, IDAS, AVAS, fuel-cell controllers and gateway; trouble codes and live data were read over four sessions (5,649 reads ok, 15 failed; some systems returned NRC 0x11 on `19 02 FF`; version 0.8.3, Windows) | Reported |
| 2022 Honda Civic | | ELM327 | Engine, ABS, parking brake, power steering, airbags, instrument cluster, IDAS, camera and gateway answered; trouble codes and data were read with no failed reads over five sessions (version 0.8.1, macOS) | Reported |
| 2003 Honda Element AWD | 2.4 L 4AT | VAG KKL (FTDI) with the source `pat-session` probe | Read-only PAT (A/T, DIAG-H row 133): A/T ID `2803010100` = EAT-P018, B5/B6 data list, INFO72 ID, full B5 selector sweep P/R/N/D/D-OFF/2/1/P (16/16 replies matched, O/D OFF sets `AINDOD_B`), 0x21 ATF temperature candidate (16/49/67 °C across three thermal captures; independent thermometer pending), HC23/HC24 probes (`0x60`/`0x61` and neighbors `0x22`/`0x72`/`0x25`/`0x75` returned valid empty replies; `0x62` repeated a stored-snapshot-style record matching a P0420 freeze frame, origin unverified), and HC30-HC39 probes (`0x70`/`0x74`/`0xFE`/`0xFF` returned valid empty replies; `0x12` returned dynamic 20-byte payloads with big-endian NEW/Nc/NM at offsets 14/16/18 tracking idle engine/mainshaft RPM while Nc and 0x21 VSP stayed zero, with 30 NEB/NEW samples satisfying NEB <= NEW < NEB+50 RPM; B5 byte 5 bit 0x02 `ACC_B` `A/C Clutch` active 0/106 A/C off vs 50/106 A/C on; `0x20` empty at KOEO and warm idle; `0x24`/`0xB0`/`0xC0`/`0xB7` valid empty replies; `0xE1` returned 10 bytes with mapped fields zero and unmapped bytes 8/9 matching B6 `ODOMTR_B` (masked in the public CSV); 0x21 thermal curve 16/29/30/31/44/49/59/61/67/68/69 degC; independent validation pending). Source probe only, not in the desktop app ([issue #20](https://github.com/huhwhatbruh/HondaDiagnosticSuite/issues/20)) | Reported |
| 2013 Honda Civic (FK, EU) | 1.4 L petrol, 6-speed manual | Vgate iCar Pro Bluetooth 3.0 (ELM327) | PGM-FI (`R3R-G010`) and EVPS at 0x10: scan, no stored trouble codes, live data (724 values) and a 95-minute / 46.5 km drive recorded (34,735 reads ok, 45 failed; some data-list groups refused). ABS/VSA (0x28), EPS (0x30), SRS (0x53) and METER (0x60) did not answer the scan or the all-ECU wakeup on this adapter (version 0.11.1, Windows 11, [report](https://github.com/huhwhatbruh/HondaDiagnosticSuite/issues/25)) | Reported |
| 2021 Honda Civic | | ELM327 / GODIAG GD101, J2534 mode | PGM-FI, CVT, ABS, power steering, airbags, instrument cluster, IDAS and gateway answered across four sessions (34,040 reads ok, 61 failed; version 0.8.3, Linux). An earlier ELM327 run (version 0.5.0) had hit `BUFFER FULL` on the engine, transmission and ABS | Reported |
| 2019 Honda Civic Sport Plus | 1.5 L, manual (EU) | ELM327 (Bluetooth) | Some of the data was read (version 0.3.1), not all. A fix for damaged multi-frame replies on ELM327 went into 0.4.0; it has not been re-tested on that car | **Partial** |

Every other Honda is untested, not unsupported. On Hondas from before about 2008 that have no CAN bus, `elm-obd` covers generic
OBD-II on the K-line (trouble codes, VIN, live engine data); it has run only against a simulator, and Honda's own K-line systems are
still incomplete.

## Known limits on the confirmed car

- The scan finds the engine/CVT computer, SRS and instrument cluster. The ABS and EPS stay silent on this car, so they are not readable yet.
- Some live-data groups are refused by the car (these are shown as refused, not as faults).
- Reading the engine computer's memory is refused by the car, so engine-map work uses what the car reports while driving.

## Add your car

Run a scan and open a [vehicle report](https://github.com/huhwhatbruh/HondaDiagnosticSuite/issues/new?template=vehicle_report.md). See
[Contributing a vehicle](Contributing-a-Vehicle).

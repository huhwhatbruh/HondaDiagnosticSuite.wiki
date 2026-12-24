# Adapters

<p align="center"><img src="https://github.com/huhwhatbruh/HondaDiagnosticSuite/wiki/images/rear.jpg" alt="Rear three-quarter view of the car model" width="70%"></p>

An adapter is named with `-a` on the command line (the app has a picker with the same names).

| Name | Hardware |
|---|---|
| `socketcan:can0` | Anything with a Linux SocketCAN driver: candleLight/gs_usb (CANable and many USB-CAN sticks), PEAK, Kvaser, `slcand`-attached serial adapters |
| `slcan:/dev/ttyACM0` | Lawicel/slcan serial adapters directly |
| `j2534:/path/to/lib.so` (Linux), `j2534:NAME` or `j2534:C:\path\device.dll` (Windows) | Any SAE J2534 pass-through device with a library for your system |
| `gd101-j2534` | GODIAG GD101 in J2534 mode, through the project's native Linux driver (**confirmed on a car**) |
| `gd101` | GODIAG GD101 in ELM mode |
| `mvci`, `mvci:/dev/cu.usbserial-XXXX` | XHorse M-VCI (Mini-VCI) cable, opened as raw 29-bit CAN at 500 kbit/s (**run on cars on macOS and Linux**, by contributors; see below) |
| `elm:/dev/ttyUSB0` | ELM327 and compatible clones, STN11xx / OBDLink |
| `elm-obd:/dev/ttyUSB0`, `gd101-obd` | Generic OBD-II on the K-line for older cars: tries ISO 9141-2, then ISO 14230-4 (5-baud, then fast start) and keeps whichever the car answers (**untested on a car**) |
| `elm-obd9141`, `gd101-obd9141` | The same, forced to ISO 9141-2 |
| `elm-kline:/dev/ttyUSB0`, `elm-kline5:/dev/ttyUSB0` | Honda K-line (ISO 14230) through an ELM327, fast or 5-baud start, for `hondascan kwp …` (**only run against a simulator**) |
| `sim` | Built-in simulated car, no hardware |
| `replay:FILE` | Replays a recorded capture, no hardware |

Set-up for each kind (udev rule, serial group, compiler for the GD101's J2534 mode, bringing a SocketCAN interface up) is in the table in [Getting started](Getting-Started).

`hondascan ports` lists the USB serial adapters it can see; `hondascan -a <adapter> adapter` shows the adapter's version
and the car's battery voltage.

## GODIAG GD101

On Linux it works in both modes with no Wine and no Windows driver; on Windows, J2534 mode uses GODIAG's driver package. After using the adapter with the vendor's Windows software,
unplug and replug it before using it here.

## Honda DIAG-H / PAT (source only)

The probe binaries and the immobilizer runner speak Honda's older DIAG-H K-line framing over a USB-to-K-line serial cable (not an ELM327), or a J2534-2 `HONDA_DIAGH` device for `immobi`:

- `diagh-session PORT ROW [--log FILE]` wakes a row, sends one keep-awake and stops it (9600 8N1; rows 1, 2, 3, 14, 17 and 133; row 13 is refused, since one command byte there both reads and clears).

  In HDS's tables the probe's `ROW` number is the system's `system_row` (the `protocol_row` column of `protocol_properties.csv` —
  it is the database row of the module, not `PROTOCOL_TYPE`). Honda's VHONDA library has two physical layers
  (`vhonda_properties.htm`): `DIAG_H` (0), on the Honda-specific DIAG-H line pin (`DIAG_H_PIN`: 1, 3, 8, 9, 11, 12, 13 or 14 default),
  and `ISO_K` (1), on the standard K-line pin 7 at `BAUDRATE` (usually 10400 baud; PAT and PUH use this layer). So `DIAG_H_PIN` not
  listing pin 7 does not mean pin 7 lacks DIAG-H-family modules: `ISO_K` modules are on pin 7. An ELM327 running `ATSP4`/`ATSP5` only
  does ISO 9141-2 / ISO 14230-4 (KWP2000), not VHONDA wake/readout frames, and `BUSINIT:UNABLETOCONNECT` from `kwp` is the ELM327
  failing its own KWP bus initialisation before a service request is sent.
- **Pop-Up Hood (`PUH`, `system_row` 144)** is configured by HDS for `ISO_K` at **10400 baud** on pin 7: `Pop_Up_Hood` (`sub_1830`)
  passes an ISO_K baud of 10400 and no DIAG-H baud to `CM.DetermineSystem`, which sets `PHYSICAL_LAYER = ISO_K` and `BAUDRATE = 10400`
  (`Pop_Up_Hood` also asks *"Can we establish comms with the ISO_K PUH system?"*). Its row-144 messages in HDS's table are wake
  `FE 04 5E A0`, keep-awake `5E 06 00 70 01 2B` and stop `5E 04 D0 CE`. PUH is **not** supported by `kwp` (not KWP2000) or by
  `diagh-session` yet (row 144 is not in its list, and its HDS readout header byte `0x5E` is also its clear command byte, so read and
  clear request forms must be distinguished from a captured tool read before adding one). A serial USB-to-K-line cable (not an
  ELM327 in protocol mode) is the interface class to use for future read-only work; on macOS this source's serial layer also needs
  `IOSSIOSPEED` support added for 10400 baud.
- `hondascan immobi list|read KEY|run KEY|recover --port PORT|j2534:LIB|sim` covers the IMM3 immobilizer/key functions on
  the same DIAG-H link (row 17, module 0xD8), with a strict offline simulator for `--port sim`. `recover` verifies the
  pending record's VIN through the PCM, sends HDS's Cancellation and row-17 stop, and clears an interrupted write's
  pending record. The public source carries no seed/key calculation, so real-car unlocking is unavailable; it has only
  run against the simulator/fake, never on a car.
- `pat-session PORT [--ppid 00,21,B5,B6] [--info72 PPID:PSN:BYTES[,..]] [--all] [--iso9141-init] [--baud 10400]
  [--cycles N] [--interval-ms MS] [--log FILE] [--json]` is a read-only PAT (A/T, row 133) INFO71/INFO72 probe.
  `--iso9141-init` (Linux and Windows, not macOS) performs ISO 9141-2's 5-baud slow init at 0x33 (serial break, 0x55 / key bytes 08 08 or
  94 94 / ~KB2 / 0xCC) and skips the HDS row-133 wake blob for dumb VAG KKL cables; mock-tested only, never on a cable. HDS configures PAT as ISO_K at 10400 baud; it
  separately decodes the HDS EAT-P018 (`28030*0100`) signals on PPIDs `0xB5`/`0xB6`, a derived P/R/N/D/2/1 `Gear selector` line
  from B5's switch/indicator names (the issue #20 selector sweep matched all 16 B5 replies, D with O/D OFF sets `AINDOD_B`),
  and the observed `0x21` ATF temperature
  fields (16/49/67 °C in the GitHub issue #20 thermal captures), printing `ATF temperature: ... degC (sensor ... V)` and an
  unverified `Vehicle speed: ... km/h` from `0x21` VSP. Default PPIDs are `00,21,B5,B6`; `--cycles N --interval-ms MS` polls
  repeatedly for warm-up checks; `--info72` reads the captured `45 07 72 <ppid> <psn> <bytes> <checksum>` form. `0x71`,
  `0xE2` and the neighboring `0x22`/`0x72`/`0x25`/`0x75` HDS layouts stay marked unverified (issue #20 HC24 probed all four
  neighbors and got valid empty replies), as do the speed/gear `0x60`/`0x61`/`0x62` and `0x12` layouts (VNC/VNM km/h,
  NEW/Nc/NM RPM, shift state SO, drive position ATPDRV; a `Transmission:` summary line is printed when they carry data;
  HC23/HC24 got valid empty replies on `0x60`/`0x61`, while `0x62` repeated the same 20-byte record matching the earlier
  P0420 freeze frame, consistent with a stored snapshot, not live data; origin unverified). All 22 `0x62` signals are
  HDS `freeze=1` duplicate rows shared with `0x60`/`0x61`; `tblHipSignal` groups 38 freeze=1 PAT signals (20 of 0x62's),
  none link to an ECU, and no table links 0x62 to P0420/freeze blocks/snapshot data. HC30-HC32 returned dynamic
  20-byte `0x12` payloads on the EAT-P018, with big-endian NEW/Nc/NM at offsets 14/16/18 tracking idle engine/mainshaft
  RPM while Nc and 0x21 VSP stayed zero (independent validation pending; HC33 added 210 `0x12` samples across five Park
  sessions, with `0x62` still matching HC24 and `0x74`/`0xFE` empty). B5 byte 5 bit 0x02 is HDS `ACC_B`, "A/C Clutch"
  (linked to EAT-P018); HC33's 214 B5 replies showed 0/106 active with A/C off and 50/106 with A/C on while all kept the
  Park pattern. HC35 (KOEO Park) added a raw `0x12` frame (ECT 68 degC, zero RPM words; 24 NEB/NEW samples across
  HC28-HC35 satisfy NEB <= NEW < NEB + 50 RPM), an empty `0x20` reply (warm-idle repeat pending), and a 44 degC /
  1.902 V `0x21` thermal point (curve now 16/29/30/31/44/49/67 degC). An unverified `0x20` layout (same shape as `0x70`,
  linked to EAT-P022/P023, with VSP and LCA), `0x24` layout (nine signal-linked fields) and `0xB0`/`0xC0`
  switch/indicator pages (47/31 fields) are decoded for the next probes. The probed `0x70`/`0x74`/`0x12`/`0xFE` layouts
  are also decoded unverified; `0x70`/`0x74`/`0xFE` and `0xFF` returned valid empty replies in HC30/HC31.1, and the
  `0xFE`/`0xFF` rows define the 42 entries of PAT's two `tblSnapshotPacket` rows 337/338 (PVT repeats them at 424/425)
  and link to no ECU, so they look like snapshot/freeze-data packet definitions rather than live PPIDs. `0xC5` is
  raw-only, and only `45 05 71` / `45 07 72` read frames are built. These tools have only run against simulators/fakes,
  never on a car.

## XHorse M-VCI (Mini-VCI)

The cheap Honda HDS cables sold as XHorse MVCI (a Mini-VCI inside, an FTDI serial chip) do not answer as an ELM327. `mvci` talks to them
through [rmvci](https://github.com/FletcherD/rmvci) as raw 29-bit CAN at 500 kbit/s, with hondascan's own ISO-TP on top. It installs one
acceptance filter, Honda's response ids `0x18DAF100` to `0x18DAF1FF`, because the cable stays silent until a filter is set. The app's
picker shows the row only when the USB product name is `M-VCI`; the FTDI ids (`0403:6001`) are shared with ELM327 cables, so they are
not used. With no port after the name (`-a mvci`) it finds the cable itself. Added in 0.8.0 by [@Oddiesea](https://github.com/Oddiesea),
who ran it on a 2018 Fit/Jazz with an XHorse MVCI PRO J2534 clone, on a Mac. A 0.10.0 user report on Ubuntu 26.04.1 ran a clone
(`mvci:/dev/ttyUSB0`) on a 2015 Fit L13B JDM ([report](https://github.com/huhwhatbruh/HondaDiagnosticSuite/issues/21)). Windows is not tried.

## macOS

0.8.0 lists USB serial ports on a Mac (`ioreg`, the `/dev/cu.*` callout device, with the same vendor id, product id and product name
Linux gives), so a plugged-in cable can be picked. Contributed by [@Oddiesea](https://github.com/Oddiesea). The contributor's first run was a source build; the 0.8.1 macOS archive (`hondascan-<version>-macos.tar.gz`, Apple silicon) has since run on their Mac with the M-VCI ([report](https://github.com/huhwhatbruh/HondaDiagnosticSuite/issues/15)).

## Cheap ELM327 clones

They often work but are the least predictable; a clone that cannot do flow control may need a retry. Report what you see.

## Tested units

What has actually run on a car, from the confirmed car and vehicle reports:

| Adapter | Where it ran | Result |
|---|---|---|
| GODIAG GD101, J2534 mode | 2015 Accord (Linux), 2014 Odyssey (Linux) | Confirmed; ABS/VSA and EPS stayed silent on both |
| XHorse M-VCI (Mini-VCI) | 2018 Fit/Jazz (macOS), 2015 Fit L13B JDM clone (Linux) | Working with `mvci`; see above |
| ELM327 (USB and Bluetooth, several units) | 2015 Accord (macOS), 2018 CR-V (Linux), 2018 Fit/Jazz and 2022 Civic (macOS), 2019 Civic and 2021 Civic | Worked; the 2021 Civic's long code lists hit `BUFFER FULL` before the retry added in 0.5.1 (not re-tested since) |

SocketCAN, slcan, J2534 libraries and `elm-obd` have been exercised against simulators only. If you try one, a vehicle report
with the adapter name and firmware version helps.

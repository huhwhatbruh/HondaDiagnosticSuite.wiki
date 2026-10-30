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

## Cheap ELM327 clones

They often work but are the least predictable; a clone that cannot do flow control may need a retry. Report what you see.

**To be written:** a per-adapter table of tested units, firmware versions and quirks.

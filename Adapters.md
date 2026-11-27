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
| `mvci`, `mvci:/dev/cu.usbserial-XXXX` | XHorse M-VCI (Mini-VCI) cable, opened as raw 29-bit CAN at 500 kbit/s (**run on a car, on macOS**, by a contributor; see below) |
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

## XHorse M-VCI (Mini-VCI)

The cheap Honda HDS cables sold as XHorse MVCI (a Mini-VCI inside, an FTDI serial chip) do not answer as an ELM327. `mvci` talks to them
through [rmvci](https://github.com/FletcherD/rmvci) as raw 29-bit CAN at 500 kbit/s, with hondascan's own ISO-TP on top. It installs one
acceptance filter, Honda's response ids `0x18DAF100` to `0x18DAF1FF`, because the cable stays silent until a filter is set. The app's
picker shows the row only when the USB product name is `M-VCI`; the FTDI ids (`0403:6001`) are shared with ELM327 cables, so they are
not used. With no port after the name (`-a mvci`) it finds the cable itself. Added in 0.8.0 by [@Oddiesea](https://github.com/Oddiesea),
who ran it on a 2018 Fit/Jazz with an XHorse MVCI PRO J2534 clone, on a Mac. Not yet tried on Linux or Windows here.

## macOS

0.8.0 lists USB serial ports on a Mac (`ioreg`, the `/dev/cu.*` callout device, with the same vendor id, product id and product name
Linux gives), so a plugged-in cable can be picked. Contributed by [@Oddiesea](https://github.com/Oddiesea). The contributor's first run was a source build; the 0.8.1 macOS archive (`hondascan-<version>-macos.tar.gz`, Apple silicon) has since run on their Mac with the M-VCI ([report](https://github.com/huhwhatbruh/HondaDiagnosticSuite/issues/15)).

## Cheap ELM327 clones

They often work but are the least predictable; a clone that cannot do flow control may need a retry. Report what you see.

**To be written:** a per-adapter table of tested units, firmware versions and quirks.

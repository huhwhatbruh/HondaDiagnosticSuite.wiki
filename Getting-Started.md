# Getting started

## 1. Download

Get the archive from the [Releases page](https://github.com/huhwhatbruh/HondaDiagnosticSuite/releases). Each release has archives for
Linux and Windows, and, when the release built one, macOS (the latest macOS archive is in the 0.8.2 release on the
[Releases page](https://github.com/huhwhatbruh/HondaDiagnosticSuite/releases)):

| Archive | Built on | Runs on |
|---|---|---|
| `hondascan-<version>-linux-x86_64.tar.gz` | Ubuntu 22.04 (glibc 2.35) | Any Linux x86_64 with glibc 2.35 or newer. Tested on Ubuntu 22.04 and Arch (CachyOS); Debian 12 and later and Fedora: not tested |
| `hondascan-<version>-windows-x86_64.zip` | mingw-w64 (cross-built on Linux) | 64-bit Windows 10 or 11, with the desktop app and its Qt libraries. Run on a real Windows machine |
| `hondascan-<version>-windows-i686.zip` | mingw-w64 (cross-built on Linux) | 32-bit Windows, for 32-bit J2534 DLLs. The command line only, no desktop app (Qt 6 has no 32-bit Windows build). Run on a real Windows machine |
| `hondascan-<version>-macos.tar.gz` | clang and lld on Linux (cross-built) | macOS 12 or newer on Apple silicon, with the desktop app (`Hondascan.app`) and its Qt. Has run on Macs since 0.8.1, by users' reports |

Not sure? Run `ldd --version`: 2.35 or higher runs it. If it prints a lower number, the program will not run on that system.

**Windows:** unzip the archive anywhere and run `hondascan-gui.exe` (the 64-bit archive only), or `hondascan.exe` from a terminal. Serial and ELM327 adapters (USB, or Bluetooth once paired) work through their COM port, for example `hondascan.exe -a elm:COM5 scan`. J2534 devices, the GD101 included, need the maker's driver package, which registers the J2534 DLL; `-a gd101-j2534` or `-a j2534:NAME` finds it. The 64-bit archive loads only 64-bit J2534 DLLs; for a 32-bit one use the `windows-i686` archive. The `.exe` files are not code-signed, so Windows SmartScreen may warn the first time: choose **More info**, then **Run anyway**. The sections below about udev, the C compiler, the serial group and SocketCAN are Linux only.

**macOS (Apple silicon):** unpack it (double-click the `.tar.gz`, or `tar xzf` it), then right-click `Hondascan.app` and choose Open the first time: it is signed ad hoc and not notarized, so macOS asks before it starts. The command line is inside, in `Hondascan.app/Contents/MacOS/hondascan`. A USB cable shows up as `/dev/cu.usbserial-...` (the app's adapter list finds it; `hondascan ports` lists them). It has run on Macs with an ELM327 and with an XHorse M-VCI, by users' reports; more reports (and adapters above 230400 baud) are welcome.

Unpack on Linux (use the file names you downloaded):

```
tar xzf hondascan-<version>-linux-x86_64.tar.gz
cd hondascan-<version>-linux-x86_64
```

The folder holds the desktop app (`hondascan-gui`), its backend (`hondascan-rpc`), the command-line tool (`hondascan`)
and the data they need, side by side. Keep them together; run them from anywhere.

## 2. What the machine needs

Nothing for the program itself: no Python, no Rust, no Wine, no Windows driver (on Linux; Windows needs the adapter's own driver). Around it, on Linux:

| Need | For | What to do |
|---|---|---|
| A desktop with OpenGL (EGL) and X11 or Wayland | The app window | Mesa and `libxkbcommon`, which desktop distributions normally include; the window itself has only been run on the author's machine. The command-line tool needs none of it |
| The udev rule | USB adapters, the GODIAG GD101 | `sudo cp 60-hondascan.rules /etc/udev/rules.d/ && sudo udevadm control --reload`, then replug the adapter. Without it ModemManager can grab the adapter and your user may not be allowed to open it |
| A C compiler (`cc`, `gcc` or `clang`) | GODIAG GD101 in J2534 mode | Install it once; the tool builds its small native driver from `drivers/gd101_j2534.c` the first time |
| The serial group | Serial and ELM327 adapters | `dialout` on Debian and Ubuntu, `uucp` on Arch: `sudo usermod -aG dialout $USER`, then log in again |
| The CAN interface up | SocketCAN adapters | `sudo ip link set can0 up type can bitrate 500000` |

`hondascan selfcheck` checks the list for you: it reports the database, the data and audit folders, the bundled files, the compiler,
serial adapters and the udev rule, says what is missing, and exits 1 when something failed.

## 3. Try it without a car

```
./hondascan -a sim scan
```

The simulated car answers like a real one. In the app, pick `sim` as the adapter to look around before touching hardware.
`sim:drive` starts a scripted drive at its launch and warms its coolant and transmission fluid; on the **Performance** screen the power estimate (and its peaks) only counts while the car is moving under load, so parked idle shows `—`.

## 4. First scan on a real car

1. Plug the adapter into the OBD-II port, ignition on (engine running is fine for reading).
2. Connect from the app's top bar, or run `./hondascan -a <adapter> scan`. Adapter names are on the [Adapters](Adapters) page.
3. Read codes: the app's Trouble codes card (**Read codes**: tick the systems to read; nothing is read until you ask), or `./hondascan -a <adapter> dtc`.

### Cars before about 2008

These have no CAN bus, so `scan` finds nothing. They answer generic OBD-II on the K-line instead (pin 7 of the OBD-II port). With an ELM327:

```
./hondascan -a elm-obd:/dev/ttyUSB0 obd scan
./hondascan -a elm-obd:/dev/ttyUSB0 obd dtc
./hondascan -a elm-obd:/dev/ttyUSB0 obd live
```

`elm-obd` tries ISO 9141-2 and both ISO 14230-4 starts and keeps whichever the car answers. This reads engine and emissions data only, and
it cannot clear codes or write anything. Honda's own systems on these cars (ABS, airbags) are not covered yet. It has not been run on a car:
if it fails, run it again with `--log run.txt` (the file holds exactly what the adapter printed; remove your VIN from it) and attach it to a vehicle report.

If something does not work, that is useful information: open a [vehicle report](https://github.com/huhwhatbruh/HondaDiagnosticSuite/issues/new?template=vehicle_report.md).

## Troubleshooting

| You see | Cause | Fix |
|---|---|---|
| ``version `GLIBC_2.35' not found`` (from the loader) | Your system's glibc is older than 2.35 | Use a newer distribution (Ubuntu 22.04 or later) |
| `selfcheck` warns about the udev rule | Rule not installed | Step 2, the udev row |
| GD101 J2534 reports a missing compiler | No `cc`, `gcc` or `clang` | Install one (`build-essential` on Debian and Ubuntu, `base-devel` on Arch) |
| The adapter is busy or answers nonsense after using GODIAG's Windows software | The adapter keeps state | Unplug and replug it |

## Build from source

The source is in the [repository](https://github.com/huhwhatbruh/HondaDiagnosticSuite). You need `rustup` (it installs the Rust version pinned in `rust-toolchain.toml` on the first build)
and a C compiler for the GODIAG GD101's J2534 mode. The vehicle database is in the repository, so there is nothing to generate.

```
cd hondascan && cargo run --release --bin hondascan -- -a sim scan   # scanner, against the simulated car
cd hondascan && cargo build --release                                 # also builds hondascan-rpc, the app's backend
cd hondascan-gui && cargo run --release                               # the desktop app
```

What the program can send to a car, and what has been tried on one: see [Safety](Safety).

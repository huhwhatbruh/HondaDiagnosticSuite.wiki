# Getting started

## 1. Download

Get an archive from the [Releases page](https://github.com/huhwhatbruh/HondaDiagnosticSuite/releases). Each release has
two builds of the same program, each with a `.sha256` file:

| Archive | Built on | Runs on |
|---|---|---|
| `hondascan-<version>-linux-x86_64-glibc2.35.tar.gz` | Ubuntu 22.04 | **Use this one.** Tested on Ubuntu 22.04. Any Linux x86_64 with glibc 2.35 or newer should run it (Debian 12 and later, Fedora, Arch: not tested) |
| `hondascan-<version>-linux-x86_64-glibc2.43.tar.gz` | Arch-based, glibc 2.43 | Only distributions that new (current Arch, CachyOS, Fedora rawhide). On an older system it refuses to start |

Not sure which you need? Run `ldd --version`: 2.35 or higher runs the first archive. If it prints a lower number, the
program will not run on that system yet.

Check and unpack (use the file names you downloaded):

```
sha256sum -c hondascan-<version>-linux-x86_64-glibc2.35.tar.gz.sha256
tar xzf hondascan-<version>-linux-x86_64-glibc2.35.tar.gz
cd hondascan-<version>-linux-x86_64
```

The folder holds the desktop app (`hondascan-gui`), its backend (`hondascan-rpc`), the command-line tool (`hondascan`)
and the data they need, side by side. Keep them together; run them from anywhere.

## 2. What the machine needs

Nothing for the program itself: no Python, no Rust, no Wine, no Windows driver. Around it:

| Need | For | What to do |
|---|---|---|
| A desktop with OpenGL (EGL) and X11 or Wayland | The app window | Mesa and `libxkbcommon`, which desktop distributions normally include; the window itself has only been run on the author's machine. The command-line tool needs none of it |
| The udev rule | USB adapters, the GODIAG GD101 | `sudo cp 60-hondascan.rules /etc/udev/rules.d/ && sudo udevadm control --reload`, then replug the adapter. Without it ModemManager can grab the adapter and your user may not be allowed to open it |
| A C compiler (`cc`, `gcc` or `clang`) | GODIAG GD101 in J2534 mode | Install it once; the app builds its small native driver from `drivers/gd101_j2534.c` the first time |
| The serial group | Serial and ELM327 adapters | `dialout` on Debian and Ubuntu, `uucp` on Arch: `sudo usermod -aG dialout $USER`, then log in again |
| The CAN interface up | SocketCAN adapters | `sudo ip link set can0 up type can bitrate 500000` |

`hondascan selfcheck` checks the list for you: it reports the database, the bundled files, the compiler, serial adapters
and the udev rule, and says what is missing.

## 3. Try it without a car

```
./hondascan -a sim scan
```

The simulated car answers like a real one, so you can look around the app before touching hardware.

## 4. First scan on a real car

1. Plug the adapter into the OBD-II port, ignition on (engine running is fine for reading).
2. Connect from the app's top bar, or run `./hondascan -a <adapter> scan`. Adapter names are on the [Adapters](Adapters) page.
3. Read codes: the app's Trouble codes tab, or `./hondascan -a <adapter> dtc`.

If something does not work, that is useful information: open a [vehicle report](https://github.com/huhwhatbruh/HondaDiagnosticSuite/issues/new?template=vehicle_report.md).

## Troubleshooting

| You see | Cause | Fix |
|---|---|---|
| ``version `GLIBC_2.43' not found`` (from the loader) | You downloaded the glibc2.43 archive on an older system | Use the glibc2.35 archive |
| `selfcheck` warns about the udev rule | Rule not installed | Step 2, the udev row |
| GD101 J2534 reports a missing compiler | No `cc`, `gcc` or `clang` | Install one (`build-essential` on Debian and Ubuntu, `base-devel` on Arch) |
| The adapter is busy or answers nonsense after using GODIAG's Windows software | The adapter keeps state | Unplug and replug it |

## Build from source

The source is in the [repository](https://github.com/huhwhatbruh/HondaDiagnosticSuite). You need Rust 1.92 or newer (`rustup`),
and a C compiler for the GODIAG GD101's J2534 mode. The vehicle database is in the repository, so there is nothing to generate.

```
cd hondascan && cargo run --release --bin hondascan -- -a sim scan   # scanner, against the simulated car
cd hondascan && cargo build --release                                 # also builds hondascan-rpc, the app's backend
cd hondascan-gui && cargo run --release                               # the desktop app
```

The 3D car on the welcome screen is not in the repository, so that screen is empty in a source build. A build from source is not
the read-only release: see [Safety](Safety).

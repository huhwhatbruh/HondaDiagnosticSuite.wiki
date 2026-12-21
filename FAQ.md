# FAQ

**Will it work on my Honda?** Yes, if your Honda speaks the diagnostic protocols hondascan covers: it is a generic Honda scanner that asks the car which control units it has instead of working from a list of models. The [Supported vehicles](Supported-Vehicles) page lists the cars it has actually been run on; if yours is not there, it is untested, not unsupported.
Scanning and reading are harmless, and a report either way helps.

**Does it need Windows or Wine?** No. It is a native Linux program, including the GODIAG GD101 driver, and since 0.2.0 there is also a native Windows build (a zip of `.exe` files).

**Can it clear my check-engine light?** Yes. Clearing codes is in the release, one system at a time, behind a confirmation, and it has run on a car. See [Safety](Safety).

**I cleared my codes and they came back straight away. Did the clear work?** If `hondascan` printed "DTCs cleared", the module accepted the clear. A code can be set again at once when the fault that causes it is still there (the camera aiming codes such as B2A60-99 do this until the camera is aimed; clearing codes does not start an aiming routine). Clearing a code repairs nothing: check again with `hondascan -a <adapter> dtc <system>` after a drive. The command line re-reads the system right after a clear and says when a code is already back (added in 0.9.1; on 0.9.0 run `dtc` to check).

**Can it tune or reflash my ECU?** No — the releases do not include tuning or reflashing. The focus is reliability, diagnosis and keeping a health history of your car.

**Is it free?** Yes.

**Is the source open?** Yes, under the GNU GPL v3 or later, in the [repository](https://github.com/huhwhatbruh/HondaDiagnosticSuite). The vehicle database is in it, derived from Honda's own data and not covered by the GPL (see the README's [License and disclaimer](https://github.com/huhwhatbruh/HondaDiagnosticSuite#license-and-disclaimer)). To build it, see [Getting started](Getting-Started#build-from-source).

**Does it send my data anywhere?** No. It talks to your adapter and saves to your own disk.

**Which download do I need?** Linux: `hondascan-<version>-linux-x86_64.tar.gz` from the [Releases page](https://github.com/huhwhatbruh/HondaDiagnosticSuite/releases), on any Linux with glibc 2.35 or newer (`ldd --version`). Windows: one of the two zips below. The full table is in [Getting started](Getting-Started#1-download).

**Do I have to install drivers?** No driver package. USB adapters need the udev rule from the archive, and the GODIAG GD101 in J2534 mode needs a C compiler installed once. Details are in [Getting started](Getting-Started).

**Windows or macOS?** Windows: yes, `hondascan-<version>-windows-x86_64.zip` (64-bit, since 0.2.0) or `hondascan-<version>-windows-i686.zip` (32-bit, since 0.3.1, for 32-bit J2534 DLLs; the command line only, without the desktop app). Both have run on a real Windows machine, one of them against a car. Reports are welcome. Setup (COM ports, J2534 drivers, SmartScreen) is in [Getting started](Getting-Started#1-download). SocketCAN is Linux only. macOS: since 0.8.0 there is `hondascan-<version>-macos.tar.gz` (Apple silicon, macOS 12 or newer, `Hondascan.app`), which has run on Macs since 0.8.1, by users' reports; it is not notarized, so macOS asks before the first start (right-click the app, Open). It has been run with an XHorse M-VCI (see [Adapters](Adapters#macos)) and with ELM327 adapters.

**Is this from Honda?** No. It is an independent project.

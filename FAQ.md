# FAQ

**Will it work on my Honda?** Maybe. It has been confirmed on one car; see [Supported vehicles](Supported-Vehicles).
Trying it is read-only, and a report either way helps.

**Does it need Windows or Wine?** No. It is a native Linux program, including the GODIAG GD101 driver.

**Can it clear my check-engine light?** Not in the first release. See [Safety](Safety).

**Can it tune or reflash my ECU?** No, and that is not a goal. The focus is reliability, diagnosis and keeping a health
history of your car.

**Is it free?** Yes.

**Is the source open?** Yes, under the GNU GPL v3 or later, in the [repository](https://github.com/huhwhatbruh/HondaDiagnosticSuite). The vehicle database is in it, derived from Honda's own data and not covered by the GPL (see the README's License section). To build it, see [Getting started](Getting-Started#build-from-source).

**Does it send my data anywhere?** No. It talks to your adapter and saves to your own disk.

**Which download do I need?** The one archive on the [Releases page](https://github.com/huhwhatbruh/HondaDiagnosticSuite/releases), on any Linux with glibc 2.35 or newer (`ldd --version`). See [Getting started](Getting-Started).

**Do I have to install drivers?** No driver package. USB adapters need the udev rule from the archive, and the GODIAG GD101 in J2534 mode needs a C compiler installed once. Details are in [Getting started](Getting-Started).

**Windows or macOS?** Not yet. Only Linux has been run. A Windows build fails with 130 compile errors, all from Linux-only calls (SocketCAN, `poll`, `ioctl`, termios), so the scanner needs a real port. macOS is untried.

**Is this from Honda?** No. It is an independent project.

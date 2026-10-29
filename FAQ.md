# FAQ

**Will it work on my Honda?** Maybe. It has been confirmed on one car; see [Supported vehicles](Supported-Vehicles).
Trying it is read-only, and a report either way helps.

**Does it need Windows or Wine?** No. It is a native Linux program, including the GODIAG GD101 driver, and since 0.2.0 there is also a native Windows build (a zip of `.exe` files).

**Can it clear my check-engine light?** Not in the first release. See [Safety](Safety).

**Can it tune or reflash my ECU?** No, and that is not a goal. The focus is reliability, diagnosis and keeping a health
history of your car.

**Is it free?** Yes.

**Is the source open?** Yes, under the GNU GPL v3 or later, in the [repository](https://github.com/huhwhatbruh/HondaDiagnosticSuite). The vehicle database is in it, derived from Honda's own data and not covered by the GPL (see the README's License section). To build it, see [Getting started](Getting-Started#build-from-source).

**Does it send my data anywhere?** No. It talks to your adapter and saves to your own disk.

**Which download do I need?** The one archive on the [Releases page](https://github.com/huhwhatbruh/HondaDiagnosticSuite/releases), on any Linux with glibc 2.35 or newer (`ldd --version`). See [Getting started](Getting-Started).

**Do I have to install drivers?** No driver package. USB adapters need the udev rule from the archive, and the GODIAG GD101 in J2534 mode needs a C compiler installed once. Details are in [Getting started](Getting-Started).

**Windows or macOS?** Windows: yes since 0.2.0, 64-bit, as `hondascan-0.3.1-windows-x86_64.zip` (64-bit) and `hondascan-0.3.1-windows-i686.zip` (32-bit) (use 0.2.1 or newer: 0.2.0 drew light-grey edges and a white search box when Windows was in light mode). It has run under Wine (a scan of the simulated car, the app window, serial open/read/timeout) but not yet on a real Windows machine or a car, so reports are welcome. Serial and ELM327 adapters use their COM port; J2534 devices such as the GD101 use the maker's driver package, and the 64-bit build loads only 64-bit J2534 DLLs (many are 32-bit: use the `i686` archive for those; it has not been run on a real Windows machine either). SocketCAN is Linux only. macOS is untried.

**Is this from Honda?** No. It is an independent project.

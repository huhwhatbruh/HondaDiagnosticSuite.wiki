# FAQ

**Will it work on my Honda?** Maybe. It has been confirmed on one car; see [Supported vehicles](Supported-Vehicles).
Trying it is read-only, and a report either way helps.

**Does it need Windows or Wine?** No. It is a native Linux program, including the GODIAG GD101 driver.

**Can it clear my check-engine light?** Not in the first release. See [Safety](Safety).

**Can it tune or reflash my ECU?** No, and that is not a goal. The focus is reliability, diagnosis and keeping a health
history of your car.

**Is it free?** Yes.

**Is the source open?** Not yet: it is private for now and access is given on request.

**Does it send my data anywhere?** No. It talks to your adapter and saves to your own disk.

**Which download do I need?** The glibc2.35 archive, on any Linux with glibc 2.35 or newer (`ldd --version`). The glibc2.43 archive is the same program built on a very new system and only starts on equally new ones. See [Getting started](Getting-Started).

**Do I have to install drivers?** No driver package. USB adapters need the udev rule from the archive, and the GODIAG GD101 in J2534 mode needs a C compiler installed once. Details are in [Getting started](Getting-Started).

**Windows or macOS?** Not tried. Only the Linux build has been run.

**Is this from Honda?** No. It is an independent project.

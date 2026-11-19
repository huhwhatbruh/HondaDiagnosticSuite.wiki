# Roadmap

Order, not dates.

**Done**
1. **First public release:** scan, codes, live data, history, health report, export. See the [Releases page](https://github.com/huhwhatbruh/HondaDiagnosticSuite/releases).
2. **Open source** under the GPL, with the vehicle database included. See [Getting started](Getting-Started#build-from-source).
3. **A phone gateway** in the source: live data, trouble codes and the confirmed actions of the desktop app, for a phone over Wi-Fi or Bluetooth. It is not read-only; see [Safety](Safety#the-phone-gateway).

**Next**
4. **More cars.** Driven by vehicle reports.
5. **ABS and power steering on the car we have.** They never answered from the diagnostic connector; the cause is still unknown (see the [field notes](How-It-Was-Built#field-notes-from-the-car)).
6. **Older Hondas on K-line.** Generic OBD-II for cars before about 2008 shipped in 0.1.3 (`elm-obd`, see [Getting started](Getting-Started#cars-before-about-2008)); it has only run against a simulator, so the first report from a real car is what is needed. Honda's own older protocol has no driver yet.
7. **Other platforms.** Windows shipped in 0.2.0; both builds (the 64-bit one and the 32-bit one, 0.3.1, for 32-bit J2534 DLLs) have since run on a real Windows machine, one of them against a car. More adapters and cars are still welcome. On macOS (0.8.0) a contributor has listed USB serial ports and run an XHorse M-VCI against a car from a source build; an ELM327 on a Mac is untried, and the release now has an Apple-silicon archive that nobody has started on a Mac yet.
8. **Actuator tests and writing functions on a real car.** They are in the release since 0.5.0, behind the safeguards in [Safety](Safety), but only clearing codes has run on a car; the rest waits for a first report.

This page will change as reports come in.

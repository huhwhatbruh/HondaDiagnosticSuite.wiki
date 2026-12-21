# Roadmap

Order, not dates.

**Done**
1. **First public release:** scan, codes, live data, history, health report, export. See the [Releases page](https://github.com/huhwhatbruh/HondaDiagnosticSuite/releases).
2. **Open source** under the GPL, with the vehicle database included. See [Getting started](Getting-Started#build-from-source).
3. **A phone gateway** in the source: live data, trouble codes and the confirmed actions of the desktop app, for a phone over Wi-Fi or Bluetooth. It is not read-only; see [Safety](Safety#the-phone-gateway).

**Next**
4. **More cars tested.** Every Honda is supported already; vehicle reports extend the tested list and shake out bugs.
5. **ABS and power steering on the car we have.** They never answered from the diagnostic connector; the cause is still unknown (see the [field notes](How-It-Was-Built#field-notes-from-the-car)).
6. **Older Hondas on K-line.** Generic OBD-II for cars before about 2008 shipped in 0.1.3 (`elm-obd`, see [Getting started](Getting-Started#cars-before-about-2008)); it has only run against a simulator, so the first report from a real car is what is needed. For Honda's own older protocol, the source has read-only `diagh-session` and PAT (`pat-session`) probes; the PAT decoder is tested against captured EAT-P018 frames, and neither probe has run on a car yet.
7. **Other platforms.** Windows shipped in 0.2.0; both builds (the 64-bit one and the 32-bit one, 0.3.1, for 32-bit J2534 DLLs) have since run on a real Windows machine, one of them against a car. More adapters and cars are still welcome. On macOS the Apple-silicon archive (since 0.8.0) has run on Macs with an XHorse M-VCI and with ELM327 adapters, by users' reports; serial speeds above 230400 baud on a Mac are unconfirmed.
8. **Actuator tests and writing functions on a real car.** They are in the release since 0.5.0, behind the safeguards in [Safety](Safety), but only clearing codes has run on a car; the rest waits for a first report.

This page will change as reports come in.

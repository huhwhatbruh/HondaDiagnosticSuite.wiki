# Safety

<p align="center"><img src="https://github.com/huhwhatbruh/HondaDiagnosticSuite/wiki/images/front.jpg" alt="Front view of the car model" width="70%"></p>

Reading is meant to be no riskier than leaving the adapter plugged in with nothing running. The functions that change something are listed below, with what has and has not been tried.

## What the program can send

Reading is the default: start a standard diagnostic session, keep it alive, read data, read trouble codes. Requests are never
sent to "every control unit at once" except the harmless wake-up probe. Four kinds of request change something in the car, and
each is allowlisted per system and function, asks for a confirmation every time (a box you tick in the app; `--yes` in the
command line), and hands control back to the control unit when it ends or fails:

- **Clearing trouble codes.** One system at a time. It has run successfully on a real car. A clear removes the stored code, not the cause: if the fault is still present the module can set the code again at once (camera aiming codes, for example), so check with `dtc` after a clear; the command line also re-reads the system right after a clear and says when a code is already back (added in 0.9.1; on 0.9.0 run `dtc` to check). On a K-line system (`kwp clear`, command
  line only) the request bytes are the ISO 14230-3 forms, which are not confirmed against Honda's tool, and it has never been run on a car.
- **Actuator (bi-directional) tests** such as the radiator fan, the A/C compressor clutch and the battery fan, only the tests Honda's
  own tool defines, with a time limit. **Never run on a real car.**
- **Writing functions**: the VTC learn, the CVT inclination-sensor learn (all stages), the instrument cluster's
  maintenance resets (items A and 1-7) and the brake pad maintenance mode of an electric parking brake in the VSA/ABS
  unit (enter and leave), only the functions Honda's own tool defines, with the old value read first. **Never run on a real car.**
- **Immobilizer/key functions in the source only**: `hondascan immobi list|read|run|recover` covers the IMM3 queries and the
  Add 1 Key / Rewrite Keys / All Keys Lost learning flow against the offline simulator and a strict fake, over a serial
  K-line cable or a J2534-2 `HONDA_DIAGH` device. The public source carries no seed/key calculation, so unlocking is
  unavailable in a build from this source. **Never run on a real car.**

Everything else is refused inside the program before it reaches the adapter. hondascan does not reprogram control units: it
never enters the programming session or sends a program download.

> [!WARNING]
> Only clearing codes has been run on a real car. Do not use the actuator tests or the writing functions on yours until someone
> has reported them working on a car like it. They are checked against simulated control units that are stricter than the real
> ones, not against hardware.

## The phone gateway

The backend can serve a phone (`HONDASCAN_PHONE=address:port`; it is off unless you set that). It is not read-only: with the
pairing code a phone can start the actuator tests and the writing functions, each still needing its confirmation and the same
checks as on the desktop. Clearing codes from the phone is answered only on a simulated car for now.

> [!WARNING]
> The pairing code is four letters and crosses Wi-Fi and Bluetooth unencrypted. Anyone who can listen on that network, or is in
> Bluetooth range, can read it and use everything the phone can. Use the gateway only on a network you control, and set
> `HONDASCAN_PHONE_BLE=off` if you do not need Bluetooth.

## Reading is not free

A diagnostic tool still shares the bus with your car. Keep the car stationary while scanning, keep the battery healthy, and
do not unplug the adapter mid-scan. If the dash shows a warning that was not there before, turn the ignition off and on.

## Your data

Nothing leaves your machine except what you choose to share: see [Privacy](Privacy).

> [!WARNING]
> Use at your own risk, on your own vehicle.

## Disclaimer

Use at your own risk, on your own vehicle. See the disclaimer in the [README](https://github.com/huhwhatbruh/HondaDiagnosticSuite#readme).

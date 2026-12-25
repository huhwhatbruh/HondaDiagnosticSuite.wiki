# Contributing a vehicle

> [!TIP]
> A scan and a trouble-code read is already valuable, even if nothing else works.

The most useful thing you can do is run the tool on a Honda that is not yet on the [Verified Vehicles page](Verified-Vehicles) and
tell us what happened, including when nothing worked.

## What you need

- A Honda with an OBD-II port and a supported [adapter](Adapters).
- The car parked, ignition on. Engine running is fine for reading.

## Steps

1. Scan: `hondascan -a <adapter> scan`. Note which systems were found.
2. Read codes: `hondascan -a <adapter> dtc`.
3. Optional: record a short drive (the app does this automatically per session).
4. Save the output of both commands. Remove your VIN from anything you attach.
5. Open a [vehicle report](https://github.com/huhwhatbruh/HondaDiagnosticSuite/issues/new?template=vehicle_report.md), fill in the car and what worked, and paste the output.

The source is public: if you would rather fix or add something yourself, open a pull request on the [repository](https://github.com/huhwhatbruh/HondaDiagnosticSuite). [Getting started](Getting-Started#build-from-source) shows how to build it.

## If something fails

Failures are results too. Say what you ran, what you expected and what the tool printed. A capture of the raw bus
(`--log capture.log`) lets the problem be replayed without your car.

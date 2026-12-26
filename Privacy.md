# Privacy

Sharing is **off until you answer the question the app asks the first time you open it**, and you can change the answer at any
time with `hondascan share on` or `hondascan share off` (`hondascan share status` shows the current answer). Closing the question
without pressing Share counts as No thanks. Nothing else in the program sends anything anywhere except to your adapter, and to
your phone when you turn the phone gateway on.

You can read exactly what would be sent before you decide: "See the exact report" on the question.

## What a report holds

| Item | Detail |
|---|---|
| Errors | the errors the app ran into (the last ones, up to 20 different ones): what it was doing, the adapter type, the error message with your port name, folders and any VIN taken out, and how many times it happened. No dates. |
| The car | maker, model, year and plant, taken from the VIN. Never the check digit or the serial part, so the car cannot be looked up from it. |
| Control units | which ones answered, with their ids and part numbers |
| Trouble codes | code, failure type, its description, system, kind, how many sessions it showed in. No dates. |
| Each scan (the newest five per car) | adapter type (for example `gd101-j2534` or `elm`, never a device path or port name), how long the scan took, and how many reads worked, were refused by the control unit, got no answer while the car was on, or timed out as the car switched off |
| Software | app version, operating system, CPU architecture |
| An install id | a random 128-bit number made when you press Share and thrown away when you turn sharing off |

The app excludes simulated and replay sessions from reports, including their errors, trouble codes and ECU identities. Only completed adapter sessions contribute vehicle data. Nothing is sent until the app has run into an error or a scan on a real adapter has finished.

## What is never sent

The VIN, your name, your address, dates and times, driving data (speed, fuel use, maps, drive statistics), service notes, the
write audit trail, recordings, file paths, the Honda diagnostic database, and anything about your computer beyond the operating
system and architecture. The report is built from a list of what may go in, not by cleaning up the history afterwards; as a
second line, every text in it is also scrubbed of anything shaped like a VIN, your data folder and your home folder.

## How often

Only when there is something new: an error the app has not reported yet, or a car model that worked on your operating system
and adapter type for the first time. Another scan of a car already reported, or the same error again, sends nothing. At most
five a day. The app does it by itself; there is no popup each time.

## Where it goes

To a small collector (its source is in the repository, `hondascan/collector/`, so what it keeps can be checked): a Cloudflare Worker that checks the report has
exactly the expected shape and stores it in a private bucket, one file per install. A report with no errors is kept only the
first time anyone sends that car model on that operating system and adapter type; the collector notes that combination (car
model, operating system, adapter type, the day; no install id) and drops later ones. It has no way to read anything back, holds no
password or key, never looks at the sender's address, and has logging switched off. The bucket is not public. Cloudflare carries
the connection as it does for any website it hosts, so Cloudflare, like any host, handles your network address in transit; the
project does not store it.

## What it is used for

Finding out which cars, control units and adapters work, which codes and refusals occur, and fixing bugs. It is not sold or
shared.

## How long, and deleting it

Reports are kept for 12 months, then deleted automatically. The notes of which car models worked on which platforms hold
nothing about you and are kept. Turning sharing off deletes your install id from your computer. To
have reports already sent removed, open an issue and say so; the install id is in `sharing.json` in your data folder (note it before
turning sharing off) and the file under that id is deleted.

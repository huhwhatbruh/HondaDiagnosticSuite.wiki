# Privacy

Sharing is **off until you answer the question the app asks the first time you open it**, and you can change the answer at any
time (the "Share car details" box in the sidebar). Closing the question
without pressing Share counts as No thanks. Nothing else in the program sends anything anywhere except to your adapter, and to
your phone when you turn the phone gateway on.

You can read exactly what would be sent before you decide: "See the exact report" on the question.

## What a report holds

| Item | Detail |
|---|---|
| The car | maker, model, year and plant, taken from the VIN. Never the check digit or the serial part, so the car cannot be looked up from it. |
| Control units | which ones answered, with their ids and part numbers |
| Trouble codes | code, failure type, its description, system, kind, how many sessions it showed in. No dates. |
| Each scan (the newest five per car) | adapter type (for example `gd101-j2534` or `elm`, never a device path or port name), how long the scan took, how many reads worked, were refused or went unanswered |
| Software | app version, operating system, CPU architecture |
| An install id | a random 128-bit number made when you press Share and thrown away when you turn sharing off |

Sessions on the simulated car are never included, and nothing is sent until a scan on a real adapter has finished.

## What is never sent

The VIN, your name, your address, dates and times, driving data (speed, fuel use, maps, drive statistics), service notes, the
write audit trail, recordings, file paths, the Honda diagnostic database, and anything about your computer beyond the operating
system and architecture. The report is built from a list of what may go in, not by cleaning up the history afterwards; as a
second line, every text in it is also scrubbed of anything shaped like a VIN, your data folder and your home folder.

## How often

After each scan on a real adapter has ended, when the report differs from the last one sent (the same report is never sent
twice), and at most five a day. The app does it by itself; there is no popup each time.

## Where it goes

To a small collector (its source is in the repository, `hondascan/collector/`, so what it keeps can be checked): a Cloudflare Worker that checks the report has
exactly the expected shape and stores it in a private bucket, one file per install. It has no way to read anything back, holds no
password or key, never looks at the sender's address, and has logging switched off. The bucket is not public. Cloudflare carries
the connection as it does for any website it hosts, so Cloudflare, like any host, handles your network address in transit; the
project does not store it.

## What it is used for

Finding out which cars, control units and adapters work, which codes and refusals occur, and fixing bugs. It is not sold or
shared.

## How long, and deleting it

Reports are kept for 12 months, then deleted automatically. Turning sharing off deletes your install id from your computer. To
have reports already sent removed, open an issue and say so; the install id is in `sharing.json` in your data folder (note it before
turning sharing off) and the file under that id is deleted.

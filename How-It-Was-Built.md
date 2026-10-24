# How it was built

Nobody handed over documentation. Everything here was worked out from Honda's own tool and hardware, then checked by running it,
not by trusting it. The short list is in the [README](https://github.com/huhwhatbruh/HondaDiagnosticSuite#how-it-was-built); this is the long one.

## Honda's tool, read from the inside

HDS runs its diagnostic logic as bytecode for a small virtual machine. A decompiler written for this project turns it back into
readable logic.

| | |
|---|---|
| Modules decompiled | 139, one output file each, 0 failures |
| Functions emitted | 10,021 |
| Opcodes the tool could not model | 0 |
| Compared against Honda's own interpreter | 127,313 runs, **all 9,660 in-scope functions identical, 0 mismatches** |
| Code actually executed by the compared runs | 972,924 of 1,304,484 bytecode instructions (74.6%) |

The check is the point. Each decompiled function is run next to Honda's own interpreter (the vendor program, under emulation)
on the same inputs, and the results must match. When they did not, the decompiler was wrong, never the vendor. Bugs that found:
signed constants printed unsigned (1,905 places), arguments moved out of position (3,586 call sites), loop exits inside a
`switch` printed as `break` (an infinite loop when read as C), and fake functions decoded from fragments of string data.

## The wire, from the adapter's firmware

Honda's interface builds the CAN frames itself, so the PC never sees them. The addressing, the ISO-TP framing, the bit rate and
the CAN address table were read out of the interface's firmware with a disassembler. The same firmware holds the byte-level
K-line driver (the 5-baud initialisation lives at one address in it), which is how the older protocols are documented here.

## Knowing which control unit is which

HDS does not carry a table of "address 0x10 is the engine". It runs a small rule program against whatever the car answers. That
program is decompiled from HDS and executed here, and the Rust version agrees with it.

## A native driver for a cheap adapter

The GODIAG GD101 ships a Windows driver. Its J2534 protocol was traced while the Windows driver ran under Wine, and rewritten as a
small C library for Linux (`hondascan/drivers/gd101_j2534.c`). The product has no Wine in it. The test double for it is a real
C library with a message filter, so a bug in the filter shows up on the bench.

## The database

182 systems, 36,000 trouble codes, 35,397 help texts, 16,031 ECU identifiers, 25,882 CAN signal definitions and 3,607 unit
converters. Every converter was run against Honda's own conversion code on 12 to 20 inputs each: 67,553 runs, 0 mismatches,
not a single bit different.

## Strict fakes

A fake that is easier than the hardware proves nothing. The simulated bus filters like SocketCAN and has its 10-frame transmit
queue. The ELM327 emulator waits out its timeout like the real chip. The simulated control units refuse what real ones refuse.
Scanning the simulated car takes 0.17 s on the wall and 0.02 s of CPU.

## Field notes from the car

Every number was measured on the Accord and logged; none is assumed.

- **A long drive, 44,149 reads.** 135 failed, and every one of them was the same 27 data groups the car refuses (asked five times
  each). A refusal is the car saying "not here", not a fault, and the tool shows it that way. Reply times: the CVT answers in 3 to
  11 ms, the engine computer in 1 to 49 ms, the instrument cluster in about 100 ms, and the SRS unit as slowly as 220 ms, which is
  why the timeout cannot be lowered.
- **Three misfires and no trouble code.** On a drive home the engine counted three misfires, cylinder 3 once and cylinder 1 twice,
  and set no code. All three fell inside bursts of knock retard (12.0, 6.5 and 11.5 degrees within 15 seconds). Knock retard climbs
  with revs: 0.01 degrees below 1,000 rpm, 2.2 at 2,500, 5.5 at 3,500, 9.4 at 5,500. The long-term fuel trim stayed at 0.96 to 0.99
  and showed no lean or rich correction. Cause not established; octane is a guess, labelled as one.
- **Coolant at -3 degrees.** The first version of the drive analysis decoded coolant temperature with the wrong formula and reported
  -1 to -3 degrees C on a warm engine. Through the database's own converters the real values were 71 to 85 degrees. The same trap:
  an empty freeze-frame group also carries a temperature and an rpm, and showed -40 degrees and 0 rpm until it was skipped.
- **The car that went quiet.** At ignition off the engine computer stops answering; the recorder counted four failed reads. The SRS
  unit, still powered, answered a presence check and made the recorder forget which reads to excuse. It is tracked per address now.
- **The ABS and power steering never answered.** From the diagnostic connector, with 29-bit and 11-bit addressing, and with a
  passive listen on all frames for four seconds each: silence. Honda's own tool has a second CAN controller on connector pins 3
  and 11 that the GD101 cannot use, but the vendor's connection code asks this adapter for the same pins as this tool does, so the
  difference is somewhere else. Still unsolved.
- **A wall found by building the tool to climb it.** `ramwatch` was built to read the engine computer's RAM and found the gate
  instead: memory reads are refused by a permanent calibration bit. The tool stays, as the instrument that found the wall. The
  plan to find the ignition map moved to modelling it from live data (best single-candidate correlation 0.79) before the project
  turned to diagnosis and reliability instead of tuning.
- **The engine computer's unlock is not the one Honda's tool uses.** It has its own check, read out of its ROM image and accepted
  by the car on the first live try.

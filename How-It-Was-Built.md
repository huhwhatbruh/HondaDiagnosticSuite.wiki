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

## What the car taught us

See the [field notes in the README](https://github.com/huhwhatbruh/HondaDiagnosticSuite#field-notes-from-the-car): a coolant
reading of -3 degrees that was a wrong formula, three misfires that were not a trouble code, an ABS that never answered, and a
memory wall the tool was built to find.

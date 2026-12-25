<!-- SPDX-License-Identifier: GPL-2.0-or-later -->
# Goodix Manager 3.0.3 validation and limitations

On an APP12508 reader, cancelling an operation after `0xD1` submission and
before the TLS handshake finished left the reader unresponsive. Version
3.0.3 lets the handshake finish on ordinary action cancellation or login
close, with a two-second watchdog. Login preparation can extend its deadline
once, for a total budget of 12 seconds.

## Pre-build host checks

The following checks ran against driver revision `255d5ed` before packaging.

| Check | Result |
| --- | --- |
| SIGFM image device suite | 71/71 passed normally and 71/71 with ASan and UBSan using locally extracted Fedora 45 runtimes |
| Separate LeakSanitizer run | Known leak in the stale callback test fixture unchanged at 5,224 bytes in four allocations |
| Chicago image device tests | All three targeted tests passed for cancellation, login deadline extension and fail-closed handling on guard and resume paths |
| Chicago native and adapter tests | 64 native tests passed, 42 optional oracle checks skipped, all six adapter tests passed |
| Production source inventory | All SHA-256 checks passed |

## Remaining limitations

Process shutdown, USB disconnection, watchdog expiry, transport or protocol
errors and the defensive non-login close path can still interrupt the
handshake. Booting Windows with the OEM driver restored the affected reader.
See [Cancellation](https://github.com/sorguido/goodix-27c6-5125/blob/v3.0.3/TECHNICAL_MANUAL.md#73-cancellation)
for details.

Hardware validation is pending. No physical reader or VM tests were run for
this candidate. Recovery and subsequent operations under the same device
claim still need confirmation on hardware.

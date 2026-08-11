# Debug Scan

The scan chain covers only configuration registers, `FULL/VALID/PENDING`, the ASN state machine, OP and address latches, error latches, the watchdog summary, and the ID of the last progress-making module. It does not turn every 10-trit holding and all 81 ASN data trits into writable scan triggers.

While frozen:

- a mechanical selector observes the CTN A/B/O holdings;
- an ASN debug row read sends the selected row to `ROW_BUF`;
- P/N rails are observed through dual-color LEDs or an external logic analyzer;
- scan writes cannot bypass the P/N interlock, width checks, or error latches.

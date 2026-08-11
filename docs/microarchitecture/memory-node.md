# ASN-C

ASN-C consists of a 9-row, 9-trit storage array, row decoding, one `ROW_BUF`, a request state machine, and a response holding. The state machine is `IDLE -> READ_CAPTURE/WRITE_COMMIT -> RESP` and accepts only one request at a time.

Requests and responses both use holding plus `VALID/READY`. Data and the status code remain unchanged until the response handshake completes.

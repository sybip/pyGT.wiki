goTenna Mesh uses a stateless request-response protocol, with the end-user device acting as a client/initiator and the GTM device as a 
server/responder.

A request consists of a 1-byte [command opcode](https://github.com/sybip/pyGT/wiki/GTM-API-Commands), a 1-byte rolling sequence number and an optional payload.
The response consists of a 1-byte result code, the original request's sequence number, and an optional payload.

All protocol messages are wrapped in a simple STX/ETX type envelope, comprising a two-byte start marker (`0x10 0x02`), followed by the message, a 16-bit CRC and a two-byte end marker (`0x10 0x03`).

`<STX><CMD><SEQ>[<data>]<CRC><ETX>`

The resulting object is broken into 20-byte blocks and transmitted over BLE.

See also:
* [API Commands](https://github.com/sybip/pyGT/wiki/GTM-API-Commands)
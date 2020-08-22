goTenna Mesh uses a stateless request-response protocol, with the end-user device acting as a client/initiator and the GTM device as a 
server/responder.

A request consists of a 1-byte [command opcode](https://github.com/sybip/pyGT/wiki/GTM-API-Commands), a 1-byte rolling sequence number and an optional payload.
The response consists of a 1-byte result code, the original request's sequence number, and an optional payload.

All protocol messages are wrapped in a simple STX/ETX type envelope, comprising a two-byte start marker `<DLE><STX>`, followed by the message, a 16-bit CRC and a two-byte end marker `<DLE><ETX>`. Any occurrences of the `<DLE>` character (0x10) between the start and end markers must be transmited as `<DLE><DLE>`.

`<DLE><STX><CMD><SEQ>[<data>]<CRC><DLE><ETX>`

The resulting object is broken into 20-byte blocks and transmitted over the Bluetooth LE connection.

See also:
* [API Commands](https://github.com/sybip/pyGT/wiki/GTM-API-Commands)
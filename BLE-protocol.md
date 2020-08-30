goTenna Mesh uses a stateless request-response protocol, with the end-user device acting as a client/initiator and the GTM device as a 
server/responder.

A request consists of a 1-byte [command opcode](https://github.com/sybip/pyGT/wiki/GTM-API-Commands), a 1-byte rolling sequence number and an optional payload.
The response consists of a 1-byte result code, the original request's sequence number, and an optional payload.

All protocol messages are wrapped in a simple STX/ETX type envelope, comprising a two-byte start marker `<DLE><STX>` (`0x1002`), followed by the message, a 16-bit CRC and a two-byte end marker `<DLE><ETX>` (`0x1003`). Any occurrences of the `<DLE>` character (`0x10`) between the start and end markers must be transmited as `<DLE><DLE>` (`0x1010`).

`<DLE><STX><CMD><SEQ>[<payload>]<CRC><DLE><ETX>`

The resulting object is broken into 20-byte blocks and transmitted over the Bluetooth LE connection.

## BLE service and characteristics

The goTenna Mesh service UUID is `1276aaee-df5e-11e6-bf01-fe55135034f3`, with the following characteristics:
* `1276b20a-df5e-11e6-bf01-fe55135034f3` - TX (app to GTM), type *write*
* `1276b20b-df5e-11e6-bf01-fe55135034f3` - RX (GTM to app), type *notify*
* `12762b18-df5e-11e6-bf01-fe55135034f3` - status (GTM to app), type *notify*

The end-user application writes the requests to the TX characteristic and receives responses via the RX characteristic. 
The status (ST) characteristic is used by the GTM to send unsolicited status updates to the application, such as the Message Waiting Indication (MWI).

See also:
* [API Commands](https://github.com/sybip/pyGT/wiki/GTM-API-Commands)
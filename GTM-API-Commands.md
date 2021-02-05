## Summary

| Opcode | Name | Description | Argument | Returns | Notes |
|---|---|---|---|---|---|
| 0x00 | OP_FLASH   | Blink the light | ? | - | |
| 0x01 | OP_SET_GID | Set GID on device | [10-byte addr](https://github.com/sybip/pyGT/wiki/Addresses) | - | Cls+App+GID+Tag |
| 0x02 | OP_SET_PUB | Upload public key | ? | ? | possibly unused |
| 0x03 | OP_SENDMSG | Send a message | [message](https://github.com/sybip/pyGT/wiki/Messages#message-format) | ? | Returns `33 01 FF` (TLV?) |
| 0x04 | OP_SYSINFO | Get system info | - | struct | |
| 0x06 | OP_READMSG | Read first message | - | [message](https://github.com/sybip/pyGT/wiki/Messages#message-format) | |
| 0x07 | OP_NEXTMSG | Delete first message | - | uint16 | returns unread msgs left |
| 0x0b | OP_RST_GID | Reset GID | - | - | |
| 0x0d | OP_DEL_GID | Delete GID | [**9-byte** addr](https://github.com/sybip/pyGT/wiki/Addresses) | - | Cls+App+GID (no Tag) |
| 0x10 | OP_SET_APP | Set App ID | uint16 | - | [Application ID](https://github.com/sybip/pyGT/wiki/Application-ID) |
| 0x21 | OP_SET_GEO | Set geopol region | TLV 0x1f | - | `1F 01 XX`<sup>1</sup> |
| 0x22 | OP_GET_GEO | Get geopol region | - | TLV 0x1f | `1F 01 XX`<sup>1</sup> |

### Notes
* <sup>1</sup> values: 01 = US/CA, 02 = EU, 04 = AU, 05 = NZ, 06 = ?? (see [Operating frequencies](https://github.com/sybip/pyGT/wiki/Radio-Protocol#operating-frequencies) )

### See also:
* [GTM Bluetooth LE protocol](https://github.com/sybip/pyGT/wiki/BLE-protocol)
* [Operating frequencies](https://github.com/sybip/pyGT/wiki/Radio-Protocol#operating-frequencies)

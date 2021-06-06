In simple terms:

By default, a GTM device operates at the same time as a network endpoint and as a network relay. The relay mode is a special operating mode where *some* endpoint functions are disabled, in order for the device to dedicate most power to its network relay function. 

The relay mode is only activated on demand and does not persist after reboot / power-cycle.

## Activation of relay mode

### The manual “two triple clicks” method
- with the GTM device powered on
- press the power button three times in quick sequence
- the flashing white LED will go on solid
- press the button again, three times in quick sequence
- the white LED will go dark
- the GTM device is now in relay mode

To return the GTM to endpoint mode, repeat the method above, or power-cycle the device.

To verify if a GTM device is in relay mode: short-press the button once, and watch the white LED blink pattern: three flashes indicate relay mode, one flash indicates (paired) endpoint mode.

## Details of relay mode

When entering relay mode from endpoint mode, the following changes have been observed: 
- any programmed GIDs are erased
- consequently the device stops sending ACKs on old GIDs (“stops responding to PING”)
- the blinking white LED (normally indicating unpaired Bluetooth status) is switched off

However, contrary to the popular belief, many endpoint-specific features remain available:
- the [Bluetooth service](https://github.com/sybip/pyGT/wiki/BLE-protocol) **remains operational** in relay mode and accepts connections
- a subset of [API functions](https://github.com/sybip/pyGT/wiki/GTM-API-Commands) remains available, including (important!) `OP_SYSINFO`
- the device accepts setting new GIDs via API `OP_SET_GID`, and (important!) will send ACKs on the new GIDs (“responds to PING”)
- received messages are stored and can be retrieved via `OP_READMSG/OP_NEXTMSG`
- importantly, none of the operations above will cause the GTM to “fall back” into endpoint mode.

However HOWEVER: sending of endpoint-originated messages is disabled while in relay mode, and the API command `OP_SENDMSG` will return an error.

## Power saving in relay mode

By cutting down on the LED lightshow and restricting endpoint behavior, a significant power saving is achieved, resulting in a battery runtime **up to 50% longer** than in unpaired endpoint mode. 

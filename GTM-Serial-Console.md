## IMPORTANT NOTICE 
The serial console feature described on this page has been quietly removed from Mesh firmware version 1.1.12, for "security reasons". Users planning to use the serial console for network engineering or application development are advised to use firmware **version 1.1.8 only**, which can be obtained from goTenna APK version 5.0.2. For further information, see [this forum thread](https://meshcommunity.gotenna.com/t/usb-console-broken-in-gtm-firmware-1-1-12/4878).
___

The GTM contains a serial console, which is accessible by connecting the unit's USB port to a computer, and offers a command-line type interface for diagnostic and control. The serial port setting is: **9600 bps, 8n1, no echo**. 

The listing below is based on the USB serial console help page from a GoTenna Mesh device running firmware 1.1.8. The first two columns are copied verbatim, the rest is original work. Commands that we found most useful or informative are in **bold**.

| command | description | args | notes |
| --- | --- | --- | --- |
| ps | Print useful task stats | - | |
| touch | Send a message to all tasks. May fix a stuck task | | |
| version | Print firmware version | - | |
| power | Reset the device | | |
| rstreason | Print the reason for the last reset, and any fault info | - | |
| rst_stats | Reset system wide messaging stats | | |
| get_stats | Print system wide messaging stats | | |
| shout | Send a shout | | |
| morse | Send morse <text_to_send> | | |
| emergency | Send an emergency | | |
| beacon | Enable or disable the Emergency Beacon | | |
| set gid | Set the GID, specify with decimal | | |
| set_pub | Set the pub key | | |
| set_gidhex | Set the GID, specify with hex string | | |
| clear gid | Clear any configured GIDs | | |
| del gid | Delete a specific GID | | |
| **disp-gid** | Print all currently configured GIDs | | |
| count 0 | Reset the counter responsible for e.g. timestamps | | |
| bat | Print the current battery level in ADC units | - | |
| flash | Check ext flash OK | | |
| clrflash | Erase the external flash | | |
| clrmsg | Delete all currently stored messages | | |
| print_filter | Filter selected print messagelevels | | |
| set_serial | Set the BLE serial ID | | |
| get_serial | Get the BLE serial ID | | |
| dev_info | Get the device info | - | |
| getmsg | Get the first message from the receive FIFO and print it with textified fields | | |
| getmsgbinary | Get the first message from the receive FIFO and print it in its binary representation | | |
| getmsgcount | Print whether there are more messages | | |
| delmsg | Delete the first message in the Rx FIFO | | |
| getdiag | Print diag info | - | |
| clrdiag | Reset diag info | - | |
| rstdata | Reset the device to factory settings | | |
| force-mode | Forcibly change the operation mode of the device | [normal, limited, relay, receive_only] | |
| getgid | Print the primary GID and its public key | | |
| setfreqs | Configure device frequency settings | | |
| txpower | Configure device output power | | |
| relay_hist | Configure whether the relay should keep history | | |
| relay_led | Configure relay LED behavior | [0, 1] | |
| **relay_print** | Control whether relayed messages should be printed | | |
| relay_method | Set the Relay/Trx protocol method: 1 or 2 | | |
| relay_info | Print the configurable relay settings | | |
| relay_reset | Reset the relay data base | | |
| trx_hist | Configure whether the TRX should keep a history of message hashes | | |
| trx_turbo | Set TRX turbo mode: trx_turbo <shout_value> | | |
| trx_corrupt | Set TRX corruption mode: trx_corrupt <packet_type> <enable> <number_byte> | | |
| trx_intf | Force the TRX state machine into V4_INTF_TX | | |
| trx_time | Force a timesync across the network | - | |
| trx_rate | \<bandwidthID\>\<bitrateID\>[\<saveRFconfig\>]: Change the bit rate | | |
| trx_prop_set | \<group\>\<number\>\<value\>: write a set property cmd with group, number, value all in hex | | |
| relay_mode | \<meshing\> \<transmit\> [\<saveConfig\>]: Change the relay_mode | | |
| relay_flood | \<fullFlood\>: request a full flood | | |
| relay_prune | \<pruneFlood\>: request a prune flood | | |
| relay_prune_rule | \<threshold\>: set prune threshold | | |
| relay_bcast | \<bcastShoutEnable\>: enable broadcast shout | | |
| trx_reset | Reset the TRX state machine | | |
| trx_calib | Request a Si4460 fine calibration | | |
| ctx | Run a continuous transmission on a channel or frequency | | |
| tx-ber | Transmit a PN9 pattern to check bit error rate on a channel or frequency | | |
| ber | Transmit/Receive a PN9 pattern to check bit error rate on a channel or frequency | | |
| rx-ber | Expect to receive a PN9 pattern, to check RX BER on a channel or frequency | | |
| temp | Print the RF chain temperature | | |
| **set_region** | Set geofencing (will change frequencies and power on applicable configs) | | |
| rssi | Print the RSSI on the specified channel or frequency | | |
| rf_spi | Print the status of the RF SPI bus | | |
| set_pap | immediately set the Si4460 pap, but dont store the config | | |
| ant | Configure whether an antenna or test connector is expected | | |
| test | Disable or enable test mode (sleep) | | |
| z | Set test 2 with only one character | | |
| ble_state | Print various pieces of state for the BLE task | | |
| ble_dtm | Handle BLE DTM commands | | |
| ble_mac | Print the MAC address of the BLE | | |
| bluetooth | Enable or disable the bluetooth, and store the config | | "Not yet implemented" |
| **toggle_led** | Enable or disable the LED globally and store the config | [0, 1] | |
| echo | Echo and flash | - | |
| **dumpfreqs** | Print the current channel configuration | - | |
| **trx_info** | Print the current trx configuration | - | includes dumpfreqs |
| trx_prop | Print the current trx properties | - | |
| get_bcts | Print the BCTS that will be sent to a BLE client next | | |
| latched | Manipulate system latched errors | | |
| getsysinfo | Print system info as sent to the app | - | |
| profile | Take a profiling action: start, stop, print, bin, reset | | |
| **log** | Toggle general logging to this interface | - | |
| **usbble** | Allow BLE to be active when USB is connected and talking | [0, 1] | |
| lsble | Communicate with the NRF to get all GATTS statuses | | |
| corrupt_message | Corrupt the RAM copy of a message to test a handler | | |
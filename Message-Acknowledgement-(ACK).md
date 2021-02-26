ACKs are a special type of network packets, generated and transmitted transparently by the GTM device on successful reception of a peer-to-peer message addressed to one of its configured addresses.

Unlike standard messages, ACKs contain no source or destination address, no timestamp and no payload; only the 16-bit hash ID of the original message and the number of hops that the message took to reach the destination. 

In addition to the delivery status of the message, this also informs the original sender’s endpoint application about the network distance (number of hops) to destination, enabling it to adjust the [TTL setting](https://github.com/sybip/pyGT/wiki/Mesh-protocol#ttl) for further messages to the same destination.

In the radio protocol, ACKs are transmitted as control packets, without a data payload, and are relayed in the same way as messages. 
The initial TTL of the ACK packet is set by the GTM firmware to match the iniTTL of the original message.

See also:
* [Messages page](https://github.com/sybip/pyGT/wiki/Messages#message-lifecycle) for the role of ACKs in the message lifecycle.
* [Mesh Protocol page](https://github.com/sybip/pyGT/wiki/Mesh-protocol#ttl) for an explanation of TTL.
* [Radio Protocol page](https://github.com/sybip/pyGT/wiki/Radio-Protocol#packet-types)


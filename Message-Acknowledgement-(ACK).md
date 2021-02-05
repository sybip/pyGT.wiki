ACKs are a special type of network packets, generated and transmitted transparently by the GTM device on successful reception of a peer-to-peer message. 

Unlike standard messages, ACKs contain no source or destination address, no timestamp and no payload; only the 16-bit hash ID of the original message and the number of hops that the message took to reach the destination. 

In addition to the delivery status of the message, this also informs the original sender’s endpoint application about the network distance (number of hops) to destination, enabling it to adjust the [TTL setting](https://github.com/sybip/pyGT/wiki/Mesh-protocol#ttl) for further messages to the same destination.

See also:
* [Messages page](https://github.com/sybip/pyGT/wiki/Messages#message-lifecycle) for the role of ACKs in the message lifecycle.
* [Mesh Protocol page](https://github.com/sybip/pyGT/wiki/Mesh-protocol#ttl) for an explanation of TTL.
* [Radio Protocol page](https://github.com/sybip/pyGT/wiki/Radio-Protocol#packet-types)


Messages are the payload of the goTenna Mesh network. 

## Message lifecycle 
Let Alice and Bob be two goTenna Mesh users. Alice (sender) sends a message to Bob (destination).
1. Alice composes a text message in the endpoint application running on smartphone, tablet or computer. 
1. The application encodes the message in a standard format (that may include an encryption layer) and calculates and stores a [16-bit message hash ID](https://github.com/sybip/pyGT/wiki/GTH16-hash-algorithm) used to uniquely identify the message.
1. The application then transmits the message to Alice’s GTM device via Bluetooth or USB/serial API. 
1. Alice’s GTM device broadcasts the message on the radio packet network
1. Other devices within the radio reception range receive the message and may re-broadcast it according to the rules of the [mesh networking protocol](https://github.com/sybip/pyGT/wiki/Mesh-protocol), resulting in a multi-hop relay effect. 
1. Upon receiving the message, Bob’s GTM device recalculates the [16-bit message hash ID](https://github.com/sybip/pyGT/wiki/GTH16-hash-algorithm) and broadcasts a small [acknowledgement](https://github.com/sybip/pyGT/wiki/Message-Acknowledgement-(ACK)) packet (ACK) referencing that ID
1. Bob’s GTM device passes the message to Bob’s endpoint application via the API.
1. The application decodes the text message (with optional decryption) and presents it to Bob. 
1. The ACK packet (from step 6) is similarly relayed back to Alice’s GTM device.
1. Alice’s device passes the acknowledgement to Alice’s endpoint app via API.
1. Alice’s app marks the message as delivered based on the hash ID match and informs Alice. 

Not all types of messages follow the steps above exactly. For example, “shout” class messages don’t have a destination address and are displayed by all endpoints that can receive them, however they are not relayed by the network so their delivery is limited to receivers in the sender’s immediate radio range. 

## Message format

The message data is encoded using a nested TLV (type-length-value) scheme. The type and length fields are 1 byte each and the value is between 0-255 bytes. 

Example: `060a003fff555555555555aa0403ff0000` represents an element of type 6, length 10 bytes whose value is the binary string 003fff555555555555aa, followed by a second element of type 4, length 3, value ff0000, or `06/0a/003fff555555555555aa 04/03/ff0000`.

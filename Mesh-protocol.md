GoTenna Mesh uses an undocumented proprietary ad-hoc mesh networking protocol with the commercial name **Aspen Grove**. 

The protocol can be described as a datagram-oriented, adaptive TTL-controlled flood broadcast protocol. 

## Key concepts

### Nodes

In the goTenna Mesh network, each GTM device operates a dual role:
- as a **network endpoint**, it sends and receives messages for its own network address(es)
- as a **network relay**, it rebroadcasts messages for the other network participants according to the rules of the mesh protocol

Inline with network terminology, we refer to these devices as _nodes_. 

### Hops

In a radio mesh network, a hop is defined as the step of broadcasting a protocol packet over radio by a network node to **all other network nodes in range**. This is similar, though not identical to the concept of hops in Internet routing, where the protocol frames are passed to a single **next node** in a deterministic path, and reflects the **radiated** rather than directed nature of radio communications. 

Example: 
- two personal walkie-talkies communicating directly with each other: 1 hop;
- two professional 2-way radios communicating through a fixed repeater: 2 hops.


### TTL

To conserve network resources and optimize performance, there is a limit on the number of hops that a protocol packet is allowed to be relayed. Each packet has a downcounter field, which is decremented every time the packet passes through a network node. When the value reaches zero, the packet is no longer re-transmitted. 
The initial value of this hop counter field is called TTL (time-to-live) and represents the maximum number of hops that the packet may be forwarded by the network. 

In the goTenna mesh protocol, the TTL is set dynamically by the endpoint application for each message according to the protocol rules. 

Examples: 
* TTL=1 means the packet must not be forwarded at all; only nodes within the sender’s radio range can receive it. In the [goTenna app](https://github.com/sybip/pyGT/wiki/goTenna-App), shouts have TTL=1
* TTL=3 is the most commonly used value in the [goTenna app](https://github.com/sybip/pyGT/wiki/goTenna-App), and is best illustrated by the textbook multi-hop mesh networking scenario: Alice → Charlie → Dave → Bob (fencepost warning: count the arrows, not the nodes)

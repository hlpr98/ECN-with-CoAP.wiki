This page summarises our view of the problem and the solution ideas that we have. This page also provides the challenges that we face, doubts and queries that we have on each of the ideas.

# IDEAS

## IDEA 1: Implement ECN like mechanism in CoAP

### Summary of the Idea:

The objective of this idea is to use the ECN notification packages for better <b>calculation of RTT and RTO</b>. The implementation of this mechanism would be in the application layer, unlike the traditional transport layer implementation of ECN. Here the `end-point` would be setting the `ECN bits` of the `ACK` or `RST` or `the response` packets, if it is experiencing congestion or is not able to process the packets fast enough or when some other errors and difficulties are experienced. The ECN notifications could also be used as a <b>flow-control mechanism</b>, since CoAP has none.

It is important to note that, unlike ECN notifications which are sent by the `intermediate routers`, the solution mechanism discussed here mandates the ECN notifications to be sent from by the `end-points` alone. This is because the routers have access only to the network layer and transport layer information of the packets and not to the application layer information and it is in the Application layer that the ECP bits are set (since CoAP header where they are set, is part of Application layer).

### Challenges:

- Accommodating the 2 ECN bits in the CoAP header is the major difficulty since it is just 4 bytes long and is fit completely. Even though it is true that only few of the bits of `Code` field in the header are being used today, the others are reserved and are difficult to obtain for our use. We could work around this problem using the `Options` field.
- Detection of congestion at the Application layer.
- Implementation of flow-control at the Application layer.
- Changing the existing methods of RTT and RTO calculation to use the ECN notifications.
- When, how and for which type of requests should the ECN notification be sent?

### Doubts and queries:

- Would this mechanism work with the current policies of CoAP for declaring a communication to have failed?
- Why is there no flow-control mechanism in CoAP?
- What have been the difficulties in implementing a flow-control mechanism in CoAP?
- Why is a separate mechanism (the ECN notifications) required at the Application layer for RTT calculation, when we already have `ACK` and `RST` packets?
- To what extent would this mechanism help in congestion control?

## IDEA 2: Implement ECN in UDP

### Summary of the Idea:

CoAP is an application layer protocol, and traditionally it works with UDP as the transport layer protocol. Since ECN is implemented in the transport layer and the network layer, we think of implementing it in UDP. This would work similar to ECN with TCP and would help in <b>congestion control</b>.

### Challenges:

- UDP has a fully packed 8 byte header, hence it would be impossible to accommodate the 2 bits, that ECN requires, in the UDP header. Hence we would have to look into some other ways to accommodate the 2 bits, for instance, by using hashing or xor or some other type of encoding.
- Implementation of Congestion control in UDP using ECN notifications.

### Doubts and queries:

- Does our approach require any changes in the routing protocols?
- Are the 2 extra bits really required?

## NOTE:
We note here that, the proposed IDEA 1 is a simpler problem than the IDEA 2 (which might very well be impossible to solve).
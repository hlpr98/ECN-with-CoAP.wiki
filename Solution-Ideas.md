This section summarises our view of the problem and the solution ideas that we have. This page also provides the challenges that we face, doubts and queries that we have on each of the ideas.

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

<hr></hr>

This section summarises the solution method we came up with for incorporating ECN with CoAP. It portrays the incremental development in the solution. 

# SOLUTION

## Date : October 13

<h3>TODO : </h3>Figure out a way to accommodate ECN notification bits in CoAP header

### Solution:
The ECN notification bits can be accommodated in the `CODE` field of the CoAP header. Presently the `CODE` field values
1.00 to 1.31, 6.00 to 6.31 and 7.00 to 7.31 are reserved and unused.

We did not go with the idea of using the `OPTION` field bits for this purpose because of the importance it carries and the community's ethic toward it.

## TODO : 
Figure out which type of messages would have ECN notifications.

### Solution :
We think that it is logical to have ECN notifications only for those messages which require reliable transmission. And since the only type of message that provides reliable transmission in CoAP is <b>Confirmable message (CON)</b>, only CON messages will have the ECN notifications.
 
<h3>TODO : </h3>Figure out way to let each end point know that the other end point in ECN capable or not

### Solution:
Since only every message (from the application) is fragmented and sent as a series of packets, it is safe to assume that each message (from the application) transmitted is fragmented into at least 2 packets at the CoAP level. Hence the first packet of the bunch can carry the information about the ECN capability of <b>Host A</b> to <b>Host B</b> and the ACK to this packet from <b>Host B</b> could carry the ECN capability of <b>Host B</b> and this would be similar to the <b>ECN initialisation</b>. Since CoAP follows <b>Stop and Wait</b> for the CON packets, which implies any other packet of the message (from the application) will be able to use the ECN initialisation data obtained from the first packet transmission, this solution would work.

### Challenges & Doubts:

- How to have ECN initilisation when the first packet itself experiences congestion?
- Is it necessary to solve the issue of "first packet itself experiencing congestion"?

### Discovery :
Core CoAP messages must be small enough to fit into their link-layer packets (~ 64 KiB for UDP) but, in any case the RFC states that:
- it SHOULD fit within a single IP packet to avoid IP fragmentation (MTU of 1280 for IPv6). If nothing is known about the size of the headers, good upper bounds are 1152 bytes for the message size and 1024 bytes for the payload size;
or less to avoid adaptation layer fragmentation (60-80 bytes for 6LoWPAN networks);
- if you need to transfer larger payloads, this IETF draft extends core CoAP with new options for transferring multiple blocks of information from a resource representation in multiple request-response pair (so you can transfer more than 64KiB per message).

Hence the given solution works only for a few CoAP transmissions since most of them are non fragmented messages.
Here we summarise the papers we have listed to be read as a part of the Week 1 checklist.

## CoAP over TCP (RFC 8323)
CoAP (Constrained Application Protocol) is originally designed to be used over UDP. This document discusses the changes required to use CoAP over TCP.

### Advantages and Disadvantages
Advantages of using CoAP over TCP instead of UDP are:
* Blocking of UDP packets by some of the networks, especially in the enterprise networks.
* Different NAT traversal behaviour between TCP and UDP. For example, the NAT binding timeout for UDP connections is usually smaller (160 seconds by default) than the timeout for TCP connections (386 minutes).
* Better flow control and congestion control mechanisms in TCP than in CoAP over UDP.

Larger packet sizes, more memory requirements and more round trips in TCP restrict the use of CoAP over TCP to only those regions where the network doesn't support UDP packets.


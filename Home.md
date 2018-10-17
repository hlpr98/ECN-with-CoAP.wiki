<h1><center>Welcome to the ECN with CoAP wiki!</center></h1>

<h2>About:</h2>
CoAP (Constrained Application Protocol) is usually used for communication in IoT devices. It uses UDP in the transport layer. The major upside is its ability to communicate in highly congested(network traffic) and resource-limited scenarios.

<a href = "https://en.wikipedia.org/wiki/Explicit_Congestion_Notification">Explicit Congestion Notification (ECN)</a> is an extension to the Internet Protocol and to the Transmission Control Protocol. 

This project aims to use principles of ECN along with CoAP by manipulating UDP. If possible, we plan to replace Theoretical RTT calculations by using notifications of ECN.

<h3>Week 1: October 1 to October 7</h3>

- [x] Assignment of the project topic.
- [x] Create the wiki page
- [x] Study about CoAP (Constrained Application Protocol) over TCP and TLS [(RFC 8323)](https://datatracker.ietf.org/doc/rfc8323/)
- [x] Read about CoAP.
- [x] Read about [CoAP Congestion Control for the Internet of Things](https://ieeexplore.ieee.org/document/7509394) 

<h3> Week 2: October 8 to October 14 </h3>

- [x] Read about ECN ([RFC 3168](https://tools.ietf.org/pdf/rfc3168.pdf) and [RFC 5562](https://tools.ietf.org/pdf/rfc5562.pdf))
- [x] Learn to work with Wireshark.

[In Progress] Understand the architecture of Contiki.

[Held off] Discover the implementation details on how UDP is used by CoAP in Contiki.

[Held off] Run some example simulations on COOJA. Mainly, Server-Client without Border router and Server-Client with Border router.

<h3> Week 3: October 15 to October 21 </h3>

- [ ] Come up with a way to incorporate ECN with CoAP.

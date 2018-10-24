# Contiki
In this page, we will be covering the file structure of Contiki and some of the files relevant for this project.  
  
For our project, we are concerned with two main layers: the IP layer and the CoAP layer. Here we will try to identify the header data structure of both the layers and the modules involved in processing them.

The source code for all these components are found in the path: [contiki/core/net](https://github.com/contiki-os/contiki/tree/master/core/net)

## IP header
The source code for the uIP TCP/IP stack is present in the file: [uip.h](https://github.com/contiki-os/contiki/blob/master/core/net/ip/uip.h).  
  
**uIP** (also called as micro IP) is an open source implementation of the TCP/IP network protocol stack intended for use with tiny 8-bit and 16-bit micro-controllers. As Contiki is mainly used in IoT environment, it uses uIP by default. uIP is fully compliant with the RFCs that define TCP, UDP and IP (It also implements the mandatory maintenance protocol ICMP).

The IP header is located in line 1706 in the uip.h file.
![IP header](https://github.com/hlpr98/ECN-with-CoAP/tree/master/Images/Contiki)  
The IP header data structure has the following components:  
* 
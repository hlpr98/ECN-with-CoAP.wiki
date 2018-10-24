# Contiki
In this page, we will be covering the file structure of Contiki and some of the files relevant for this project.  
  
For our project, we are concerned with two main layers: the IP layer and the CoAP layer. Here we will try to identify the header data structure of both the layers and the modules involved in processing them.

The source code for all these components are found in the path: [contiki/core/net](https://github.com/contiki-os/contiki/tree/master/core/net)

## IP header
The source code for the uIP TCP/IP stack is present in the file: [uip.h](https://github.com/contiki-os/contiki/blob/master/core/net/ip/uip.h).  
  
**uIP** (also called as micro IP) is an open source implementation of the TCP/IP network protocol stack intended for use with tiny 8-bit and 16-bit micro-controllers. As Contiki is mainly used in IoT environment, it uses uIP by default. uIP is fully compliant with the RFCs that define TCP, UDP and IP (It also implements the mandatory maintenance protocol ICMP).

The IP header is located in line 1706 in the uip.h file.  
  
![IP header](https://github.com/hlpr98/ECN-with-CoAP/blob/master/Images/Contiki/IP_header.png)  
  
The IPv6 header data structure has the following components:  
* **vtc**: An element of data type **uint8**, it contains both the ***Version*** field (byte 0 to byte 3) and part of ***Traffic Class*** field (byte 4 to byte 7).
* **tcflow**: An element of data type **uint8**, it contains the remaining part of ***Traffic Class*** field (byte 8 to byte 11) and a part of ***Flow Label*** field (byte 12 to byte 15).
* **flow**: An element of data type **uint16**, it contains the remaining part of ***Flow Label*** field (byte 16 to byte 31).
* **len**: An array of 2 elements, both of type **uint8**, it contains the ***Payload length*** field (byte 32 to byte 47).
* **proto, ttl**: Elements of data type **uint8**, it contains the ***Next Header*** field (next layer protocol, byte 48 to byte 55) and the ***Time-to-live*** field (hop limit, byte 56 to byte 63) respectively.  
  
Since the ECN bits are present as byte 10 and byte 11 in the Traffic Class header, ***ECN bits are present as the third and fourth bits in the 'tcflow' element*** of the IP header data structure.  
  
![ECN in IPv6](https://github.com/hlpr98/ECN-with-CoAP/blob/master/Images/Contiki/ECN_in_IPv6.png)  

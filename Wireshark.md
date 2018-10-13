Wireshark is a free and open-source packet analyzer. It is generally used for network troubleshooting, analysis, software and communications protocol development, and education.

Here we restrict our discussion on Wireshark to the point of view of the project, i.e., analysing the CoAP packets.

## Why do we need Wireshark?
The aim of our project is to introduce the functionality of ECN into CoAP. We will be modifying some of the headers in the CoAP packets (both in the application layer and in the transport layer). We must be able to test our implementation so that it functions as expected. Hence we must be able to identify and monitor the changes in the header files of each packet under observation.  
Some of the features of Wireshark which assists us in the packet analysis are:
* Wireshark supports hundreds of protocols, including CoAP. Hence the headers in the CoAP packets are already segregated.
* It supports live capture and offline analysis.
* It has one of the most powerful display filters. Hence it is easier to filter out CoAP packets, and also filter packets going in and out of a particular IP address.

## Wireshark features
### Packet sniffing from various communication media
![Image 001](https://github.com/hlpr98/ECN-with-CoAP/blob/master/Images/Wireshark-001.png)
Wireshark can capture and read live data from many media like Wireless LAN (wlp2s0), different Virtual Networks (vmnet1 and vmnet8), Loopback (lo), Ethernet (enp3s0), Bluetooth (bluetooth0) and many more. We can choose to analyse packets from any of the media or all of them (all).
### CoAP filter
Once the media is chosen, Wireshark captures all the packets flowing in and out of the device (on which the software is running) through the media. A screenshot of the captured packets is displayed below:  
  
![Image 002](https://github.com/hlpr98/ECN-with-CoAP/blob/master/Images/Wireshark-002.png)
  
We need to analyse only the CoAP packets. Hence we need to filter only the CoAP packets. This is the screenshot of the packets after applying the filter:  
  
![Image 003](https://github.com/hlpr98/ECN-with-CoAP/blob/master/Images/Wireshark-003.png)

*TODO*: Analysis of packet headers.
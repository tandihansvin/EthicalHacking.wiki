## What is protocol tunneling ?
A tunneling protocol enables a network user to access a network service that the particular services is not provided or supported straightforwardly. In tunneling, a data are chunking into smaller pieces called packets, then the packets move along a tunnel for transport. When the packet move through a tunnel, a process called encapsulation occurs. In this case encapsulation means adding a new header to the packet. Tunneling is also known as port forwarding. 

## Why can protocol tunneling be helpful ?
The most crucial thing of tunneling a protocol is to allow an unknown(not provided) protocol to run over a network that does not support that particular protocol. For example, running IPv6 over IPv4, etc. Protocol tunneling also can be used as "safe movement" to forward packets from private network to public network.

## Demonstration
Goal: Forwarding packets using ssh tunnel.<br>
Idea:<br>
![](https://github.com/tandihansvin/EthicalHacking/blob/master/10.%20Protocol%20Tunneling/5.jpg)<br>
Your current IP.<br>
![](https://github.com/tandihansvin/EthicalHacking/blob/master/10.%20Protocol%20Tunneling/1.jpg)<br>
Creating ssh tunnel.<br>
![](https://github.com/tandihansvin/EthicalHacking/blob/master/10.%20Protocol%20Tunneling/2.jpg)<br>
Set up your browser to create socks proxy using our ssh tunnel.
![](https://github.com/tandihansvin/EthicalHacking/blob/master/10.%20Protocol%20Tunneling/3.jpg)<br>
Your IP has changed.<br>
![](https://github.com/tandihansvin/EthicalHacking/blob/master/10.%20Protocol%20Tunneling/4.jpg)<br>

Thanks to [@anakaiti](/anakaiti) for help me to understand this topic.
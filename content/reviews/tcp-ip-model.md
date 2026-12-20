+++
title = 'TCP/IP Model'
date = 2026-11-28T17:53:49-06:00
author = "\nRoy Alvarez"
tags = ["khan academy", "computer science principles", "internet", "world wide web", "protocols", "model", "TCP", "IP"]
draft = false
+++

## Overview
In this section, we will learn a model to help remembor the layers of the internet, and walk through some examples of what protocols are being used when we navigate the web.

### Internet Protocol Suite Model (TCP/IP)
Many of the protocols are stacked atop of another protocol, adding functionality to the existing model.

We can use what we learned so far to build a mental model for the layers of the internet. Note that this model does not accound for everything in IPS.
1. Application Layer.

The application layer has http,DNS and TLS.

2. Transport Layer.

The transport layer has TCP and UDP.

3. Network Layer.

The network layer has IP.

4. Link Layer.

The link layer has ethernet and wireless LAN.

#### Link Layer
The link layer is the infrastructure making it possible for two computers to send data to one another.

Both computers send data in either electromagnetic signals  or radio waves by way of a wired or wireless connection. The signal is then interpreted as bits.

The physical type of the connection has an effect on bitrate and bandwidth, the number of bits being sent per second, and how many bits can be sent per second.

#### Network Layer
The network layer comes into play once the topology of the network extends to more than 2 computers. We need some sort of way to know where the data should be recieved.

Thus, we have the IP, giving unique IP addresses out to interconnected computers on the network.

moreover, we also need to efficiently send data in the network so that it can be used practically.

Thus, we have routers connected to the network whose main priority is to ensure the data flows to its destination and prevent congestion in the network. This comes from the Internet Routing Protocol.

#### Transport Layer
The transport layer handles IP packets from the Network layer.

TCP is one protocol promising IP packets a reliable transit to its destination by ensuring a three way handshake connection.

While UDP is another, it is less reliable but fast.

#### Application Layer
What that data do though?

The data can be used to send emails, post content, or read articles. All of which is most likely done on the world wide web.

The world wide web uses http, and we need an application to use it. The browser uses the web to search for resources ( via URL),  and then the browser can use DNS to turn that URL to an IP address where the resource is being hosted at.

When some of that data consists of sensitive information, we need a secure way to encrypt the data.

Thus, we use The Transport Layer Security Protocol (TLS). It uses algorithms to encrypt the data.

We then use certificate athorities to have some level of trust in the data encryption.

### Practicality of the IP Stack
When data is sent through the internet, it does not use evry single protocol from each layer. Rather, the data is at least guaranteed to use one protocol from each layer.

Lets see the kinds of protocols used when searching the web.
1. type an URL not locally cached.
2. DNS request for the IP is sent.
3. The application layer uses DNS, the transport layer uses UDP, the network layer uses IP, and the link layer uses both ethernet and wireless LAN.
4. We then fetch the webpage or resource we want from the IP address so we send an http request.
5. The application layer uses http, the transport layer uses TCP, the network layer uses IP, and the link layer uses both ethernet and wireless LAN.

Alternatively, if the http request contains sensitive data:
* The application layer uses http and TLS, the transport layer uses TCP, the network layer uses IP, and the link layer uses both ethernet and wireless LAN.


## Summary
The Internet Protocol Suite can be remembered by using the TCP/IP model, application layer, transport layer, network layer, and link layer. When we are using the internet protocol stack, it is important to know that only certain protocols are being used from each layer.

<<[Go to previous section: System Scalability]({{% relref "/reviews/system-scalability.md" %}}) || [Go to next section: Open Protocol]({{% relref "/reviews/open-protocol.md" %}})>>
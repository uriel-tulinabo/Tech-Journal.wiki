# Glossary — NET-150-01

## Textbook — Chapter 1

#### protocol
A set of rules established for users to exchange information

#### topology
Architecture of a network

## Labs

#### firewall
A security system (hardware or software) that monitors and controls incoming and outgoing network traffic based on set rules, blocking unauthorized access while allowing legitimate traffic through.

#### ipconfig
A Windows command-line tool that displays your computer's network configuration, including IP address, subnet mask, and default gateway.

#### ipconfig /all
An extended version of `ipconfig` that shows additional details, including the physical (MAC) address and DNS servers.

#### ping
A command used to test connectivity between your computer and another device or server by sending small data packets and measuring the response time.

#### default gateway
The device (usually a router) that connects your local network to outside networks, like the internet. Traffic leaving your network passes through it first.

#### subnet mask
A number that defines which part of an IP address refers to the network and which part refers to individual devices on that network.

#### MAC address (Physical Address)
A unique hardware identifier assigned to a device's network adapter, used for identifying it on the local network.

#### DNS server
A server that translates human-readable domain names (like google.com) into numeric IP addresses that computers use to locate each other.

#### tracert (traceroute)
A command-line tool that shows the path data takes across a network to reach a destination, listing each router it passes through (see [hop](#hop)).

#### nslookup
A command-line tool used to query the Domain Name System (DNS) to find the IP address(es) associated with a domain name.

#### TTL (Time To Live)
A value in a network packet that limits how many hops (routers) it can pass through before being discarded.

#### hop
Not a device itself — a hop is one "jump" a packet makes as it passes through a router on its way to a destination. The number of hops in a traceroute tells you how many routers the data passed through.

#### IP address
A unique numeric address assigned to a device on a network, used to identify and locate it so data can be sent to the right destination (e.g., 192.168.0.1).

#### router
A physical device that connects different networks together and directs data between them, choosing the best path for it to travel.

## Lectures
#### OSI (Open Systems Interconnection)
A 7-layer framework that standardizes how two computers communicate over a network, from the physical hardware up to the applications people use.

## Lab 2-1: Intro to Packet Tracer

### Switch

A network device that connects multiple devices (PCs) within a LAN and forwards data only to the specific port/device it's intended for, based on MAC address.

### Router

A network device that connects different networks together and directs (routes) traffic between them, typically based on IP address.

### Straight-through Cable

An Ethernet cable where the wire order is identical on both ends (pins match 1-to-1). Used to connect *dissimilar* devices — e.g., a PC to a switch.

### FastEthernet0

A type of Ethernet interface/port that supports speeds up to 100 Mbps. The "0" indicates the interface number on the device.

## Textbook — Chapter 5 Interconnecting the Lans

### segment 

a section of a network separated by bridges, switches, and routers

### Bridge

is a layer 2 device in the OSI model. A networking device that uses MAC address information to forward data and interconnect LANs

### port 

An input/output connection on a networking device

### Bridge Table

A list of MAC addresses and port locations for hosts connected to the bridge ports

### Association

An indication that the destination address is for a networking device connected to one of the ports on a bridge

### Broadcast Storm

Excessive amounts of broadcasts

### Network Slowdown

Degraded network performance

### ARP Cache

Temporary storage of MAC addresses recently contacted

### ARP Table

Another name for the ARP cache

### Transparent Bridge

A bridge that interconnects two LANs running the same type of protocol

### Translation Bridge

A bridge that is used to interconnect two LANs that are operating two different networking protocols

### Layer 2 Switch

An improved network technology that provides a direct data connection for network devices in a LAN

### Multiport Bridge

Another name for a layer 2 switch

### Multicast

A situation in which messages are sent to a specific group of hosts on a network

### Managed Switch

A switch that allows a network administrator to monitor, configure, and manage select network features

### Dynamic Assignment

A process in which MAC addresses are assigned to a port when a host is connected

### Static Assignment

A process in which a MAC address has been manually assigned to a switch port

### Secure Address

An address with which a switch port automatically disables itself if a device with a different MAC address connects to the port

### Aging Time

The length of time a MAC address remains assigned to a port

### Isolating the Collision Domains

Breaking a network into segments, where a segment is a portion of the network where the data traffic from one part of the network is isolated from the other networking devices

### Content Addressable Memory (CAM)

A table of MAC addresses and port mapping that a switch uses to identify connected networking devices

### Flooding

The term used to describe what happens when a switch doesn’t have the destination MAC address stored in CAM and transmits a packet out all switch ports except for the port where the packet was received

### Broadcast Domain

An area in which any network broadcast sent over the network is seen by all networking devices

### Store-and-Forward

A mode in which an entire frame of data is received before any decision is made regarding forwarding the data packet to its destination

### Switch Latency

The length of time a data packet takes from the time it enters a switch until it exits

### Cut-Through

A mode in which a data packet is forwarded to the destination as soon as the destination MAC address has been read. which has two forms: 
 * Fast-forward: This mode offers the minimum switch latency. The received data packet is sent to the destination as soon as the destination MAC address is extracted.
 * Fragment-free: In this mode, fragment collisions are filtered out by the switch. 

### Fragment collisions

collisions that occur within the first 64 bytes of the data packet.

### Adaptive cut-through

This mode is a combination of the store-and-forward and cut-through modes. The cut-through mode is used until an error threshold has been exceeded. The switch mode changes from cut-through to store-and-forward when the error threshold has been exceeded.

### Error Threshold

The point at which the number of errors in the data packets has reached a threshold, and the switch changes from cut-through mode to store-and-forward mode

### Network Address

Another name for a layer 3 address

### Logical Address

The IP address location of a network and the address location of a host in a network

### Router Interface

The physical connection where a router connects to a network

### Console cable 
 Used to connect the console input to the serial port on a computer

### Media Converter

A device used to adapt a layer 1 (physical layer) technology to another layer 1 technology

### Default gateway: the device a PC sends traffic to when the destination is on a different network.
### Multilayer switch: a switch that can also route (Layer 2 + Layer 3).
### Routed port: a switch port set with `no switchport` so it can have an IP address.
### NVRAM: memory that keeps the saved (startup) config after a reboot.






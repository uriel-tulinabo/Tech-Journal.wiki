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

### Straight-through cable — An Ethernet cable where the wire order is identical on both ends (pins match 1-to-1). Used to connect dissimilar devices — e.g., a PC to a switch.

### Crossover cable — An Ethernet cable with the wire order swapped on one end. Used to connect similar devices directly — e.g., PC to PC, or switch to switch.

### FastEthernet0 (Fa0) — A type of Ethernet interface/port that supports speeds up to 100 Mbps. The "0" indicates the interface number on the device (e.g., first port).

### Switch — A network device that connects multiple devices (PCs) within a LAN and forwards data only to the specific port/device it's intended for, based on MAC address.

###Router — A network device that connects different networks together and directs (routes) traffic between them, typically based on IP address.
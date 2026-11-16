# NET-150-01 — Labs

[← Back to Tech Journal](NET‐150‐01) · [Lecture Notes](NET‐150‐Lecture‐Notes) · [Vocabulary](Vocabulary)

---

## [8/28/2026] — Network Discovery Lab

### Key Points
- Turned off [Windows Defender Firewall](Vocabulary#firewall) (Private + Public) so classmates could ping my system
- Used [`ipconfig`](Vocabulary#ipconfig) and [`ipconfig /all`](Vocabulary#ipconfig-all) to find [IP address](Vocabulary#ip-address), [subnet mask](Vocabulary#subnet-mask), [default gateway](Vocabulary#default-gateway), [MAC address](Vocabulary#mac-address-physical-address), and [DNS servers](Vocabulary#dns-server)
- Used [`ping`](Vocabulary#ping) to test connectivity to my default gateway, to www.google.com, and to a classmate's IP
- Local ping (classmate) was under 1ms; ping to Google was 8-9ms — local traffic is much faster since it doesn't leave the network, while Google traffic crosses many [routers](Vocabulary#router) on the internet
- Used [`tracert`](Vocabulary#tracert-traceroute) www.google.com to see the path/[hops](Vocabulary#hop) data takes to reach a destination — my trace showed 10 hops, including named routers like `core1.alba.net.internet2.edu`
- Used [`nslookup`](Vocabulary#nslookup) to look up domain-to-IP mappings — bing.com resolved to 4 IP addresses, www.champlain.edu resolved to 3

### Concepts I Needed More Help With
- Had a hard time figuring out how to open the command prompt on Kali Linux. Looked it up on Google and found a simple shortcut to use: **Ctrl+Alt+T**.

---

## [09/01/2026]- Lab 2-1: Intro to Packet Tracer and Deploying/Pinging Devices

* Registered for a Cisco Skills for All account, which grants access to Cisco Packet Tracer. Downloaded a file containing the pre-built network setup.

* To deploy devices: the device icons are organized in rows at the bottom of the screen — one row has end devices (PCs), another has [switches](Vocabulary#switch), [routers](Vocabulary#router), etc. To add a device, click its icon, then drag it onto the workspace. Same process for both PCs and switches.

* To cable devices: used a copper [straight-through cable](Vocabulary#straight-through-cable). Clicked the source PC, selected [FastEthernet0](Vocabulary#fastethernet0), then clicked the target switch and selected the corresponding port. Repeated this for each PC.

* To access the command line on a Packet Tracer PC: click the PC → Desktop tab → Command Prompt.

---

## [9/07/2026] — Observing LAN Activity Lab

### Key Points
Used Wireshark to capture and inspect ICMP traffic to identify MAC addresses of my workstation and default gateway, both for local and external destinations.

### Useful commands/instructions:

* Display filter for gateway/host traffic: ip.addr == <IP>
* Display filter for ICMP only: icmp
* Display filter for DNS only: dns
* ipconfig (Windows) / ip route (Linux) — to find your default gateway IP
* In Wireshark, expand Ethernet II in the packet details pane to see Source/Destination MAC addresses
* Expand Domain Name System (response) → Answers to see resolved IP addresses (A records) and CNAME chains

### Problems/troubleshooting:

Typed a raw IP address (10.0.17.2) into the filter bar without a field name, which Wireshark rejected ("is neither a field nor a protocol name"). Fixed by using the proper syntax: ip.addr == 10.0.17.2.

### What is a MAC address and what are its components?: 
A MAC address is a unique 48-bit (6-byte) identifier assigned to a device's NIC, used to identify it on a local network. Written as 12 hex digits; the first 6 are the vendor code (OUI), the last 6 uniquely identify the device. It operates at Layer 2 (Data Link), unlike IP addresses, which operate at Layer 3 and handle routing across networks.

### How to get a MAC address: 
Check it locally with ipconfig /all (Windows) or ip link / ifconfig (Linux/macOS).

### what is Wireshark and how to use it?:
Wireshark is a network protocol analyzer that captures and displays live network traffic in detail. To use it: select an interface, click the shark-fin icon to start capturing, apply a display filter (e.g., icmp, dns, ip.addr == x.x.x.x) to narrow results, then click a packet to inspect its layers (Ethernet, IP, protocol) in the details pane below.

### How to find a protocol in Wireshark:
 Type the protocol name directly into the display filter bar (e.g., icmp, dns) and press Enter/click the arrow to apply it; this shows only packets using that protocol.

---

## [09/08/2026] Lab 3.1: ARP Observation

**Summary:** Cleared my ARP cache, captured traffic in Wireshark while pinging my gateway and a neighboring host, and analyzed the resulting ARP requests and replies to see how MAC and IP addresses are resolved on the LAN.

### Useful commands

- `arp -a` view current ARP cache
- `arp -d <ip>` delete a specific ARP entry
- `sudo ip -s -s neigh flush all` flush the entire ARP cache (how to dump the ARP cache in Linux)
- `ip route show` / `ip r` view routing table and default gateway
- `ip route | grep default` quickly find the default gateway
- Wireshark display filter: `arp` isolate ARP traffic only

### Problems & troubleshooting

- **"arp: need host name"** ran `arp -d` with no target. Fix: give it an IP (`arp -d <ip>`), or use `sudo ip -s -s neigh flush all` to clear the whole table at once.
- **"Option -S is unknown"** — mistyped the flush command with uppercase `-S`. The `ip` command is case-sensitive; correct form is `sudo ip -s -s neigh flush all`.

### Reflection

Broadcast ARP finds unknown MACs; cached ones are sometimes quietly re-verified with a unicast instead. Traffic leaving the subnet goes to the gateway's MAC, since ARP can't reach past the local broadcast domain.

---

## [09/11/2026] Lab 3-2 - Exploring Broadcast Domains

**Summary:** In this lab, my partner and I pinged each other's workstations and pinged an external address (8.8.8.8) while capturing traffic in Wireshark, comparing source and destination MAC addresses at Layer 2 to see how they behave differently from IP addresses across local vs. multi-hop connections.

**Useful commands/instructions:**
- `ping <IP address>` — used to generate ICMP traffic between the two workstations and to an external address
- `ipconfig` (Windows) / `ifconfig` or `ip a` (Linux) — used to confirm my own IP and MAC address before starting the capture
- Wireshark display filter `icmp` — used to isolate the ping packets from all other captured traffic and make the MAC addresses easier to find

**Problems and troubleshooting:** At one point I was pinging my own IP address by mistake, and as a result Wireshark wasn't capturing any traffic. This happened because pinging your own IP stays on the loopback interface and never actually goes out over the network adapter Wireshark was capturing on. I fixed it by double-checking my partner's actual IP with `ipconfig`/`ifconfig` and re-pinging the correct address, which produced traffic that Wireshark could capture.

We also pinged 8.8.8.8 (an address outside our network) and looked at the reply's MAC addresses. The source MAC on the reply wasn't Google's — it was our default gateway's. That's because MAC addresses only work for one hop at a time, while IP addresses stay the same the whole way. The reply's IP (8.8.8.8) doesn't change on its way back to us, but the MAC address changes at every hop along the way. By the time the reply gets to our network, the last device to hand it off is our gateway, so the gateway puts its own MAC as the source before sending it to us. We never see Google's real MAC — it's too many hops away.

---

## [09/15/2026] – Lab 4-2: Intro to Subnetting

### Overview
This lab focused on subnetting a `/24` network (`192.168.1.0/24`) into smaller subnets to support a topology with three departments (Ireland, Joyce, Skiff) and two router-to-router links. The goal was to replace placeholder labels with actual PCs, connect them to the correct switches, assign IP addressing based on subnet calculations, and then configure the routers themselves so traffic could actually flow between sites.

### Difficulties

- I got confused about where a subnet block starts and ends. For example, a block of 32 addresses goes from `.0` to `.31`, not `.0` to `.32`. This is because counting starts at 0, not 1. The same off-by-one issue came up again when calculating broadcast addresses — I kept adding the full block size instead of `block size − 1`, which caused me to be one address too high every time.
- I learned that not every subnet has to be the same size. Subnets 1–3 needed a `/27` (30 usable hosts), but the two router-to-router links only needed 2 hosts each. That meant those two links could use a smaller `/30` subnet instead. At first, I wasn't sure if the assignment wanted all subnets to be the same size (`/27`) or wanted the smaller size for the two links, so I emailed my professor to ask.
- My router interfaces had no IP address and were **administratively down** by default — I had to manually check "Port Status: On" for every interface (both LAN and Serial), or nothing would communicate through them at all, even with a correct IP configured.
- Serial links introduced a new problem: **clock rate**. One end of every serial cable is DCE and the other is DTE — only the DCE side has a clock rate field, and if it's left blank, the link stays down even with correct IPs and Port Status both set. I had to click into each serial interface to check which side showed the clock icon before I knew which router needed the clock rate set.

### New Concepts / Skills Covered

- **CIDR notation and subnet masks:** how `/27` translates to `255.255.255.224`, and how to convert between CIDR prefix, binary mask, and decimal mask.
- **Bit borrowing:** calculating how many bits to borrow from the host portion based on the number of subnets needed.
- **Block size / address ranges:** calculating total addresses per subnet (`2^host bits`), and identifying the network address (first), usable host range (middle), and broadcast address (last) within each block.
- **IP addressing in Packet Tracer:** assigning static IPs, subnet masks, and default gateways to PCs via Desktop → IP Configuration.
- **Router interface configuration:** assigning IP addresses and subnet masks to `GigabitEthernet` (LAN-facing) interfaces, and understanding that a router's LAN interface IP is what PCs use as their default gateway — by convention, the first usable host address in that subnet.
- **RIP (Routing Information Protocol):** a dynamic routing protocol where routers automatically share known networks with each other instead of requiring every route to be entered manually.
- **DTE vs. DCE:** on a serial link, one end (DCE) needs a clock rate manually set, and the other end (DTE) does not.
- **Commands experimented with:**

```
router rip
version 2
no auto-summary
network 192.168.1.0
network 192.168.1.96
```

- **Troubleshooting:** using Packet Tracer's Simulation Mode and Event List to trace exactly how far a packet travels before failing, which helped isolate problems.

---

## [9/22/2026] — Lab: Router Configuration and Subnetting (3 Subnets)

### Summary
Configured a router with 3 interfaces (Fa1/0, Fa0/0, Fa6/0) to connect 3 different subnets (192.168.1.0/26, .64/26, .128/26) and verified routing and connectivity between PCs on each subnet.

### Useful Commands
- `show ip interface brief` — quick table of all interfaces, their IPs, and up/down status
- `show ip route` — shows the router's routing table, including directly connected subnets
- `netstat -r` (on a PC's Command Prompt) — shows the PC's own routing table and default gateway

### Problems & Troubleshooting
- Cross-subnet pings initially failed even though same-subnet pings worked. Used `show ip interface brief` and `show ip route` to confirm all three router interfaces were up and correctly connected, which ruled out the router itself. The actual cause turned out to be that I had mixed up which FastEthernet interface connected to which switch/PC group — as a result, the PCs' IP addresses and default gateways didn't match the subnet actually assigned to the interface they were physically connected to. Fixed by re-checking the topology diagram to correctly match each PC's subnet/gateway to its actual connected interface.

### How did you connect to a router?
In Packet Tracer, I clicked on the router icon in the topology to open its configuration window. I first went to the **Physical tab** to power off the router and add the needed modules. Then I went to the **Config tab** and selected each interface individually to enter its IP address and subnet mask directly through the GUI, and turned the interface on (Port Status).

---

## [10/2/2026] Lab 6 VLSM:Subnetting

**Lab 6.1: PPC Subnetting and Network Build (Packet Tracer)**

### Summary
In this lab I designed a VLSM subnet scheme for PPC's 172.16.0.0/16 network, then used it to add and configure PCs in a Packet Tracer starter file, tested connectivity between the North America and Mumbai divisions, and practiced saving router configurations.

### Background
All of PPC's hosts were on one network, which was hurting performance. Each division needed its own subnet sized to its host requirement:

- **North America:** Sales (1200 hosts), Accounting (24, including the gateway), HR (10)
- **Mumbai:** Manufacturing (612 hosts), Engineering (31)
- **WAN link** between the two routers (2 hosts)

### What I Needed
- Cisco Packet Tracer and the starter file (net150Lab6.1.Starter.pkt)
- My subnet table from Deliverable 1
- The starter file already had both routers configured with the first usable address in each subnet, with static routes set. My job was to add two PCs to each switch and configure them.

### Subnet Plan (Deliverable 1)
I subnetted from largest to smallest so the blocks fit without overlapping.

| Division | Hosts | CIDR | Network | First Usable | Last Usable | Broadcast |
|---|---|---|---|---|---|---|
| Sales | 1200 | /21 | 172.16.0.0 | 172.16.0.1 | 172.16.7.254 | 172.16.7.255 |
| Manufacturing | 612 | /22 | 172.16.8.0 | 172.16.8.1 | 172.16.11.254 | 172.16.11.255 |
| Engineering | 31 | /26 | 172.16.12.0 | 172.16.12.1 | 172.16.12.62 | 172.16.12.63 |
| Accounting | 24 | /27 | 172.16.12.64 | 172.16.12.65 | 172.16.12.94 | 172.16.12.95 |
| HR | 10 | /28 | 172.16.12.96 | 172.16.12.97 | 172.16.12.110 | 172.16.12.111 |
| Router link | 2 | /30 | 172.16.12.112 | 172.16.12.113 | 172.16.12.114 | 172.16.12.115 |

### PC Configuration
Each switch got two PCs: the first set to the 2nd usable address (the 1st is the gateway) and the second set to the last usable address.

| Division | PC 1 (2nd usable) | PC 2 (last usable) | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| Sales | 172.16.0.2 | 172.16.7.254 | 255.255.248.0 | 172.16.0.1 |
| Accounting | 172.16.12.66 | 172.16.12.94 | 255.255.255.224 | 172.16.12.65 |
| HR | 172.16.12.98 | 172.16.12.110 | 255.255.255.240 | 172.16.12.97 |
| Manufacturing | 172.16.8.2 | 172.16.11.254 | 255.255.252.0 | 172.16.8.1 |
| Engineering | 172.16.12.2 | 172.16.12.62 | 255.255.255.192 | 172.16.12.1 |

### Useful Commands and Steps
- **PC → Desktop → IP Configuration:** set IP address, subnet mask, and default gateway
- **Simple PDU tool (envelope icon):** click the source PC, then the destination PC, to test connectivity
- `ping <ip>` from the PC command prompt to test manually
- **Router → Config tab → Save NVRAM** (CLI equivalent: `copy running-config startup-config`)
- `show ip interface brief` to check that interface IPs survived the reboot

### PDU Tests
- Accounting First → Sales First
- Sales Last → Manufacturing Last
- HR First → Engineering First
- Engineering Last → Sales Last
- HR Last → Accounting Last

### Saving the Router Config
I saved each router's configuration to NVRAM, powered it off and back on from the Physical tab, used Fast Forward to bring the links back up, and ran `show ip interface brief` to confirm the interface IPs were still there. The "NVRAM" in the Method column showed the addresses were loaded from the saved startup config.

### Problems and Troubleshooting
- I originally gave Engineering a /27. It needs 31 hosts, but a /27 only has 30 usable addresses, so it was one short. Because I was subnetting in order, every subnet after Engineering (Accounting, HR, and the router link) started from the wrong place, so all of them were wrong too. I had to go back, change Engineering to a /26 (62 usable), and recalculate everything from that point on.
- I was also confused by which octet changes. For the first two subnets (Sales /21 and Manufacturing /22), the increment was in the third octet (8 and 4), so the networks jumped from 172.16.0.0 to 172.16.8.0 to 172.16.12.0. But for the rest (Engineering, Accounting, HR, and the router link), the third octet stayed at 12 and the increment moved to the fourth octet (.64, .32, .16, .4). It took me a while to understand that the octet that changes depends on the subnet size.
- A wrong subnet mask or gateway on a PC would make a PDU test fail even with the right IP, so I checked all three settings on every PC.

### Reflection: Packet Tracer Portion
The hardest part of this lab was the subnetting, especially understanding increments and which octet they affect. I learned that the subnet size decides which octet changes, and that one wrong subnet throws off every subnet after it. Taking the time to get the table right made the Packet Tracer part much easier, since the PCs and PDU tests depended completely on those numbers.

**Lessons I want to carry forward:**
- Look at the CIDR to know which octet the increment is in.
- Make sure the subnet has enough usable hosts before picking a CIDR.
- Check each subnet before moving to the next.
- Check the IP, mask, and gateway on every PC.
- Always save the router config.

---

## [10/13/2026] Static Routing Notes

### Summary

In this lab I set up static routes on three routers so that all the PCs on different networks could ping each other.

### Key concepts

A router only knows the networks directly connected to its interfaces. For any other network, I have to tell it where to send the traffic.

- **Connected network:** a network on the router's own interface. The router knows it already, so no route is needed.
- **Remote network:** a network that is not on the router. It needs a static route.
- **Next hop:** the IP of the neighbor router on the link we share. It is just the next stop, not the final one.
- **Routes go both ways:** the ping has to come back too, so the routers on the way back also need routes.
- I think of it like asking for directions: each router only needs to know which neighbor to pass the packet to next.

### How to find the routes

I do this one router at a time:

1. Write down all the networks, including the links between routers.
2. Cross off the ones that are plugged into the router.
3. Each network left needs one route.
4. Look at which side the network is on and find the neighbor on that side.
5. Use the neighbor's IP on the shared link as the next hop, not my own router's IP.
6. Check: connected + static should equal the total number of networks.

If a router only has one neighbor, all its routes go to that neighbor.

### Commands

| Command | What it does |
| --- | --- |
| `ip route <network> <mask> <next-hop IP>` | Adds a static route |
| `no ip route <network> <mask> <next-hop IP>` | Removes a wrong route |
| `ip route 0.0.0.0 0.0.0.0 <next-hop IP>` | Default route, sends everything unknown to one neighbor |
| `show ip route` | Shows the routing table |
| `show ip interface brief` | Shows the interface IPs and if they are up |
| `ping <IP>` | Tests if the PCs can reach each other |

You can also use the exit interface instead of the next-hop IP, but the next-hop IP is what the lab uses.

The `show ip route` command displays the router's routing table, which lists every network it can reach and how it reaches each one.

- **C** = connected to the router's interface
- **S** = static route I added
- **L** = the router's own IP
- "Gateway of last resort is not set" means there is no default route

### Lab example: CCNA static routing lab

The lab has 5 networks: 3 LANs (192.168.10.0, 192.168.20.0, 192.168.30.0) and 2 links between the routers (10.10.10.0, 10.10.20.0).

```
 Network 3                 Network 2                 Network 1
192.168.30.0/24          192.168.20.0/24          192.168.10.0/24
     |                         |                         |
  .30.1                      .20.1                     .10.1
   [R2] ---- 10.10.20.0/24 ---- [R1] ---- 10.10.10.0/24 ---- [R3]
     .20.2               .20.1      .10.1               .10.2
```

R2 and R3 only have one neighbor (R1), so all their routes go to R1. R1 is in the middle, so it sends traffic to R2 or R3 depending on which side the network is on.

**R1** (3 connected + 2 static = 5)

```
ip route 192.168.10.0 255.255.255.0 10.10.10.2
ip route 192.168.30.0 255.255.255.0 10.10.20.2
```

**R2** (2 connected + 3 static = 5)

```
ip route 192.168.10.0 255.255.255.0 10.10.20.1
ip route 192.168.20.0 255.255.255.0 10.10.20.1
ip route 10.10.10.0   255.255.255.0 10.10.20.1
```

**R3** (2 connected + 3 static = 5)

```
ip route 192.168.20.0 255.255.255.0 10.10.10.1
ip route 192.168.30.0 255.255.255.0 10.10.10.1
ip route 10.10.20.0   255.255.255.0 10.10.10.1
```

### Problems and troubleshooting

**Why do the pings to other networks fail?** At first the pings failed because each router only knew its own connected networks. The other PCs were on different networks, so the router had no route and dropped the packet. After I added static routes on all the routers, in both directions, the pings worked.

| Problem | Cause | Fix |
| --- | --- | --- |
| Ping fails | A route is missing going out or coming back | Check the routes on every router |
| Route doesn't work | I made a typo in the next hop (10.10.0.1 instead of 10.10.10.1) | Remove it with `no ip route` and type it again |
| Route doesn't work | I used my own router's IP as the next hop | Use the neighbor's IP |
| Network missing in the table | I forgot a route | Count connected + static = 5 |
| Connected network missing | Interface is down | `show ip interface brief`, then `no shutdown` |

To test everything, I pinged from PC0 to PC2 because it goes through all three routers.

### Lab questions

**What would the challenge be with using static routes for large networks?**

Static routes are hard to use on large networks because every route has to be added by hand on every router. This takes a lot of time, mistakes are easy to make, and if a link goes down, the routes don't update automatically.

---

## [10/20/2026] Lab – Configuring RIPv2 on Cisco Routers

**Summary:** In this lab I configured RIPv2 on the routers in Packet Tracer so they could share their routes automatically, then looked at the RIP packets in simulation mode.

### Configuring RIPv2 on Cisco

1. Enter privileged EXEC mode, then global config mode, and turn on RIP:
   ```
   R1> enable
   R1# configure terminal
   R1(config)# router rip
   ```
2. Tell the router to use version 2:
   ```
   R1(config-router)# version 2
   ```
3. Add a `network` command for each network directly connected to the router:
   ```
   R1(config-router)# network 10.0.0.0
   R1(config-router)# network 192.168.20.0
   ```
4. Each router needs its own network commands, based on its own connected networks. I used `show ip interface brief` to see which networks each router is connected to.

### Useful Commands

| Command | What it does |
|---|---|
| `show ip interface brief` | Shows each interface's IP and status, so I know which networks to add |
| `do show run \| section rip` | Shows only the RIP part of the running config (`do` lets me run it from config mode) |
| `show ip route` | Shows the routing table. Routes learned from RIP start with **R** |
| `no network <address>` | Removes a wrong network statement |

### Problems and Troubleshooting
I did not encounter any problems during this lab. All the routers were configured and shared their routes without issues.

---

## [10/23/2026] Lab – Configuring OSPFv2 on Cisco Routers

**Summary:** In this lab I configured OSPFv2 on three routers (R1, R2, R3) in Packet Tracer so they could share routes automatically, then checked the neighbors, the routing tables, and the OSPF details on each router.

### Topology

Same layout as the static routing lab. R1 is in the middle, and R2 and R3 each connect only to R1 over serial links.

```
 192.168.30.0/24          192.168.20.0/24          192.168.10.0/24
       |                        |                        |
     [R2] ---- 10.10.20.0/24 ---- [R1] ---- 10.10.10.0/24 ---- [R3]
```

### Configuring OSPFv2

Packet Tracer doesn't let you set up OSPF in the GUI, so everything has to be done in the CLI.

1. Go into administrator mode, then global config mode, and turn on OSPF with a process ID (I used 1):
   ```
   R1> enable
   R1# configure terminal
   R1(config)# router ospf 1
   ```
2. Add a `network` command for each network directly connected to the router. Each one uses a **wildcard mask** (the opposite of the subnet mask, so 255.255.255.0 becomes 0.0.0.255) and an **area number**. I put everything in area 0, the backbone.
3. Type `end` (or `exit` twice) to go back to administrator mode.

Network commands I used on each router:

**R1** (3 connected networks)
```
network 10.10.20.0 0.0.0.255 area 0
network 10.10.10.0 0.0.0.255 area 0
network 192.168.20.0 0.0.0.255 area 0
```

**R2** (2 connected networks)
```
network 192.168.30.0 0.0.0.255 area 0
network 10.10.20.0 0.0.0.255 area 0
```

**R3** (2 connected networks)
```
network 10.10.10.0 0.0.0.255 area 0
network 192.168.10.0 0.0.0.255 area 0
```

When a neighbor connects, the router prints a message like `%OSPF-5-ADJCHG: Process 1, Nbr 192.168.20.1 on Serial0/0/0 from LOADING to FULL, Loading Done`. That means the two routers finished sharing their LSAs.

### Useful Commands

All of these are run in administrator mode (`R1#`). From config mode, put `do` in front.

| Command | What it does |
|---|---|
| `show ip ospf neighbor` | Shows the router's OSPF neighbors and their state (should be FULL) |
| `show ip route ospf` | Shows only the routes learned through OSPF (they start with **O**) |
| `show ip ospf` | Shows the detailed OSPF info: Router ID, number of areas, interfaces, LSAs, and how many times SPF ran |
| `show run \| section ospf` | Shows only the OSPF part of the running config |
| `no network <address> <wildcard> area <#>` | Removes a wrong network statement (must be typed inside `router ospf 1`) |

### Results

**Neighbors:** every neighbor showed the **FULL** state.

| Router | Router ID (RID) | Neighbors |
|---|---|---|
| R1 | 192.168.20.1 | 2 (R2 and R3) |
| R2 | 192.168.30.1 | 1 (R1) |
| R3 | 192.168.10.1 | 1 (R1) |

Each RID was picked automatically as the router's highest interface IP, since I didn't set one manually and there are no loopbacks.

**Route costs:** the cost is the second number in `[110/cost]`. 110 is OSPF's administrative distance. Each serial link costs 64 and each LAN interface costs 1, so the farther away a network is, the higher the cost.

| Router | Network | Cost | Lowest cost |
|---|---|---|---|
| R1 | 192.168.10.0 | 65 | Tie (both 65) |
| R1 | 192.168.30.0 | 65 | Tie (both 65) |
| R2 | 192.168.20.0 | 65 | ✅ |
| R2 | 10.10.10.0 | 128 | |
| R2 | 192.168.10.0 | 129 | |
| R3 | 192.168.20.0 | 65 | ✅ |
| R3 | 10.10.20.0 | 128 | |
| R3 | 192.168.30.0 | 129 | |

**`show ip ospf` on R2:** RID 192.168.30.1, 1 area (Area BACKBONE(0)), 2 interfaces in the area, 3 LSAs (one from each router), and the SPF algorithm ran 8 times.

### Problems and Troubleshooting

- **Config lost after reopening Packet Tracer:** when I came back to the lab, R2 only showed 1 LSA and no neighbors. I ran `show run | section ospf` on R2 and nothing came up, which meant the OSPF config was gone because I never saved it. I typed the network commands again and saved every router with `copy running-config startup-config`.
- **Wrong networks on R1:** I accidentally typed R2's networks on R1 (`192.168.30.0` and `10.10.20.0`). 192.168.30.0 is R2's LAN, so it did nothing on R1, and R1 was missing its own LAN and the link to R3. I removed it with `no network 192.168.30.0 0.0.0.255 area 0` inside `router ospf 1`, then added `192.168.20.0` and `10.10.10.0`.
- **Neighbor table was empty:** right after fixing R1, `show ip ospf neighbor` showed nothing. I checked `show ip interface brief`, and the interfaces were up, so R1 wasn't the problem. The neighbors just needed time to form, and R2 still had no OSPF config. After I set up R2 and used Fast Forward Time, both neighbors showed FULL.
- **Missing interface on R1:** `show ip ospf` on R1 said 2 interfaces instead of 3. `show run | section ospf` showed `192.168.20.0` was missing, so I added it back. After that it showed 3 interfaces, and R3's routing table got the 192.168.20.0 route (cost 65) back.
- **Screenshots taken too early:** my first R2 `show ip ospf` showed only 1 LSA because R1 and R3 weren't configured yet. I retook it after all three routers were done, and it showed 3 LSAs.
- **Wrong mode in screenshots:** some of my first screenshots showed `R3>` instead of `R3#`, which is user mode, not administrator mode. I typed `enable` and retook them.
- **Network statement with .1 instead of .0:** I typed `network 10.10.10.1 0.0.0.255 area 0` instead of `10.10.10.0`. I tried `no ip network 10.10.10.1`, which failed because it isn't a real command and I was in the wrong mode. `show run | section ospf` showed the router had already saved it as `10.10.10.0`, because the 0.0.0.255 wildcard ignores the last octet.
- **Typos in the CLI:** I typed `eit` instead of `exit`, and `show ip ospf neighbors` instead of `show ip ospf neighbor`. Both gave `% Invalid input detected at '^' marker`, and the `^` showed me where the mistake was.

---

## [10/30/2026] Packet Tracer Simple 2 Network – Class Lab

**Summary:** In this lab I built a network with two subnets (Foster and Skiff) connected by one router, pinged the server from the laptop, used Simulation Mode to follow HTTP packets, and saved the router config to NVRAM.

### Using Simulation Mode

Simulation Mode lets me pause the network and watch each packet move one hop at a time, instead of everything happening instantly in Real-Time Mode.

1. Click the **stopwatch** icon in the lower right to switch to Simulation Mode.
2. On the laptop, go to **Desktop → Web Browser**, type the server's IP address, and click **Go**.
3. Click **Capture/Forward** to move the packets forward one hop at a time.
4. Keep going until **HTTP** packets show up in the Event List in the Simulation Panel.
5. Click the colored square in the **Info** column of an HTTP packet to open its **PDU details**.
6. Look at the **Inbound PDU Details** or **Outbound PDU Details** tab to see the source and destination MAC addresses (Layer 2) and the source and destination IP addresses (Layer 3).

### Saving the Router Config

**To save:** click the router → **Config** tab → **Save** next to NVRAM. If I'm in Simulation Mode, I switch back to **Real-Time Mode** first.

Saving copies the running config into the startup config. If I don't save, the router comes back with no IP addresses.

### Useful Packet Tracer Tips and Tricks

- **Fast Forward Time:** skips the wait for links to turn green after a reboot or a change.
- **Edit Filters** in the Simulation Panel: show only the protocols I care about (like HTTP or ICMP), so the Event List isn't full of other traffic.
- **Reset Simulation:** clears the Event List so I can start a capture over.
- **Simple PDU** (envelope icon): a quick ping test by clicking the source device and then the destination.

### Problems and Troubleshooting

I did not encounter any problems during this lab.

---

## [10/30/2026] Lab 10-4 – DHCP and Sniffing HTTP Traffic

**Summary:** In this lab I built a network with two PCs, a router and a server, set up the router as a DHCP server so the PCs got their IP addresses automatically, and used two sniffers to capture and inspect ARP, ICMP, HTTP and DHCP traffic.

### How to Configure a DHCP Pool on a Cisco Router

1. Go into administrator mode, then config mode:
   ```
   Router> enable
   Router# config terminal
   ```
2. Exclude the addresses DHCP should **not** hand out (like the gateway or addresses saved for other devices):
   ```
   Router(config)# ip dhcp excluded-address [IP address]
   Router(config)# ip dhcp excluded-address [IP address start] [IP address end]
   ```
   The first command excludes one address. The second excludes a whole range (start and end).
3. Create the pool and give it a name. This puts me in dhcp-config mode:
   ```
   Router(config)# ip dhcp pool Workstation_Network
   ```
4. Tell the pool which network to hand out addresses from:
   ```
   Router(dhcp-config)# network [IP address] [Subnet Mask]
   ```
5. Set the default gateway the PCs will get:
   ```
   Router(dhcp-config)# default-router [Default Gateway IP address]
   ```
   (A DNS server can be added here with `dns-server [IP address]`.)
6. Exit and check the pool:
   ```
   Router(dhcp-config)# exit
   Router(config)# exit
   Router# show ip dhcp pool
   ```
7. On each PC: **Desktop → IP Configuration →** switch from **Static** to **DHCP**.

### How to Set Up a Sniffer in Packet Tracer

1. Add a **Sniffer** device and place it **in the middle of a link** (for example, between a switch and the router), so traffic has to pass through it.
2. Connect the cables to the sniffer's **Eth0** and **Eth1** ports.
3. Click the sniffer → **GUI** tab:
   - Set **Service** to **On**.
   - Under **Incoming Packets**, pick the port to sniff. If the switch is plugged into Eth0, pick **Port0**.
4. Click **Edit Filters**, click **Show All/None** to uncheck everything, then check **ARP**, **DHCP** and **ICMP** on the IPv4 tab, and **HTTP** on the Misc tab.
5. Click **Clear** to remove any packets that were already captured.
6. Send some traffic (a ping, a web page), then click a packet in the list to see its details (MAC addresses, IP addresses, ports, headers).

To use two sniffers, I set up each one the same way on a different link.

### Useful Commands

| Command | Where | What it does |
|---|---|---|
| `show ip dhcp pool` | Router | Shows the pool name, its IP range and how many addresses are leased |
| `show run \| include dhcp` | Router | Shows only the DHCP lines in the config (exclusions and pool name) |
| `no ip dhcp pool <name>` | Router | Deletes a DHCP pool |
| `clear arp-cache` | Router | Clears the router's ARP table |

### Why a Company Would Set Up a Sniffer

1. **Troubleshooting network problems:** a sniffer shows exactly what packets are being sent, so the IT team can find why something isn't working, like a device not getting an IP from DHCP or a server not answering.
2. **Security monitoring:** a sniffer can spot suspicious traffic, like malware talking to an outside server, port scans, or someone sending fake DHCP or ARP messages.

### Problems and Troubleshooting

I did not encounter any problems during this lab.

---

## [11/15/2026] Lab 12-2 – Secure Wireless LAN with WPA2

**Summary:** In this lab I built a wireless network secured with WPA2, connected three laptops to it, and showed that they could reach a web server on another network.


| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| Wired Router | Fa0/0 | 192.168.30.1 | 255.255.255.0 | N/A |
| Wired Router | Fa0/1 | 192.168.1.1 | 255.255.255.0 | N/A |
| Wireless Router | Internet | 192.168.1.100 | 255.255.255.0 | 192.168.1.1 |
| Wireless Router | LAN | 192.168.0.100 | 255.255.255.0 | N/A |
| Laptop1 | Wireless NIC | 192.168.0.101 (DHCP) | 255.255.255.0 | 192.168.0.100 |
| Laptop2 | Wireless NIC | 192.168.0.102 (DHCP) | 255.255.255.0 | 192.168.0.100 |
| Laptop3 | Wireless NIC | 192.168.0.103 (DHCP) | 255.255.255.0 | 192.168.0.100 |
| Web Server | Fa0 | 192.168.30.15 | 255.255.255.0 | 192.168.30.1 |

### Setting Up the Wireless Router (WR → GUI)

- Internet connection type: Static IP (192.168.1.100 / 255.255.255.0, gateway 192.168.1.1)
- Router IP (LAN): 192.168.0.100 / 255.255.255.0
- DHCP server: Enabled
- Network mode: Wireless-N Only
- SSID: ForensicsNet
- SSID broadcast: Disabled
- Security mode: WPA2 Personal (AES)

I clicked **Save Settings** on every page. Hiding the SSID means that only devices that know the name of the network can connect. WPA2 means that devices also need the password to connect, and it encrypts the traffic.

### Connecting the Laptops (Laptop → Desktop → PC Wireless)

1. Profiles → New → name: Wireless Access
2. Advanced Setup → Infrastructure Mode → Wireless Network Name: ForensicsNet
3. Obtain network settings automatically (DHCP)
4. Security: WPA2-Personal → enter the passphrase
5. Save → Connect to Network

Because the SSID is hidden, the network does not show up in the list, so I had to type the name in manually on each laptop.

**Screenshot #1:** Laptop1 → More Information

<img width="667" height="516" alt="image" src="https://github.com/user-attachments/assets/44d43ad8-bb91-41a8-8891-df06091fa0a4" />

### Setting Up the Wired Router and Web Server

- **Wired router → Config tab:** FastEthernet0/0 = 192.168.30.1, FastEthernet0/1 = 192.168.1.1 (mask 255.255.255.0, Port Status On)
- **Web server → Desktop → IP Configuration:** Static, 192.168.30.15, 255.255.255.0, gateway 192.168.30.1
- **Laptop → Desktop → Web Browser:** `http://192.168.30.15`

**Screenshot #2:** Laptop2 opening the web server

<img width="573" height="604" alt="image" src="https://github.com/user-attachments/assets/36bd928b-e9a4-4173-a896-1ab2ca2905ce" />

**Screenshot #3:** Laptop3 opening the web server

<img width="573" height="604" alt="image" src="https://github.com/user-attachments/assets/7e12cb3f-f1c8-4154-b1af-f5930503e16d" />

### Useful Commands

| Command | Where | What it does |
|---|---|---|
| `show ip interface brief` | Wired router (CLI) | Shows each interface's IP and if it is up |
| `ping 192.168.0.100` | Laptop (Command Prompt) | Tests the wireless router |
| `ping 192.168.1.1` | Laptop (Command Prompt) | Tests the wired router's side facing the wireless router |
| `ping 192.168.30.1` | Laptop (Command Prompt) | Tests the wired router's side facing the server |
| `ping 192.168.30.15` | Laptop (Command Prompt) | Tests the web server |

### Problems and Troubleshooting

- **"No association with access point":** after I created the profile on Laptop1, it was not connected. I went to the Profiles tab, selected my profile, and clicked **Connect**. Then it connected.
- **Laptops could not reach the wired router:** the browser said "Request timed out." I pinged step by step from the laptop, and only the wireless router (192.168.0.100) answered. Both router interfaces showed "up/up," so I checked the port labels and saw the cables were in the wrong ports on the wired router. I put Fa0/1 to the wireless router and Fa0/0 to the web server.
- **"Server Reset Connection" in the browser:** pings to 192.168.30.15 worked, but the web page did not load. The ping replies had a TTL of 254, which means a router was answering, not the server. `show ip interface brief` showed that I typed the server's address (192.168.30.15) on the router's interface by mistake. I changed it to 192.168.30.1, and the web page loaded.
- **Wired router could not ping the wireless router:** this happened even when everything worked. This is normal, because the wireless router blocks pings coming in from its Internet side.

### What I Learned

I learned how to set up a secure wireless network with a hidden SSID and WPA2. I also learned that "up/up" does not mean the cables are in the right ports, and that pinging each device one by one helps find exactly where the network breaks.

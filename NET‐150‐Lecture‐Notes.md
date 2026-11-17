# NET-150-01 — Lecture Notes

[← Back to Tech Journal](NET‐150‐01) · [Labs](NET‐150‐Labs) · [Vocabulary](Vocabulary)

---

## [09/01/2026] — lecture: topology 

### Bus (default/legacy topology)

* Single cable strings devices together in a line
* Requires terminators at both ends (unterminated = signal reflection/corruption)
* Pros: simple, minimal cabling
* Cons: one cable break takes down the whole network

### Ring

* Devices connected in a closed loop; token-passing controls who transmits (e.g., Token Ring, FDDI)
* Not common on modern LANs — found in factories/specialized networks
* Pros: every system gets a turn, no collisions, predictable
* Cons: inefficient with bursty traffic (idle systems still wait their turn); single break can down the ring unless dual-ring (FDDI)

### Mesh

* Devices heavily interconnected
* Full mesh: every node connects to every other node (n(n−1)/2 links) — max redundancy, doesn't scale
* Partial mesh: only key/critical nodes are interconnected — more realistic (e.g., WAN backbones)
* Pros: highly redundant, fault-tolerant
* Cons: complex/expensive cabling, poor scalability (full mesh)

### Star

* Very common in modern LANs; devices connect to a central device (switch, historically a hub)
* Pros: one cable break only affects one node; no shared cabling; switches give per-port collision domains
* Cons: heavy cabling to the center; central device failure = whole network down

### Star-Mesh Hybrid

* Standard in modern enterprise networks
* Access layer: star (user devices → wiring closet switches)
* Core/distribution layer: partial mesh (backbone redundancy)
* Balances efficiency (star) with fault tolerance (mesh)

---

## [09/04/2026] — Intro to Network Addressing

### Mac

* Set by NIC
* Is 6 bytes (48 bits) long and is displayed in 12 hexadecimal digits
* 6 first values are vendors code (OUI)
* Last 6 digits are unique identifier
* OSI layer 2 addressing (data link layer)

### Hexadecimal
* Base 16
* 0-9 and a to f
* 8 bits in binary - 2 digits in hex
* More compact than both decimal and binary
* Commonly used for color

### IP Adrressing

* Can be assigned by the user
* First part called network ID
* 32 bit
* Usually displayed as four 8 bit(1byte)
* ISP can assign organization or user IP address ranges

### subnet mask

* Network id is based on this amount of bits

* Leftover bits are host ID

* Can also be displayed in doted decimal (255.255.255.0)

* IP addresses stay the same across the entire path (source and destination IP don't change hop to hop), but MAC addresses change at every hop. Example: sending a packet from my PC to the UVM library — the destination IP stays the same the whole way, but the MAC addresses change as the packet passes each router:
My PC → my router: source MAC = my PC, destination MAC = my router
My router → Champlain's router: source MAC = my router, destination MAC = Champlain's router
Champlain's router → ISP router: source MAC = Champlain's router, destination MAC = ISP's router
ISP → UVM's router → UVM library: MAC addresses keep changing at each hop until the packet reaches its final destination

---

## [09/08/2026] Networking Hardware

*Topic: Hubs, Switches, ARP & Gateways*

### Hubs

A hub is a basic networking device that connects multiple devices in a LAN. It operates at Layer 1 (Physical) of the OSI model, dealing only with raw electrical signals with no awareness of the data itself.

- Broadcasts incoming data out to every other port; each device checks if the data was meant for it.
- Dumb device: no intelligence, filtering, or addressing logic. Single collision domain. Half-duplex.
- Mostly obsolete today, replaced by switches.

### Switches

A switch is a smarter device operating at Layer 2 (Data Link). It reads MAC addresses and forwards data only to the intended device's port, using a dynamically built MAC address table.

- Intelligent forwarding, multiple collision domains (one per port), full-duplex.
- Types: unmanaged (plug-and-play) vs. managed (configurable — VLANs, monitoring, security).

### How Switches Learn (MAC Learning & Flooding)

A switch builds its MAC address table dynamically by watching traffic. Until an address is learned, it temporarily behaves like a hub for that traffic.

- **Learning:** reads the source MAC address of every incoming frame and records it with its port.
- **Unknown destination:** frame is flooded out every port except the one it arrived on, like a hub, until learned.
- **Aging:** entries expire (commonly ~300s) if a device stays silent, keeping the table accurate as devices move.
- **Power cycle:** the table lives in RAM, so restarting the switch wipes it — learning starts over.

### ARP (Address Resolution Protocol)

Devices need an IP address (Layer 3) to identify who to reach and a MAC address (Layer 2) to actually deliver data locally. ARP bridges the two by mapping a known IP address to its MAC address.

- A device broadcasts an ARP request: "Who has this IP? Tell me your MAC address."
- Only the matching device replies directly (unicast) with its MAC address; the mapping is cached and later ages out.
- Connection to switches: since the ARP request is a broadcast, a switch floods it out every port — a real-world example of hub-like flooding behavior.

| | ARP |
|---|---|
| Purpose | Maps IP address to MAC address |
| Layer | Works between Layer 3 (IP) and Layer 2 (MAC) |
| Request type | Broadcast |
| Reply type | Unicast (direct) |
| Cache | ARP table; entries expire over time |

### ARP, Gateways & Broadcast Domains

ARP only works within the local network, so it can't resolve a device on a different network directly. If the destination IP is not on the local subnet, the device sends the packet to its default gateway (router) instead — and ARPs for the gateway's MAC address, not the final destination's. ARP always resolves the MAC of the next hop, not necessarily the final destination.

This matters because ARP requests are broadcasts, and broadcasts only travel within a broadcast domain. Switches do not separate broadcast domains — they flood broadcasts out every port, so an entire switched network/VLAN is one broadcast domain. Routers DO separate broadcast domains, refusing to forward broadcasts between networks. The gateway is the device straddling both domains, which is why ARP resolves to it when traffic is leaving the local network.

| Concept | Scope / Role |
|---|---|
| MAC / switching | Works within one broadcast domain |
| ARP | Works within one broadcast domain (broadcast-based) |
| Broadcast domain | Bounded by routers, not switches |
| Gateway | Router interface ARP resolves to when leaving the local network |
| IP routing | Works across broadcast domains |

### Hub vs. Switch Comparison

| Feature | Hub | Switch |
|---|---|---|
| OSI Layer | 1 (Physical) | 2 (Data Link) |
| Addressing | None | MAC addresses |
| Data sent to | All ports | Specific port |
| Collision domain | One (shared) | One per port |
| Duplex | Half | Full |
| Efficiency | Low | High |

### Takeaway

A switch acts like a hub only briefly for unknown/broadcast traffic (incl. ARP), and like an intelligent Layer 2 device otherwise. ARP maps IP to MAC within one broadcast domain — which is exactly why gateways and routers exist: to let traffic cross into other networks.

---

## [09/15/2026] - Intro to Subnetting

### 1. What is a Subnet Mask?

A subnet mask (also called "netmask" or "network mask") is a 32-bit number that shows which part of an IP address is the **network** and which part is the **host**.

- Written in 1s and 0s: 1 = network bit, 0 = host bit
- Example: `/24` → `11111111.11111111.11111111.00000000` → `255.255.255.0`

**Rule for a valid mask:** all the 1s must come first, all the 0s after. Once an octet drops below 255, every octet after it must be 0. No mixing 1s and 0s back and forth (e.g., `224.224.20.0` is NOT a valid mask).

### 2. CIDR Notation (the "/number")

The number after the slash = how many bits are network bits.

**Host bits = 32 − CIDR number**

| CIDR | Host bits | Mask |
|---|---|---|
| /24 | 8 | 255.255.255.0 |
| /27 | 5 | 255.255.255.224 |
| /28 | 4 | 255.255.255.240 |
| /30 | 2 | 255.255.255.252 |

### 3. Converting CIDR to a Decimal Mask

1. Write out the CIDR number of 1s, then fill the rest with 0s (32 bits total).
2. Split into 4 groups of 8 bits (octets).
3. Convert each octet to decimal using place values: `128 64 32 16 8 4 2 1`

Example for `/27`:
```
11111111.11111111.11111111.11100000
   255       255       255      224
```
Last octet: `11100000` = 128+64+32 = **224**

### 4. Block Size (Total Addresses in a Subnet)

**Block size = 2^(host bits)**

| CIDR | Host bits | Block size |
|---|---|---|
| /24 | 8 | 256 |
| /27 | 5 | 32 |
| /30 | 2 | 4 |

This block size is also how much you "jump" by when listing consecutive subnets (e.g., `.0`, `.32`, `.64`, `.96` for `/27`).

**Shortcut:** jump = 256 − the mask value in the octet where the borrowing happens. Example: `/27` → 256 − 224 = 32. (See section 9 for when that octet is the 3rd one.)

### 5. Network Address, Broadcast Address, Usable Hosts

In every subnet block:
- **First address** = network address (identifies the subnet, not usable)
- **Last address** = broadcast address (sends to everyone on the subnet, not usable)
- **Everything in between** = usable host addresses

**Usable hosts = Block size − 2**

Example for `192.168.1.0/27` (block size 32):
```
192.168.1.0    ← network address
192.168.1.1    ← 1st usable
   ...
192.168.1.30   ← last usable
192.168.1.31   ← broadcast
```
30 usable hosts.

**Off-by-one reminder:** a block of 32 addresses goes from `.0` to `.31`, not `.0` to `.32` — because counting starts at 0, not 1.

**Broadcast trick:** broadcast = next subnet's address − 1.

#### How the network address "identifies" the subnet

The network address itself isn't assigned to any device — it acts like a shared "tag" that groups a set of addresses together. Routers find it by combining an IP address with the subnet mask using a **bitwise AND**: line up the IP and mask in binary, and where **both** bits are 1, the result is 1 — otherwise 0.

Example: `192.168.1.5` with mask `255.255.255.224` (`/27`)
```
IP:    11000000.10101000.00000001.00000101   (192.168.1.5)
Mask:  11111111.11111111.11111111.11100000   (255.255.255.224)
AND:   11000000.10101000.00000001.00000000   (192.168.1.0)  ← result
```
So `192.168.1.5` belongs to subnet `192.168.1.0/27`.

Every device in that subnet (`.1` through `.30`) produces this same result (`.0`) when ANDed with the mask — that shared result is how a router recognizes they're all part of the same subnet, even though each device has its own unique address within it.

### 6. How Many Bits to Borrow (for a Given Number of Subnets)

To split one network into multiple subnets, you "borrow" bits from the host portion and turn them into network bits.

**Rule: find the smallest number of bits where 2^bits ≥ number of subnets needed**

| Bits borrowed | 2^bits = subnets created |
|---|---|
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |

Example: need 5 subnets → 2 bits isn't enough (only 4) → borrow 3 bits (gives 8, enough for 5, with 3 spare).

**New prefix = original prefix + bits borrowed**
Example: `/24` + 3 borrowed bits = `/27`

No −2 here. The −2 is only for hosts.

You only calculate the number of bits to borrow **once** — the resulting new mask applies to all subnets of that size.

### 7. Finding the Right Subnet Size for a Given Number of Hosts

**Rule: find the smallest block size ≥ (hosts needed + 2)**

Same thing in bits: find the smallest n where 2^n − 2 ≥ hosts needed. That n is the number of host bits I **keep**.

**New prefix = 32 − host bits**
**Bits borrowed = new prefix − original prefix**

Example: need 40 hosts → 40 + 2 = 42 → smallest block ≥ 42 is 64 (2^6) → 6 host bits → 32 − 6 = `/26` (62 usable hosts). From a `/24`, that's 26 − 24 = 2 bits borrowed. A `/27` (30 usable) would NOT be big enough.

**Mistake to avoid:** it's 32 − **host bits**, NOT 32 − bits borrowed. In the example above, 32 − 2 would give `/30`, which only has 2 usable hosts. I check by recalculating the hosts from the new prefix.

#### If I'm given both subnets AND hosts

Pick one method, then check the other still fits.

Example: `192.168.1.0/24`, need 4 subnets with 50 hosts each:
- Subnets: 2^2 = 4 → borrow 2 bits → `/26`
- Check hosts: `/26` leaves 6 host bits → 62 usable ≥ 50 ✅

If the check fails (e.g., 4 subnets with 100 hosts each from a `/24`), the network is too small.

### 8. Listing Subnets Step by Step

1. Start with the given network + original prefix (e.g., `192.168.1.0/24`)
2. Decide how many subnets you need
3. Find bits to borrow → new prefix (e.g., `/27`)
4. Calculate block size (e.g., 32)
5. Starting at the original network address, count up by the block size for each subnet

Example (5 equal subnets, `/27`, block size 32):
```
192.168.1.0/27
192.168.1.32/27
192.168.1.64/27
192.168.1.96/27
192.168.1.128/27
```

### 9. Borrowing in the 3rd Octet (when it isn't all zeros)

Sometimes the prefix is smaller than /24 (like /18 or /20), so the borrowing happens in the **3rd octet** instead of the 4th.

**Key rules:**
- Bits are borrowed from the mask, starting **right after the current prefix ends** — not from the start of the octet.
- The 1s already in the network address stay **locked**. I only change the borrowed bits to make each subnet.
- The whole 4th octet is still host bits, so each subnet covers several values of the 3rd octet.

Example: `172.16.64.0/18`, need 4 subnets → borrow 2 bits → `/20`, mask `255.255.240.0`

```
       bit values: 128 64 | 32 16 | 8  4  2  1
Address (64):        0  1 |  0  0 | 0  0  0  0
Old mask (/18):      1  1 |  0  0 | 0  0  0  0
                    locked  BORROW   host bits
```

Counting through the borrowed bits:
```
locked  borrowed  host     = third octet
  01      00      0000     = 64
  01      01      0000     = 80
  01      10      0000     = 96
  01      11      0000     = 112
```

Subnets: `172.16.64.0/20`, `172.16.80.0/20`, `172.16.96.0/20`, `172.16.112.0/20`. Jump = 256 − 240 = 16 (also the smallest borrowed bit).

**Range of one subnet** (`172.16.64.0/20`):
```
172.16.64.0     ← network address
172.16.64.1     ← 1st usable
   ...
172.16.79.254   ← last usable
172.16.79.255   ← broadcast
```
Host bits = 4 (left in 3rd octet) + 8 (4th octet) = 12 → 2^12 − 2 = **4094 usable hosts**

**Finding which subnet an address is in:** AND the 3rd octet with the mask.

Example: `172.16.45.12/20`
```
45   = 0 0 1 0 1 1 0 1
240  = 1 1 1 1 0 0 0 0
AND  = 0 0 1 0 0 0 0 0  = 32
```
Network = `172.16.32.0`, broadcast = `172.16.47.255`. (Or: 45 falls between multiples of 16, 32 and 48, so it's in the subnet starting at 32.)

**Problem I had:** I was confused about where to borrow bits when the 3rd octet already had a value. Writing the octet out in binary and lining it up under the mask fixed it.

### 10. VLSM (Variable Length Subnet Masking)

Not every subnet in a network has to be the same size. VLSM means sizing each subnet based on its **actual** host needs, so you don't waste addresses.

**Steps:**
1. List subnets from **largest** host requirement to **smallest**
2. For each one, find the smallest block size that fits (hosts needed + 2)
3. Assign blocks in order, largest first — each new subnet starts right after the previous one ends

**Why largest first?** Starting with the biggest blocks avoids leaving awkward gaps that are too small to fit the bigger subnets later.

Example: a network needing 30, 30, 20, 2, and 2 hosts would NOT use one mask for everything — the two subnets needing only 2 hosts should get a much smaller `/30` block instead of the same `/27` used for the 30/20-host subnets.

### 11. Quick Reference Table

| CIDR | Mask | Host bits | Block size | Usable hosts |
|---|---|---|---|---|
| /20 | 255.255.240.0 | 12 | 4096 | 4094 |
| /24 | 255.255.255.0 | 8 | 256 | 254 |
| /25 | 255.255.255.128 | 7 | 128 | 126 |
| /26 | 255.255.255.192 | 6 | 64 | 62 |
| /27 | 255.255.255.224 | 5 | 32 | 30 |
| /28 | 255.255.255.240 | 4 | 16 | 14 |
| /29 | 255.255.255.248 | 3 | 8 | 6 |
| /30 | 255.255.255.252 | 2 | 4 | 2 |

* IP address is always 32 bits
* Net ID can be different lengths
* Host ID is unique to the device and can't be all 0s (network address) or all 1s (broadcast). In a /24 that means .0 and .255, but in bigger subnets like /20, an address like 172.16.64.255 is a normal usable host.

---

## [10/20/2026] Dynamic Routing

### Static vs. Dynamic Routes

- **Static route:** Added manually by the administrator. Any changes must also be made manually, which is inefficient. With 100 networks, you'd have to add a route for every one of them by hand.
- **Dynamic route:** Uses routing protocols so routers share routing table information with their neighbors. Routes are created automatically, which is far more efficient for large networks.
- **Key difference:** If a network is added, removed, or changed, a dynamic routing protocol updates the routes automatically. With static routing, the administrator has to update them by hand.
- **Convergence:** when all routers have updated their tables and agree on the routes in the network. Faster convergence = better.

### Default Route

- **0.0.0.0 with subnet mask 0.0.0.0** = the **default route**. It is used when the destination network is not in the routing table.
  - On a **PC** → called the **default gateway** (usually the router's IP on the LAN)
  - On a **router** → called the **gateway of last resort**
- Command: `ip route 0.0.0.0 0.0.0.0 <next-hop IP>`

### IGP (Interior Gateway Protocol)

Routing protocols running on routers **inside** an organization's network.

- Carries information about internal infrastructure prefixes
- Focuses on finding the fastest path
- Widely used IGPs:
  - RIPv2 (Routing Information Protocol version 2)
  - OSPF (Open Shortest Path First)
  - IS-IS (Intermediate System to Intermediate System)

### EGP (Exterior Gateway Protocol)

Used to exchange routing information **between** organizations.

- Built for large-scale networks:
  - **Hierarchy:** limits the scope of failures
  - **Administrative boundaries:** defines where one organization ends and another begins
  - **Policy:** controls reachability of prefixes, merges separate organizations, connects multiple IGPs
- The most widely used EGP today is **BGP (Border Gateway Protocol)**

**Why have both?** Routing inside an organization and routing between organizations have different goals. IGPs focus on the fastest path inside one network; EGPs handle the size of the internet and each organization's policies.

### Dynamic IGP Types

#### 1. Distance Vector (e.g., RIPv2 – Routing Information Protocol version 2)

- Routers send out broadcasts/multicasts containing their **entire routing table**
- Other routers listen and update their tables accordingly
- RIP sends its routing table every **30 seconds** (default)
- Route preference is based **only on hop count** (number of routers between networks)
- **Maximum of 15 hops** → a route with **16 hops = unreachable**
  - The 15-hop limit **prevents routing loops**
  - **Routing loop:** packets get passed in a circle between routers and never reach their destination
- **Pros:** Very easy to configure; great for small/simple networks
- **Cons:** Noisy (lots of broadcasts), slow to converge, doesn't scale to large or complex networks

**Configuring RIPv2 on Cisco Routers**

1. Enable RIP with the `router rip` global config command:
   ```
   R1(config)# router rip
   ```
2. Tell the router to use RIPv2:
   ```
   R1(config-router)# version 2
   ```
3. Specify which connected networks to advertise with one or more `network` commands:
   ```
   R1(config-router)# network 192.168.3.0
   R1(config-router)# network 192.168.1.0
   ```

#### 2. Link State (e.g., OSPF – Open Shortest Path First)

- Alternative to distance vector protocols like RIP; the more popular IGP method
- Routers discover who their neighbors are
- After initial convergence, routers only send **Hellos** (keep-alives) and **link state updates** when something changes
  - **Link state protocols only send route updates when there is a change in the network**
- Uses more advanced route-selection metrics, notably **bandwidth** (OSPF calls its metric **cost**)
- **OSPF (Open Shortest Path First)** is the most popular IGP
- OSPF divides the network into **areas**:
  - **Area 0 = the backbone (root area).** All other areas must connect to Area 0, and traffic between areas passes through it.

### Route Metrics
*Source: Beasley & Nilkaew, Networking Essentials (5th ed.), Chapter 9*

**Route metric:** a value a router uses to decide which path is best. The path with the best metric is chosen.

- **Hop count:** number of routers a packet passes through. Fewer = better. (Used by RIP)
- **Reliability:** how dependable a link is, based on its number of errors.
- **Bandwidth:** how much data a link can carry (e.g., 100 Mbps Fast Ethernet > 10 Mbps Ethernet).
- **Delay:** time for a packet to travel from source to destination.
- **Cost:** value assigned to a link by the protocol or administrator, usually based on bandwidth. Lower = better. (Used by OSPF)
- **Load:** how busy a link or router is.
- **Ticks:** delay measured in clock ticks; 1 tick ≈ 55 ms (1/18 second).
- **Latency:** time for a packet to get from a network's input to its output. Should be kept low.

---

## [10/23/2026] Intro to DHCP

### Big picture

DHCP (Dynamic Host Configuration Protocol) automatically gives a device the network settings it needs, so you never type them in yourself.

Think about connecting to a café's Wi-Fi: you pick the network, maybe type a password, and you're online. You never entered an IP address. DHCP did that work for you in the background.

- **"Dynamic"** = assigned automatically, and it can change over time.
- The alternative is a **static** setup, where someone types the settings in by hand.

### What a client needs to talk on a network

Every device needs four pieces of information, and DHCP hands out all four at once.

| Setting | What it does | Simple analogy |
| --- | --- | --- |
| IP address | The device's unique address on the network (e.g. 192.168.1.25) | Your house address |
| Subnet mask | Tells the device which addresses are on its own local network (e.g. 255.255.255.0) | Which addresses are in your neighborhood |
| Default gateway (default router) | The router the device sends traffic to when the destination is outside the local network | The post office that handles mail leaving town |
| DNS server address | The server that turns names (google.com) into IP addresses | A phone book |

The slides say DHCP also includes "additional network configuration" beyond these four, but these are the ones to memorize.

### Key terms

| Term | Meaning |
| --- | --- |
| DHCP | Protocol that automatically assigns IP addresses and other network settings to hosts |
| DHCP server | A machine running a service that hands out IP addresses and keeps track of who has which one |
| DHCP client | Any device asking for settings (your laptop, phone, a lab PC) |
| Host | Any device on a network |
| Lease | Permission to use an IP address for a limited time |
| Lease time | How long that permission lasts before it must be renewed |
| Broadcast | A message sent to every device on the local network at once |
| DORA | The 4-step process to get an address: Discover, Offer, Request, Acknowledgement |
| T1 / T2 | Timers that tell the client when to renew (T1) and when to rebind (T2) |

### How DHCP works: DORA

A new client has no IP address and doesn't even know which network (subnet) it is on. So the only thing it can do is shout to everyone nearby: "Help, I need an IP address!" That shout starts a 4-step exchange called **DORA**.

```
 DHCP Client                                   DHCP Server
     |                                              |
     |  1. Discover (broadcast)                     |
     |  "Is there a DHCP server out there?"         |
     |--------------------------------------------->|
     |                                              |
     |  2. Offer                                    |
     |  "Here is an IP lease you can have"          |
     |<---------------------------------------------|
     |                                              |
     |  3. Request                                  |
     |  "I want to use that lease"                  |
     |--------------------------------------------->|
     |                                              |
     |  4. Acknowledgement                          |
     |  "Confirmed, the lease is yours"             |
     |<---------------------------------------------|
```

1. **Discover** — the client broadcasts a message looking for any DHCP server.
2. **Offer** — a server replies with an IP lease offer (an address plus the other settings).
3. **Request** — the client asks to use the lease that was offered.
4. **Acknowledgement** — the server confirms the lease was accepted. Now the client can use the address.

Memory trick: **D-O-R-A** (like the cartoon explorer). Client speaks on steps 1 and 3; server speaks on steps 2 and 4.

### Why 4 steps instead of 2?

Why not just "I need an IP" (Discover) and "Here you go" (Offer)? Two reasons:

1. **Multiple servers.** Networks often run more than one DHCP server for redundancy (backup). A client might get several offers, so it must say which one it is accepting (Request), and that server confirms (Ack).
2. **Security — preventing Denial-of-Service (DoS).** With only 2 steps, an attacker could send tons of fake (spoofed) requests. With no confirmation step, the server would hand out every available IP. Real clients would then get nothing — that's a Denial-of-Service attack.

The extra confirmation steps make sure an address is only locked in when a client actually commits to it.

### DHCP leases

An IP from DHCP is **rented, not owned**: it's only valid for a set period called the **lease time**.

- To keep the address, the client must **renew** the lease with the server before it runs out.
- Why? So devices that have left the network don't tie up addresses forever. Expired addresses go back into the pool for others.

#### How long should a lease last? It depends on how often devices join and leave.

| Type of subnet | Example on campus | Lease time | Why |
| --- | --- | --- | --- |
| Highly static (same devices all day) | Lab machines in Foster or Skiff | Hours or days | Less broadcast traffic, and clients' addresses change less often |
| Highly dynamic (people come and go) | Dining Hall wireless | Minutes | The server doesn't keep holding addresses long after a client has left |

### Renewal and rebinding

DHCP has three operations: **Initialization**, **Renewing** and **Rebinding**. Each one starts at a different moment in a lease's life.

| Operation | When it happens | Messages | Sent to |
| --- | --- | --- | --- |
| Initialization (DORA) | Client has no address, or its lease expired | DHCPDISCOVER → DHCPOFFER → DHCPREQUEST → DHCPACK | Discover is broadcast |
| Renewing | Timer **T1** expires | DHCPREQUEST → DHCPACK | Directly to the original server |
| Rebinding | Timer **T2** expires (the original server never answered) | DHCPREQUEST → DHCPACK | Broadcast, so any DHCP server can let it keep the same IP |

In plain words:

- **Renewing** = "Hey, original server, can I keep my address?" Only 2 messages, because the client already has an address.
- **Rebinding** = the original server didn't reply, so the client asks *everyone*: "Can any server let me keep this IP?"
- If nobody answers and the lease expires, the client starts over with DORA.

Beyond the slides: by default T1 is usually set at 50% of the lease time and T2 at 87.5%.

---

## [10/23/2026] OSPF (Open Shortest Path First)

The Open Shortest Path First (OSPF) protocol was introduced in 1989 as an experimental protocol, but wasn't seen in production until 1991 when version 2 was released. It became the standard for IPv4 routing as it better accommodates larger networks, but it only works on interior networks (IGP). As the name implies, it computes the shortest path tree for each route. Unlike RIP, which is limited by hop count, OSPF picks paths based on speed, cost, and path congestion. Other benefits include support for variable-length subnet masking and classless inter-domain routing addressing models (this means it can support multi-area routing/hierarchical design), and it also handles error detection by itself. That all said, it is more CPU intensive and needs more memory compared to RIP, and OSPF is more difficult to configure and administer.

### Important OSPF facts

* Packet Tracer doesn't allow you to configure OSPF through the GUI - everything must be done in the command-line interface (CLI).
* A variety of factors are used to calculate the best path to each LAN, such as speed, cost, and path congestion.
* When the OSPF configurations are made, they use a wildcard mask and an area number.
   * The wildcard mask is the opposite of a subnet mask: 0-bits mean "this bit must match" (the network ID) and 1-bits mean "ignore this bit." Example: subnet mask 255.255.255.0 → wildcard mask 0.0.0.255.
   * The area ID indicates which logical area a router is in. If devices are in the same area, they share more detailed information compared to devices not in the same area (they receive summarized information). These areas are interface-specific, and can be any area between 0 and 4294967295 (area 0 is used as a backbone area that all OSPF areas must connect with).

### How OSPF works

1. **Router IDs:** OSPF assigns each router a unique Router ID (RID). RIDs can be configured manually or assigned automatically; automatic assignment uses the highest loopback IPv4 address, or the highest interface IPv4 address if there's no loopback.
2. **Finding neighbors:** OSPF routers send **Hello packets** to their directly connected OSPF routers (neighbors) to find each other and stay connected.
3. **Sharing LSAs:** Neighbors exchange **link-state advertisements (LSAs)**, which describe their links. The LSAs are passed along until every router has all of them (aka **LSA flooding**).
4. **Building the LSDB:** Each router uses the LSAs to build its **link-state database (LSDB)**, a full map of the network.
5. **Calculating best paths:** The router runs the SPF algorithm using the cost of each link to build the **SPF tree**.
6. **Updating the routing table:** The best paths from the SPF tree go into the routing table. This process is only repeated when a change happens on one of the OSPF-enabled devices.
-----
# 11/17/2026 — Network Defense and Intrusion Prevention

**Summary:** This lecture was about how attackers plan an attack, and the tools a network uses to defend itself: access control, NAT, firewalls, IDS/IPS, and protection against DoS and amplification attacks.

---

## 1. Steps of a Cyber-Attack

Attackers usually go through 3 steps:

1. **Reconnaissance (Recon):** find the targets. Collect information about the organization.
2. **Probe:** look for a weakness (vulnerability) in the targets.
3. **Exploit:** use the weakness to complete the attack.

Defenders should think the same way. If I know what an attacker can find out about us, I know what I need to protect.

---

## 2. Recon: What Can Anyone Find About Champlain?

Using simple public tools, I can find:

- Domain registration info for `champlain.edu`
- Champlain's registered IP addresses
- Accounts that might be useful to an attacker (people, emails)
- Vendors Champlain uses for software and hardware

### Domain registrations (WHOIS)
- **ICANN** (Internet Corporation for Assigned Names and Numbers) manages domain names.
- Every organization has to register its domain, and that info is public.
- I can look it up with a **Domain WHOIS** search for `champlain.edu`.

### IP addresses
- **IANA** (Internet Assigned Numbers Authority) coordinates IP addresses for the whole world.
- IANA splits the world into 5 regions (RIRs). Each one has its own WHOIS service:

| Region | Covers |
|---|---|
| AfriNIC | Africa |
| APNIC | Asia / Pacific |
| ARIN | North America |
| LACNIC | Latin America and Caribbean |
| RIPE | Europe, Middle East, Central Asia |

- Champlain is in the US, so I use **ARIN** → *Advanced Search* → search by **Organization**.

---

## 3. Network-Based Defenses (Overview)

The 4 main network defense techniques:

1. Access Control
2. Firewalls
3. Intrusion Detection (IDS)
4. Intrusion Prevention (IPS)

---

## 4. Access Control

Access control uses network connections and routing devices to control who can reach a system.

### How is the system connected?
- **Not connected to any network (stand-alone):** the best network defense. If there is no connection, nobody can attack it over the network.
- **On a private network (not the Internet):** used in very secure places like the military or the power grid. They run separate networks.
- **On the Internet:** most exposed, needs the most protection.

### Routers
- A router moves traffic between different networks (like a post office sorting mail).
- I can make **routing rules** to control which networks are allowed to talk to each other.
- I can make **ACLs (Access Control Lists)** to drop certain traffic, like:
  - spoofed (fake) addresses
  - certain protocols

### NAT (Network Address Translation)
- Inside the network, computers use **private IP addresses**.
- When they go on the Internet, the router translates them to a **public IP**, and keeps track of each translation in a table.
- Private IP ranges:
  - `10.0.0.0`
  - `172.16.0.0`
  - `192.168.0.0`

**From the diagram:**
- Inside computers: `192.168.3.55`, `192.168.3.74`, server `192.168.3.100`
- The NAT router's outside (public) interface is `129.170.25.0`
- Outbound: the router translates `192.168.3.x` → `129.170.25.x`, so inside computers can reach the Internet ✅
- Inbound: Internet users **cannot** start a connection to `192.168.3.x`, because private addresses are not routed on the Internet ❌

**Why NAT is a defense:** outside people can't directly reach my inside computers. The only traffic that comes back in is replies to connections that an inside computer started.

---

## 5. Firewalls

A firewall is a device that controls traffic **in and out** of a network based on a **ruleset** (a list of allow/deny rules).

**From the "Basic Firewall" diagram:**

| Traffic | Allowed? | Why |
|---|---|---|
| Outside e-mail server → our e-mail server | ✅ Allowed | E-mail needs to come in |
| Outside → our web server (web request) | ✅ Allowed | Our website should be public |
| Employee laptop → Internet (web browsing) | ✅ Allowed | Employees need the web |
| Outside → our web server's SQL service | ❌ Blocked | Database should never be open to the Internet |
| Outside → connect to employee laptop | ❌ Blocked | Nobody outside should start connections to our laptops |
| Web browsing from our e-mail server | ❌ Blocked | Servers shouldn't browse the web; it's a malware risk |

### Layer 4 firewalls
Rules use **Layer 3 (IP addresses)** and **Layer 4 (port numbers)**.

Layer 3 examples (IP only):
- Allow all external systems → `129.170.20.101`
- Allow `153.104.15.6` → `129.170.118.112`
- Allow `153.104.15.0/24` → `129.170.18.0/24`
- Deny Any → `129.170.15.0/24`

Adding Layer 4 (ports):
- Allow all external → `129.170.20.101` on port **80**
- Allow `153.104.15.6:3389` → `129.170.118.112:3389`
- Allow `153.104.15.0/24` → `129.170.18.0/24` on port **443**
- Deny Any → `129.170.15.0/24` on port **3389**

Common ports to remember:

| Port | Protocol |
|---|---|
| 80 | HTTP |
| 443 | HTTPS |
| 3389 | RDP (Remote Desktop) |

### Layer 7 (Application) firewalls
- Newer firewalls.
- They can look at the **whole packet, including the data**, not just IPs and ports.
- They can make rules based on:
  - things inside the data, like URLs
  - specific applications, no matter what port they use
- Examples:
  - Allow port 80 (HTTP) but **block Facebook**
  - Allow port 80 to `129.170.20.101` but **block if the URL has `/admin.php`**

**Layer 4 vs Layer 7 in one line:** Layer 4 only sees the address and port on the envelope. Layer 7 can open the envelope and read the letter.

---

## 6. IDS vs IPS

| | IDS (Intrusion Detection System) | IPS (Intrusion Prevention System) |
|---|---|---|
| What it does | Watches traffic for patterns that look like attacks | Same thing |
| When it finds one | Sends an **alert** to admins | **Blocks/drops** the traffic |
| Comparison | Like a security camera | Like a security guard |

### 3 types of IPS

**1. Signature-based**
- Inspects packets.
- Looks for **known-bad** activity (like antivirus signatures).
- Blocks vulnerability probes, exploits, malicious traffic.
- Weakness: it can't catch brand-new attacks that don't have a signature yet.

**2. Reputation-based**
- Keeps a list of known **bad IP addresses and domain names**.
- The list is updated often (for example, every hour).
- Blocks traffic to/from those bad IPs and domains.

**3. Anomaly-based**
- Inspects **traffic flows**: data about the conversations between hosts (IPs, ports, number of packets, bytes).
- Learns what "normal" looks like and catches **abnormal** activity.
- Can detect:
  - sudden huge amounts of e-mail (a spam engine)
  - network scans
  - port scans on one host
  - Denial-of-Service attacks

### Real products (from the "Network Security Defenses" diagram)

| Product | Type | What it stops |
|---|---|---|
| **Tipping Point** | Signature IPS | Malware, phishing, exploits |
| **Stealthwatch** (Cisco) | Anomaly IPS on the network border | Scans, spam, worms, bots, DoS |
| **Palo Alto** | Layer 7 firewall + signature IPS | Compromise attempts, some malware/spyware/phishing; has a reputation blacklist |

- All of them sit at the **network border**, between the attackers and our systems.
- The red arrow going **out** in the diagram is **data theft** (sensitive data leaving). Defense is not only about stopping things coming in.
- Palo Alto is strong because it combines **sessions (anomaly)** and **packet inspection (signature)** in one device, and it can make rules by application, user and packet content, not just IP and port.

---

## 7. Other Network Defenses

- **VPN:** encrypted remote access, so nobody can sniff the traffic.
- **Secure wireless:** authenticated and encrypted Wi-Fi, so nobody can eavesdrop.

---

## 8. CIA Triad and Network Security

### Confidentiality
- **Broken by:** eavesdropping / sniffing network traffic.
- **Protected by:**
  - securing physical access to network cables/links
  - **encryption**:
    - application data → **HTTPS**
    - wireless → **WPA2**
    - packets when the app doesn't encrypt → **IPsec**

### Availability
- Goal: keep important systems online and responding.
- Main threat: **DoS (Denial of Service)**.
- **DDoS (Distributed DoS):** many systems attack one target together.

---

## 9. DoS / DDoS Methods

### Resource exhaustion
Send so many requests that the service can't keep up. Examples:
- thousands of systems keep downloading a big file from a web server
- flooding a switch with fake source MAC addresses
- sending hundreds of complex queries to a database server

**Diagram:** one attacker controls 5 machines that all hit `example.com`. The normal visitor (green) can't get through because the server is too busy.

### Bandwidth exhaustion
A network link can only carry so many bits per second. If the attacker sends enough traffic, the link fills up and real traffic can't get through.

### Spoofing
- The attacker fakes the **source IP** of a packet so it looks like it came from the victim.
- The server sends its answer to the **victim**, not the attacker.
- **Diagram:** attacker `213.4.99.70` says "Hi, I'm `1.2.3.4`, I need some info" → the network device sends the info to `1.2.3.4` (the victim).
- With enough spoofed packets, the victim is buried in responses it never asked for.

### Amplification (spoofing + small question, big answer)
The attacker sends a **small** request with the victim's spoofed IP, and the server sends a **much bigger** response to the victim.

| Attack | Request | Response | Amplification |
|---|---|---|---|
| DNS (open resolver) | 64 bytes | 3,363 bytes | ~50x |
| NTP `monlist` | 64 bytes | 13,184 bytes | ~206x |

**DNS amplification command from the slide:**
```
dig ANY isc.org @<open resolver IP> +edns=0 +notcp +bufsize=4096
```
- `ANY` → asks for every type of record, so the answer is huge
- `+notcp` → uses UDP, which doesn't check the source, so it can be spoofed
- `+bufsize=4096` → allows a big response

**NTP (Network Time Protocol):**
- Normally used to keep clocks in sync.
- The old **`monlist`** command replies with the **last 600 hosts** that connected to the server. That's a huge answer for a tiny question.

### Real attack numbers

| | DNS attack | NTP attack |
|---|---|---|
| Attacker | 1 laptop | 1 laptop |
| Servers used | 5–7 compromised servers | 1 compromised server |
| Networks that allowed spoofing | 3 | 1 |
| Attack traffic sent | 9 Gbps of DNS requests (to 0.1% of all open resolvers) | 1.94 Gbps of monlist |
| **Result** | **300+ Gbps** | **400+ Gbps** |

**Takeaway:** with amplification, a small amount of resources can create a gigantic attack.

---

## 10. Preventing Amplification Attacks

- **Configure services correctly:**
  - limit what kinds of queries are allowed, and from whom
  - for example, don't run an open DNS resolver for the whole Internet, and turn off NTP `monlist`
- **Use firewalls** as an extra layer of defense.
- Networks should block spoofed packets (ACLs on routers that drop fake source addresses).

---

## Questions to Remember

- **What are the 3 steps of an attack?** Recon → Probe → Exploit.
- **Which RIR covers Champlain?** ARIN.
- **What's the difference between IDS and IPS?** IDS only alerts. IPS can block.
- **Why can't Internet users connect to 192.168.x.x?** Private addresses aren't routed on the Internet; NAT only translates outbound traffic.
- **What makes Layer 7 firewalls different?** They can read the packet's data (URLs, applications), not just IPs and ports.
- **Why does amplification work?** UDP lets the attacker spoof the victim's IP, and the server sends a much larger answer to the victim.

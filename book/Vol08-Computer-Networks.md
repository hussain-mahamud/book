# 📘 Volume 8 — Computer Networks

> OSI layers, TCP vs UDP, protocol-to-layer mapping, and subnetting are guaranteed exam items. Memorize the layer models and be able to subnet on paper.

## Table of Contents
1. [Networking Basics](#1-networking-basics)
2. [Network Types & Topologies](#2-network-types--topologies)
3. [Transmission Media & Devices](#3-transmission-media--devices)
4. [OSI Model](#4-osi-model)
5. [TCP/IP Model](#5-tcpip-model)
6. [TCP vs UDP](#6-tcp-vs-udp)
7. [IP Addressing (IPv4 & IPv6)](#7-ip-addressing-ipv4--ipv6)
8. [Subnetting & CIDR](#8-subnetting--cidr)
9. [Application Layer Protocols](#9-application-layer-protocols)
10. [DNS, DHCP, ARP](#10-dns-dhcp-arp)
11. [Routing & Switching](#11-routing--switching)
12. [Network Security Devices](#12-network-security-devices)
13. [Tools & Miscellaneous](#13-tools--miscellaneous)
14. [Chapter Question Bank](#-chapter-question-bank)
15. [Cheat Sheet](#-cheat-sheet)
16. [Revision Notes](#-revision-notes)

---

## 1. Networking Basics

A **computer network** connects devices to **share resources** (data, printers, internet) and **communicate**.

**Goals:** resource sharing, communication, reliability, scalability, cost reduction.

**Key metrics:**
- **Bandwidth** — max data rate (bps, Mbps, Gbps).
- **Throughput** — actual achieved rate.
- **Latency** — delay (propagation + transmission + queuing + processing).
- **Jitter** — variation in latency.
- **Packet loss** — dropped packets.

**Data communication components:** sender, receiver, message, medium, protocol.
**Transmission modes:** **Simplex** (one-way, TV), **Half-duplex** (both, not simultaneously, walkie-talkie), **Full-duplex** (both simultaneously, phone).
**Switching:** **Circuit switching** (dedicated path, phone) vs **Packet switching** (data in packets, internet) vs message switching.

---

## 2. Network Types & Topologies

**By scale:**
| Type | Scope |
|------|-------|
| **PAN** | Personal (Bluetooth, ~10 m) |
| **LAN** | Local (home, office building) |
| **MAN** | Metropolitan (city) |
| **WAN** | Wide (country/global, e.g., the Internet) |

**Topologies:**
```
BUS:    all devices on one backbone cable (cheap, single point of failure)
STAR:   all connect to a central hub/switch (common, easy to manage)
RING:   each device connects to two others in a loop
MESH:   every device connects to every other (reliable, costly) → n(n-1)/2 links
TREE:   hierarchical (star of stars)
HYBRID: combination
```
> **Exam:** Full mesh with n nodes needs **n(n−1)/2** links. Star is the most common LAN topology (failure of one node doesn't affect others; hub failure does).

---

## 3. Transmission Media & Devices

**Guided (wired):** Twisted pair (UTP/STP — Ethernet), Coaxial cable, **Fiber optic** (light, fastest, immune to EMI, long distance).
**Unguided (wireless):** Radio, microwave, infrared, satellite, Wi-Fi.

**Networking devices (by OSI layer):**
| Device | Layer | Function |
|--------|-------|----------|
| **Repeater** | Physical (1) | Regenerates signal |
| **Hub** | Physical (1) | Broadcasts to all ports (dumb) |
| **Switch** | Data Link (2) | Forwards by **MAC address** (smart) |
| **Bridge** | Data Link (2) | Connects two LAN segments |
| **Router** | Network (3) | Forwards by **IP address** between networks |
| **Gateway** | All layers | Protocol translator |
| **NIC** | Physical/DL | Network interface card (has MAC) |

> **Exam classic:** **Hub** = layer 1, broadcasts (dumb); **Switch** = layer 2, uses MAC (smart); **Router** = layer 3, uses IP, connects different networks.

---

## 4. OSI Model

The **Open Systems Interconnection** model — a 7-layer reference framework by ISO.

```
7. Application   → user interface, HTTP/FTP/SMTP/DNS       (data)
6. Presentation  → encryption, compression, translation    (data)
5. Session       → session establishment/management         (data)
4. Transport     → TCP/UDP, segmentation, flow/error control(segments)
3. Network       → IP, routing, logical addressing          (packets)
2. Data Link     → MAC, framing, error detection (switch)   (frames)
1. Physical      → bits, cables, signals (hub, repeater)    (bits)
```
**Memory tricks (top→bottom):** *"All People Seem To Need Data Processing"*
**Bottom→top:** *"Please Do Not Throw Sausage Pizza Away."*

**PDU per layer:** Application/Presentation/Session = **Data**; Transport = **Segment**; Network = **Packet**; Data Link = **Frame**; Physical = **Bits**.

**Key layer functions:**
- **Transport (4):** end-to-end delivery, **port numbers**, flow control, error control, segmentation.
- **Network (3):** logical addressing (**IP**), routing, packet forwarding.
- **Data Link (2):** physical addressing (**MAC**), framing, error detection (CRC); sublayers **LLC** & **MAC**.

---

## 5. TCP/IP Model

The practical model the Internet runs on — **4 layers** (maps to OSI):

| TCP/IP Layer | OSI equivalent | Protocols |
|--------------|----------------|-----------|
| **Application** | App+Present+Session (5-7) | HTTP, FTP, SMTP, DNS, DHCP |
| **Transport** | Transport (4) | TCP, UDP |
| **Internet** | Network (3) | IP, ICMP, ARP |
| **Network Access / Link** | Data Link + Physical (1-2) | Ethernet, Wi-Fi |

> **Exam:** OSI = 7 layers (reference model); TCP/IP = 4 layers (practical/implemented). Know which protocol lives at which layer.

---

## 6. TCP vs UDP

Both are **Transport layer** protocols using **port numbers**.

| Feature | **TCP** | **UDP** |
|---------|---------|---------|
| Connection | Connection-oriented (**3-way handshake**) | Connectionless |
| Reliability | Reliable (ACK, retransmission) | Unreliable (best effort) |
| Ordering | Ordered delivery | No ordering |
| Speed | Slower (overhead) | Faster |
| Header | 20 bytes | 8 bytes |
| Flow/Congestion control | Yes | No |
| Use cases | Web (HTTP), email, file transfer | Streaming, DNS, VoIP, gaming |

**TCP 3-way handshake:**
```
Client ──SYN──▶ Server
Client ◀SYN-ACK─ Server
Client ──ACK──▶ Server   (connection established)
```
**Connection close:** 4-way handshake (FIN/ACK).

> **Exam gold:** TCP = reliable, ordered, connection-oriented (3-way handshake); UDP = fast, connectionless, for streaming/VoIP/DNS.

---

## 7. IP Addressing (IPv4 & IPv6)

**IPv4** — 32-bit address, written as 4 octets (dotted decimal): `192.168.1.1`. ~4.3 billion addresses.

**Address classes:**
| Class | Range (1st octet) | Default mask | Use |
|-------|-------------------|--------------|-----|
| **A** | 1–126 | /8 (255.0.0.0) | Very large networks |
| **B** | 128–191 | /16 (255.255.0.0) | Medium networks |
| **C** | 192–223 | /24 (255.255.255.0) | Small networks |
| **D** | 224–239 | — | Multicast |
| **E** | 240–255 | — | Experimental |

- **127.x.x.x** = loopback (127.0.0.1 = localhost).
- **Private ranges:** 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 (not routable on the Internet; used with **NAT**).
- **Public vs Private:** private addresses reused internally; NAT maps them to a public IP.

**IPv6** — 128-bit, hexadecimal, 8 groups: `2001:0db8:85a3::8a2e:0370:7334`. Solves IPv4 exhaustion.
| IPv4 | IPv6 |
|------|------|
| 32-bit | 128-bit |
| Dotted decimal | Hex colon |
| ~4.3 billion | ~3.4×10³⁸ |
| NAT needed | Huge space, no NAT |
| Broadcast | No broadcast (uses multicast/anycast) |

---

## 8. Subnetting & CIDR

**Subnetting** — dividing a network into smaller subnetworks to improve utilization and security.

**Subnet mask** separates the **network** portion from the **host** portion.
```
IP:   192.168.1.10
Mask: 255.255.255.0  (/24)
      ▲ network ▲  ▲host▲
```
**CIDR (Classless Inter-Domain Routing):** `/n` = number of network bits. `/24` = 255.255.255.0.

**Key formulas:**
```
Number of subnets      = 2^(borrowed bits)
Hosts per subnet       = 2^(host bits) − 2   (subtract network + broadcast)
Block size             = 256 − (mask octet value)
```
**Example:** `/26` → mask 255.255.255.192 → host bits = 6 → hosts = 2⁶−2 = **62**; subnets from a /24 = 2² = **4**; block size = 256−192 = **64**.
- **Network address:** all host bits 0. **Broadcast address:** all host bits 1.

**Common prefixes:**
| CIDR | Mask | Hosts |
|------|------|-------|
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |
| /28 | 255.255.255.240 | 14 |
| /30 | 255.255.255.252 | 2 (point-to-point) |

> **Exam:** Hosts per subnet = 2^(host bits) − 2. Memorize the /24–/30 host counts.

---

## 9. Application Layer Protocols

| Protocol | Port | Purpose | Transport |
|----------|------|---------|-----------|
| **HTTP** | 80 | Web pages | TCP |
| **HTTPS** | 443 | Secure web (TLS/SSL) | TCP |
| **FTP** | 20/21 | File transfer | TCP |
| **SSH** | 22 | Secure remote login | TCP |
| **Telnet** | 23 | Remote login (insecure) | TCP |
| **SMTP** | 25 | Send email | TCP |
| **DNS** | 53 | Name resolution | UDP/TCP |
| **DHCP** | 67/68 | Auto IP assignment | UDP |
| **POP3** | 110 | Retrieve email (download) | TCP |
| **IMAP** | 143 | Retrieve email (sync) | TCP |
| **HTTPS/TLS** | 443 | Secure | TCP |

**HTTP methods:** GET (retrieve), POST (create), PUT (update/replace), PATCH (partial update), DELETE, HEAD, OPTIONS.
**HTTP status codes:** 1xx info, 2xx success (200 OK, 201 Created), 3xx redirect (301, 304), 4xx client error (400, 401, 403, **404** Not Found), 5xx server error (500, 502, 503).

> **Exam:** Memorize port numbers (80, 443, 22, 21, 25, 53, 110, 143) and that DNS mainly uses **UDP** (TCP for large transfers/zone transfer). **POP3 downloads/deletes; IMAP syncs across devices.**

---

## 10. DNS, DHCP, ARP

- **DNS (Domain Name System):** translates domain names → IP addresses (like a phonebook). Hierarchy: root → TLD (.com, .bd) → authoritative. Record types: **A** (IPv4), **AAAA** (IPv6), **CNAME** (alias), **MX** (mail), **NS**, **PTR** (reverse). Uses port **53**.
- **DHCP (Dynamic Host Configuration Protocol):** automatically assigns IP, subnet mask, gateway, DNS to devices. Process **DORA**: **D**iscover → **O**ffer → **R**equest → **A**cknowledge.
- **ARP (Address Resolution Protocol):** maps a known **IP → MAC** address within a LAN. **RARP** does the reverse (MAC → IP).

> **Exam:** DNS = name→IP; DHCP = auto IP (DORA); ARP = IP→MAC.

---

## 11. Routing & Switching

**Switching** (layer 2) — forwards frames by MAC within a LAN. A switch builds a **MAC address table**. **VLANs** segment a switch logically.

**Routing** (layer 3) — forwards packets between networks by IP.
- **Static routing** — manually configured.
- **Dynamic routing** — learned via protocols:
  | Protocol | Type | Metric |
  |----------|------|--------|
  | **RIP** | Distance vector | Hop count (max 15) |
  | **OSPF** | Link state | Cost (bandwidth) |
  | **BGP** | Path vector | Between autonomous systems (Internet backbone) |
- **NAT (Network Address Translation):** maps private IPs → a public IP (conserves IPv4).
- **Default gateway** — router a host uses to reach other networks.

---

## 12. Network Security Devices

- **Firewall** — filters traffic by rules (allow/deny by IP/port/protocol). Types: packet-filtering, stateful, application/proxy, next-gen.
- **IDS (Intrusion Detection System)** — detects & alerts on suspicious activity (passive).
- **IPS (Intrusion Prevention System)** — detects **and blocks** (active, inline).
- **VPN (Virtual Private Network)** — encrypted tunnel over a public network (secure remote access). Protocols: IPsec, OpenVPN, WireGuard.
- **Load Balancer** — distributes traffic across servers (round-robin, least-connections) for availability/scaling.
- **Proxy server** — intermediary for requests (caching, filtering, anonymity).

> **Exam:** IDS **detects** (alerts); IPS **detects + prevents** (blocks). Firewall filters by rules. *(Cryptography/attacks are in Volume 10.)*

---

## 13. Tools & Miscellaneous

- **ping** — test reachability (uses **ICMP**).
- **traceroute/tracert** — path to a host.
- **nslookup/dig** — DNS queries.
- **ipconfig/ifconfig** — view IP configuration.
- **netstat** — connections & ports.
- **Wireshark** — packet capture & analysis (sniffer).
- **Error detection:** parity, checksum, **CRC (Cyclic Redundancy Check)**. **Error correction:** Hamming code.
- **Multiplexing:** FDM (frequency), TDM (time), WDM (wavelength, fiber).

---

# 📝 Chapter Question Bank

## ✅ 50 Multiple Choice Questions

**1.** How many layers in the OSI model?
A) 4 B) 5 C) 7 D) 6
**Ans: C.**

**2.** How many layers in TCP/IP?
A) 4 B) 5 C) 7 D) 3
**Ans: A.**

**3.** Which layer handles routing?
A) Data Link B) Network C) Transport D) Physical
**Ans: B.**

**4.** IP addressing works at which OSI layer?
A) 2 B) 3 C) 4 D) 7
**Ans: B.**

**5.** MAC addressing is at which layer?
A) Physical B) Data Link C) Network D) Transport
**Ans: B.**

**6.** The PDU at the Transport layer is a:
A) Frame B) Packet C) Segment D) Bit
**Ans: C.**

**7.** Which is connection-oriented?
A) UDP B) TCP C) IP D) ICMP
**Ans: B.**

**8.** TCP uses a ___-way handshake.
A) 2 B) 3 C) 4 D) 5
**Ans: B.**

**9.** Which is faster and connectionless?
A) TCP B) UDP C) HTTP D) FTP
**Ans: B.**

**10.** Default port for HTTP:
A) 21 B) 80 C) 443 D) 25
**Ans: B.**

**11.** HTTPS port:
A) 80 B) 8080 C) 443 D) 22
**Ans: C.**

**12.** SSH port:
A) 22 B) 23 C) 25 D) 21
**Ans: A.**

**13.** DNS mainly uses:
A) TCP B) UDP C) ICMP D) ARP
**Ans: B.**

**14.** DNS translates:
A) MAC→IP B) Name→IP C) IP→MAC D) Port→IP
**Ans: B.**

**15.** DHCP process order:
A) DORA B) DROA C) ADOR D) RADO
**Ans: A.** Discover-Offer-Request-Acknowledge.

**16.** ARP maps:
A) Name→IP B) IP→MAC C) MAC→IP D) IP→Port
**Ans: B.**

**17.** IPv4 address is:
A) 16-bit B) 32-bit C) 64-bit D) 128-bit
**Ans: B.**

**18.** IPv6 address is:
A) 32-bit B) 64-bit C) 128-bit D) 256-bit
**Ans: C.**

**19.** 192.168.1.1 belongs to class:
A) A B) B C) C D) D
**Ans: C.**

**20.** Loopback address:
A) 0.0.0.0 B) 127.0.0.1 C) 255.255.255.255 D) 192.168.0.1
**Ans: B.**

**21.** Hosts in a /26 subnet:
A) 30 B) 62 C) 126 D) 14
**Ans: B.** 2⁶−2.

**22.** /24 mask is:
A) 255.0.0.0 B) 255.255.0.0 C) 255.255.255.0 D) 255.255.255.128
**Ans: C.**

**23.** Which device uses MAC to forward?
A) Hub B) Switch C) Router D) Repeater
**Ans: B.**

**24.** Which connects different networks by IP?
A) Switch B) Hub C) Router D) Bridge
**Ans: C.**

**25.** A hub operates at layer:
A) 1 B) 2 C) 3 D) 4
**Ans: A.**

**26.** Which topology needs n(n−1)/2 links?
A) Star B) Ring C) Full mesh D) Bus
**Ans: C.**

**27.** Fastest transmission medium:
A) UTP B) Coaxial C) Fiber optic D) Radio
**Ans: C.**

**28.** POP3 vs IMAP: which syncs across devices?
A) POP3 B) IMAP C) SMTP D) FTP
**Ans: B.**

**29.** SMTP is used to:
A) Receive email B) Send email C) Browse D) Transfer files
**Ans: B.**

**30.** Which HTTP method creates a resource?
A) GET B) POST C) DELETE D) HEAD
**Ans: B.**

**31.** 404 status code means:
A) OK B) Redirect C) Not Found D) Server error
**Ans: C.**

**32.** 500 status code is a:
A) Client error B) Server error C) Success D) Redirect
**Ans: B.**

**33.** NAT is used to:
A) Encrypt B) Map private↔public IP C) Route by hops D) Resolve names
**Ans: B.**

**34.** RIP uses which metric?
A) Cost B) Hop count C) Bandwidth D) Delay
**Ans: B.**

**35.** OSPF is a ___ protocol.
A) Distance vector B) Link state C) Path vector D) Static
**Ans: B.**

**36.** BGP runs between:
A) Hosts B) Switches C) Autonomous systems D) VLANs
**Ans: C.**

**37.** IDS is:
A) Active blocking B) Passive detection C) A firewall D) A router
**Ans: B.**

**38.** IPS does:
A) Detect only B) Detect + block C) Route D) Switch
**Ans: B.**

**39.** VPN provides:
A) Faster speed B) Encrypted tunnel C) More IPs D) DNS
**Ans: B.**

**40.** Which tool uses ICMP to test reachability?
A) nslookup B) ping C) netstat D) ftp
**Ans: B.**

**41.** Wireshark is a:
A) Firewall B) Packet sniffer/analyzer C) Router D) Load balancer
**Ans: B.**

**42.** Full-duplex means:
A) One way B) Both, not simultaneously C) Both simultaneously D) None
**Ans: C.**

**43.** The Internet uses which switching?
A) Circuit B) Packet C) Message D) None
**Ans: B.**

**44.** CRC is used for:
A) Encryption B) Error detection C) Routing D) Compression
**Ans: B.**

**45.** Private IP range includes:
A) 8.8.8.8 B) 192.168.0.0/16 C) 1.1.1.1 D) 127.0.0.1
**Ans: B.**

**46.** Which layer does encryption/compression (OSI)?
A) Session B) Presentation C) Transport D) Application
**Ans: B.**

**47.** Broadcast address of a subnet has host bits:
A) All 0 B) All 1 C) Mixed D) 127
**Ans: B.**

**48.** FTP uses ports:
A) 80/443 B) 20/21 C) 22/23 D) 25/110
**Ans: B.**

**49.** Which layer provides port numbers?
A) Network B) Transport C) Data Link D) Session
**Ans: B.**

**50.** A load balancer distributes:
A) IP addresses B) Traffic across servers C) DNS records D) Packets by MAC
**Ans: B.**

---

## ✍️ 20 Short Questions
1. Define a computer network and its goals.
2. Bandwidth vs throughput vs latency.
3. Simplex vs half-duplex vs full-duplex.
4. Circuit vs packet switching.
5. Explain network types (PAN/LAN/MAN/WAN) and topologies.
6. Compare hub, switch, and router (with layers).
7. List the 7 OSI layers with functions and PDUs.
8. OSI vs TCP/IP model.
9. TCP vs UDP with the 3-way handshake.
10. Explain IPv4 classes and private addresses.
11. IPv4 vs IPv6.
12. What is subnetting? Give the host/subnet formulas.
13. Compute hosts and subnets for a /26.
14. List key application protocols with ports.
15. Explain DNS, DHCP (DORA), and ARP.
16. HTTP methods and status code categories.
17. Static vs dynamic routing; RIP vs OSPF vs BGP.
18. What is NAT and why is it needed?
19. Firewall, IDS, IPS, VPN — one line each.
20. Error detection methods (parity, checksum, CRC).

## 🧾 10 Long Questions
1. Explain the OSI model layer by layer with functions, PDUs, and devices.
2. Explain the TCP/IP model and map protocols to layers.
3. Compare TCP and UDP in detail; explain connection setup/teardown.
4. Explain IP addressing: classes, private/public, IPv4 vs IPv6.
5. Explain subnetting and CIDR with worked examples and formulas.
6. Explain application-layer protocols with ports and use cases.
7. Explain DNS resolution, DHCP DORA, and ARP in detail.
8. Explain routing and switching, static vs dynamic, RIP/OSPF/BGP, NAT.
9. Explain network security devices: firewall, IDS/IPS, VPN, load balancer, proxy.
10. Explain transmission media, topologies, switching, and multiplexing.

## 🎤 20 Viva Questions (answers)
1. **OSI layers?** 7 (Physical→Application).
2. **TCP/IP layers?** 4.
3. **Routing layer?** Network (3).
4. **MAC layer?** Data Link (2).
5. **Transport PDU?** Segment.
6. **TCP vs UDP?** Reliable/ordered/connection vs fast/connectionless.
7. **3-way handshake?** SYN, SYN-ACK, ACK.
8. **HTTP/HTTPS ports?** 80 / 443.
9. **DNS port & job?** 53; name→IP.
10. **DHCP process?** DORA.
11. **ARP?** IP→MAC.
12. **IPv4 vs IPv6 size?** 32 vs 128 bits.
13. **Loopback?** 127.0.0.1.
14. **Hub vs switch vs router?** L1 broadcast / L2 MAC / L3 IP.
15. **Subnet hosts formula?** 2^(host bits)−2.
16. **/24 mask?** 255.255.255.0.
17. **NAT?** Private↔public IP mapping.
18. **IDS vs IPS?** Detect vs detect+block.
19. **VPN?** Encrypted tunnel.
20. **ping uses?** ICMP.

## 💻 Numerical/Practical Exercises
1. Given an IP + mask, find network address, broadcast, first/last host, host count.
2. Subnet a /24 into 4 subnets; list ranges.
3. Determine the class and default mask of given IPs.
4. Convert an IPv4 address to binary and back.
5. Identify which protocol/port for a given scenario.
6. Trace the OSI encapsulation of an HTTP request (data→segment→packet→frame→bits).
7. Compute CIDR notation from a subnet mask and vice versa.
8. Given a routing scenario, choose static vs dynamic and RIP vs OSPF.

## 🧩 Interview Questions
- What happens end-to-end when you type a URL and press Enter? (DNS→TCP→HTTP…)
- Why does DNS use UDP but switch to TCP sometimes?
- Explain how NAT lets many devices share one public IP.
- When would you choose UDP over TCP in an application?
- How does a switch differ from a router in a home network?

---

# 📄 Cheat Sheet
```
OSI (7): Physical Data-Link Network Transport Session Presentation Application
  "Please Do Not Throw Sausage Pizza Away" (bottom→top)
PDU: bits(L1) frames(L2) packets(L3) segments(L4) data(L5-7)
TCP/IP (4): Link, Internet, Transport, Application
DEVICES: Hub(L1 broadcast) Switch(L2 MAC) Router(L3 IP) Repeater(L1) Gateway(all)
TCP: reliable,ordered,connection,3-way handshake(SYN/SYN-ACK/ACK),20B header
UDP: fast,connectionless,unreliable,8B header → DNS/VoIP/streaming
PORTS: HTTP80 HTTPS443 FTP20/21 SSH22 Telnet23 SMTP25 DNS53 DHCP67/68 POP110 IMAP143
IPv4: 32-bit; classes A(1-126)/8 B(128-191)/16 C(192-223)/24 D=multicast
  loopback 127.0.0.1; private 10/8,172.16/12,192.168/16 (NAT)
IPv6: 128-bit hex, no broadcast
SUBNET: hosts=2^(hostbits)−2; subnets=2^(borrowed); block=256−maskoctet
  /24=254 /25=126 /26=62 /27=30 /28=14 /30=2
DNS(name→IP,53) DHCP(DORA) ARP(IP→MAC)
HTTP: GET/POST/PUT/DELETE; 200 OK,301,404 NotFound,500 ServerError
ROUTING: static | dynamic RIP(hops) OSPF(cost/link-state) BGP(AS/path)
NAT private↔public; DEFAULT GATEWAY reaches other networks
SECURITY: Firewall(rules) IDS(detect) IPS(detect+block) VPN(tunnel) LB(distribute)
TOOLS: ping(ICMP) traceroute nslookup netstat Wireshark(sniffer)
ERROR: parity/checksum/CRC(detect), Hamming(correct)
```

# 🔁 Revision Notes
- OSI 7 layers + mnemonic + PDU per layer + which device/protocol per layer.
- OSI(7, reference) vs TCP/IP(4, practical).
- TCP (reliable, 3-way handshake) vs UDP (fast, connectionless).
- Memorize port numbers and protocol→layer mapping.
- IPv4 classes, private ranges, loopback; IPv4 vs IPv6.
- Subnetting: hosts = 2^host−2; memorize /24–/30 counts; practice on paper.
- DNS(name→IP), DHCP(DORA), ARP(IP→MAC).
- Hub(L1)/Switch(L2)/Router(L3); RIP/OSPF/BGP; NAT.
- IDS(detect) vs IPS(block); firewall; VPN; ping uses ICMP.

---
*End of Volume 8. Next: Volume 9 — Software Engineering.*

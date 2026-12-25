# Computer Networks & the Internet — Study Notes

## 1. Introduction to Computer Networks

A **computer network** is a system of two or more interconnected computing devices (computers, servers, smartphones, routers) that exchange data and share hardware or software resources over wired or wireless communication channels.

### 1.1 Core Components of a Network

Every network relies on five fundamental building blocks:

| Component | Description |
|-----------|-------------|
| **Nodes (End Devices)** | Any device that sends, receives, or processes data (laptops, servers, smartphones, smart TVs, network printers) |
| **Transmission Media (Links)** | Physical or wireless pathways carrying signals — **Guided (wired):** twisted-pair Ethernet (Cat5e/Cat6), coaxial, fiber-optic; **Unguided (wireless):** Wi-Fi, Bluetooth, cellular (4G/5G), satellite |
| **Networking Devices** | Hardware directing/managing traffic — **Switches** (connect devices in a local network), **Routers** (connect different networks, route to internet), **Modems** (convert digital data to ISP signals) |
| **Protocols** | Standardized rules/formats governing communication, packaging, error checking (TCP/IP, HTTP/HTTPS, DNS, Wi-Fi/IEEE 802.11) |
| **Network Addressing** | Unique identifiers — **MAC Address:** permanent physical hardware address on the NIC; **IP Address:** logical network address (IPv4/IPv6) locating a device across networks |

### 1.2 Types of Networks (By Geographical Scale)

| Network Type | Full Name | Typical Coverage | Common Examples |
|--------------|-----------|------------------|-----------------|
| **PAN** | Personal Area Network | ~1–10 meters (individual workspace) | Bluetooth earbuds, smartwatch connected to phone |
| **LAN** | Local Area Network | Single room, home, office, school building | Home Wi-Fi router network, college computer lab |
| **MAN** | Metropolitan Area Network | Across a city or large university campus | City-wide cable TV network, municipal fiber |
| **WAN** | Wide Area Network | Countries, continents, globally | The Internet, multinational bank branch networks |

### 1.3 Primary Benefits of Networking

- **Resource Sharing:** Share expensive hardware (printers, scanners, NAS drives) and centralized software licenses.
- **Fast Data & File Exchange:** Instant sharing of documents, media, databases without physical drives.
- **Communication & Collaboration:** Email, instant messaging, VoIP calls, video conferencing.
- **Centralized Data Management & Backup:** Critical data stored securely on central servers with unified access controls and automated backups.

---

## 2. Why Computer Networking Is Essential

### 2.1 Resource Sharing & Cost Efficiency

- **Hardware Sharing:** Dozens of office/lab computers share a single high-speed laser printer, scanner, or NAS drive.
- **Software & License Sharing:** Organizations host applications on central servers (**client-server model**) rather than installing standalone copies on every machine — cuts licensing and IT maintenance costs.

### 2.2 Fast Communication & Real-Time Collaboration

- **Instant Messaging & Conferencing:** Email, VoIP voice calls, live video meetings (Zoom, Microsoft Teams) across cities/continents.
- **Simultaneous Team Collaboration:** Google Workspace, GitHub allow distributed teams to edit documents, write code, manage projects in real time.

### 2.3 Centralized Data Management, Security & Backup

- **Single Source of Truth:** Databases for banks, hospitals, universities, e-commerce live on central servers so every authorized user accesses accurate, up-to-date records.
- **Automated Backups & Disaster Recovery:** IT teams schedule automated backups network-wide and enforce uniform firewall, encryption, and user-permission policies from one place.

### 2.4 Access to Cloud Services & Distributed Computing

- **Cloud Computing:** Google Drive, Netflix, AWS, Microsoft Azure rely entirely on high-speed networks to deliver storage and computing power on demand.
- **Load Balancing & High Availability:** Networks link multiple servers so if one fails or experiences heavy traffic, another takes over seamlessly.

### 2.5 Backbone of Modern Daily Life & Economy

- **Digital Payments & Banking:** UPI transactions, ATM networks, online banking, stock exchanges.
- **E-Commerce & Logistics:** Online shopping platforms, real-time parcel tracking, automated supply chains.
- **Education, Healthcare & Governance:** Online classes, telemedicine, e-governance portals, smart IoT devices.

---

## 3. Data Transmission Media

### 3.1 Guided Media (Wired)

Signals directed along a solid physical conductor:

| Medium | Description |
|--------|-------------|
| **Twisted-Pair Cable** | Two insulated copper wires twisted to cancel EMI. **UTP (Unshielded):** inexpensive, flexible, standard for Ethernet LANs (Cat5e, Cat6). **STP (Shielded):** metallic foil wrap blocks heavy industrial noise. |
| **Coaxial Cable** | Central copper core + insulation + braided metallic shield + outer jacket. Higher bandwidth and noise immunity than twisted pair; used for cable TV and broadband internet. |
| **Fiber-Optic Cable** | Ultra-pure glass/plastic strands transmitting data as pulses of light via total internal reflection. Ultra-high bandwidth (terabits/sec), immune to EMI, carries signals tens of km without loss (internet backbones, FTTH broadband). |

### 3.2 Unguided Media (Wireless)

Signals travel through open air/space as electromagnetic waves:

| Medium | Description |
|--------|-------------|
| **Radio Waves** | Omnidirectional (3 kHz – 1 GHz), penetrate walls easily; used for Wi-Fi, Bluetooth, FM radio, cellular networks. |
| **Microwaves** | High-frequency, directional (1 GHz – 300 GHz), require line-of-sight alignment; used for point-to-point telecom towers and satellite links. |
| **Infrared (IR)** | Short-range, blocked by solid walls; used in TV remotes and short-range device-to-device links. |

### 3.3 Transmission Media Comparison

| Medium | Signal Type | Speed / Bandwidth | Interference Immunity | Typical Use |
|--------|-------------|-------------------|----------------------|-------------|
| Twisted-Pair (UTP) | Electrical | Moderate–High (1–10 Gbps) | Low–Moderate | Ethernet LANs, telephone lines |
| Coaxial Cable | Electrical | Moderate (up to ~1–10 Gbps) | High | Cable TV, broadband modems |
| Fiber-Optic | Light pulses | Ultra-High (10 Gbps – Tbps+) | Complete immunity | Internet backbones, long-distance links |
| Radio / Wi-Fi | Electromagnetic | Moderate–High | Low (shared airspace) | Wireless LANs, mobile devices |
| Microwave / Satellite | Electromagnetic | High | Moderate (weather-sensitive) | Cellular backhaul, GPS/TV |

---

## 4. Data Transmission Across Media

### 4.1 Signal Encoding (Digital vs. Analog)

- **Digital Transmission:** Sends discrete voltage levels or light pulses (HIGH = 1, LOW = 0) directly over short-range cables (Ethernet).
- **Analog Transmission (Modulation):** Converts digital bits into continuous sine waves by varying **Amplitude (ASK)**, **Frequency (FSK)**, or **Phase (PSK)** to travel over radio waves, telephone lines, or optical carriers.

### 4.2 Transmission Direction Modes

| Mode | Description | Example |
|------|-------------|---------|
| **Simplex** | One-way communication only | Keyboard to CPU, TV broadcasting |
| **Half-Duplex** | Two-way, but only one direction at a time | Walkie-talkies |
| **Full-Duplex** | Simultaneous two-way communication | Modern telephone calls, switched Ethernet |

### 4.3 Parallel vs. Serial Transmission

- **Parallel Transmission:** Sends multiple bits (8, 16, 32) simultaneously over separate wires. Very fast over short distances (inside a CPU bus), but impractical over long cables due to signal skew and cost.
- **Serial Transmission:** Sends bits one after another over a single channel. Used across all modern networks (USB, Ethernet, Fiber, Wi-Fi):
  - **Asynchronous:** One byte at a time framed by Start/Stop bits (no shared clock).
  - **Synchronous:** Continuous streams of data frames synchronized by a shared clock for maximum speed.

---

## 5. Data Transmission in a Network

### 5.1 Switching Techniques

| Feature | Circuit Switching | Message Switching | Packet Switching |
|---------|-------------------|-------------------|------------------|
| **Dedicated Path** | Yes (reserved end-to-end) | No | No (shared dynamically) |
| **Data Unit** | Continuous bit stream | Entire message | Small packets |
| **Bandwidth Efficiency** | Low (reserved even when idle) | Moderate | High (shared across many users) |
| **Primary Use Case** | Traditional voice telephony | Early telegraph/email | The Internet, LANs, Wi-Fi |

- **Circuit Switching:** Dedicated, exclusive physical path established for the entire session (landline telephones). Guaranteed bandwidth, zero queuing delay, but wastes capacity during silent pauses.
- **Message Switching:** Entire message sent as one complete unit node-to-node using **store-and-forward** — each node receives, stores on disk, forwards when next link is free. No dedicated path needed, but large messages cause high latency and heavy storage needs.
- **Packet Switching (Internet Standard):** Splits data into small chunks called **packets** (typically up to ~1,500 bytes). Each packet carries a header with source/destination IP addresses, travels independently, reassembled in order at destination. Highly efficient bandwidth sharing and fault tolerance; packets may arrive out of order or experience queuing delays.

### 5.2 Core Steps of Network Data Transmission

1. **Segmentation & Encapsulation:** Large application data broken into smaller segments, wrapped with protocol headers at each layer — Port numbers (Transport), IP addresses (Network), MAC addresses (Data Link).
2. **Transmission Mode Selection:**
   - **Unicast:** One-to-one (browsing a website)
   - **Broadcast:** One-to-all on a local network (ARP request)
   - **Multicast:** One-to-many subscribed receivers (live IPTV streaming)
3. **Routing & Forwarding:** Local switches forward frames within a LAN using MAC addresses; routers inspect destination IP addresses and consult routing tables to hop packets across networks.
4. **Flow & Error Control:**
   - **Flow Control:** Ensures a fast sender does not overwhelm a slower receiver's buffer (TCP sliding window).
   - **Error Control:** Detects corrupted/lost bits using Parity bits, Checksums, or **CRC (Cyclic Redundancy Check)**; requests retransmission (**ARQ**) if damaged.
5. **De-encapsulation & Reassembly:** Receiving device strips off each header layer, verifies integrity, reorders packets by sequence number, delivers complete data to the target application.

### 5.3 Key Performance Metrics

| Metric | Description |
|--------|-------------|
| **Bandwidth** | Maximum theoretical data capacity of a link (Mbps/Gbps) |
| **Throughput** | Actual real-world rate of successful data delivery |
| **Latency (Delay)** | Time for a packet to travel source → destination (ms) |
| **Jitter & Packet Loss** | Jitter = variation in packet arrival times (critical for video calls/gaming); Packet Loss = percentage of packets dropped before reaching destination |

---

## 6. LAN, MAN, and WAN

| Feature | LAN | MAN | WAN |
|---------|-----|-----|-----|
| **Geographical Coverage** | Small area (room, home, building, up to ~2 km) | City or large metro region (~5–50 km) | Country, continent, global (unlimited) |
| **Ownership** | Private (single person/organization) | Public or private (telecoms, city authorities) | Distributed/collective (ISPs, telecom carriers) |
| **Transmission Media** | Ethernet (Cat5e/6), Wi-Fi | Fiber-optic cables, metro microwave links | Leased fiber lines, undersea cables, satellites |
| **Speed & Bandwidth** | Very high (1 Gbps – 10+ Gbps) | High (100 Mbps – 10+ Gbps) | Moderate to high (varies by link & distance) |
| **Latency & Error Rate** | Lowest latency, lowest error rate | Moderate latency and error rate | Highest latency, higher error rate |
| **Setup & Maintenance Cost** | Low | Moderate | Very high |

- **LAN:** Connects computers/peripherals within a small confined area (home, office floor, school lab). Privately owned; highest speeds, lowest latency/error rates.
- **MAN:** Spans an entire city, town, or large multi-campus zone (5–50 km), interconnecting multiple LANs into a high-speed regional network. Operated by municipality, telecom provider, or large enterprise using fiber-optic rings or microwave links.
- **WAN:** Covers states, countries, continents by linking LANs and MANs over long-distance lines. Rarely owned by one organization — relies on leased telecom infrastructure, undersea fiber cables, cellular towers, satellites managed by multiple ISPs. Examples: The Internet (largest public WAN), global corporate networks, Indian Railways' CRIS network.

---

## 7. Network Topologies

A topology describes how nodes and cables are arranged in a network. Each layout balances cost, scalability, and fault tolerance differently.

### 7.1 Star Topology (Most Common in Modern LANs)

Every device connects individually to a central hub/switch via a dedicated point-to-point cable.

- **Pros:** Easy to install, troubleshoot, expand; if one device/cable fails, rest of network continues unaffected.
- **Cons:** More cabling than Bus; if central switch/hub fails, entire network goes down (**single point of failure**).

### 7.2 Bus Topology

All devices connect along a single shared main cable (**backbone**) with terminators at both ends to absorb signals and prevent bounce-back.

- **Pros:** Inexpensive, minimal cabling; easy to set up for very small temporary networks.
- **Cons:** Only one device can transmit at a time (collisions slow traffic); if backbone cable breaks, entire network fails; difficult to isolate faults.

### 7.3 Ring Topology

Each device connects to exactly two neighbors, forming a closed circular loop; data travels in one direction (or both in dual-ring) using a **token** to avoid collisions.

- **Pros:** Equal access for all devices, no packet collisions; predictable under heavy traffic loads.
- **Cons:** In single-ring setup, one broken cable/failed node disrupts the whole loop; adding/removing a device temporarily interrupts network activity.

### 7.4 Mesh Topology

Every device interconnected with multiple (or all) other devices — **Full Mesh** (every node connects directly to every other, requiring n(n−1)/2 links) or **Partial Mesh**.

- **Pros:** Highest fault tolerance (if one link fails, traffic reroutes instantly); no traffic congestion; high privacy/security.
- **Cons:** Extremely expensive and complex to wire/maintain as nodes grow (used mainly in core internet backbones, data centers, wireless mesh networks).

### 7.5 Topology Comparison

| Topology | Central Device | Fault Tolerance | Cabling Cost | Scalability |
|----------|----------------|-----------------|--------------|-------------|
| **Star** | Switch/Hub | High for nodes; low for central switch | Moderate | High (easy to add ports) |
| **Bus** | None (terminators only) | Very low (backbone break kills all) | Lowest | Low (performance drops fast) |
| **Ring** | None | Low (single ring) / Moderate (dual ring) | Low | Moderate (disrupts ring on change) |
| **Mesh** | None | Highest (multiple redundant paths) | Highest | Low for wired; high for wireless |

---

## 8. Communication Protocols

A **communication protocol** is a formal set of rules and conventions allowing devices from different manufacturers running different OSs to understand one another. Protocols define **syntax** (data format), **semantics** (control meaning of fields), and **timing** (when and how fast data is sent).

### 8.1 Essential Network Protocols by Function

| Function | Protocol | Description |
|----------|----------|-------------|
| **Addressing & Routing** | **IP (IPv4/IPv6)** | Assigns logical addresses; routes packets across interconnected networks |
| | **ARP** | Maps a known IP address to a device's physical MAC address inside a LAN |
| **Reliable vs. Fast Transport** | **TCP** | Connection-oriented; guarantees reliable, in-order delivery using acknowledgments and retransmissions (web browsing, email, file transfers) |
| | **UDP** | Connectionless, lightweight; sends rapidly without delivery checks (live video streaming, gaming, DNS lookups) |
| **Application & Web Services** | **HTTP/HTTPS** | Transfers web pages between browsers and servers (HTTPS encrypts via TLS/SSL) |
| | **DNS** | Translates human-friendly domain names (google.com) into numerical IP addresses |
| | **SMTP, IMAP, POP3** | Email sending (SMTP) and retrieval (IMAP/POP3) |
| | **FTP/SFTP** | File transfer between client and server (SFTP adds SSH encryption) |
| | **DHCP** | Automatically assigns IP addresses, subnet masks, gateways to devices joining a network |

---

## 9. Networking Devices

| Device | Primary Role | Addressing Used | Scope |
|--------|--------------|-----------------|-------|
| **Hub** (Layer 1) | Broadcasts raw signals to all ports | None | Single LAN (legacy) |
| **Switch** (Layer 2) | Forwards frames directly to target device | MAC Address | Within a single LAN |
| **Router** (Layer 3) | Connects different networks & routes packets | IP Address | Between LANs and WANs |
| **Modem** | Converts digital data ↔ ISP line signals | Line modulation | Home/Office to ISP |
| **Gateway** (Layers 1–7) | Translates between dissimilar network protocols | Protocol conversion | Cross-network / Cross-protocol |

- **Hub:** Basic multi-port device; broadcasts incoming signals to every port, causing collisions and wasted bandwidth (largely obsolete).
- **Switch:** Intelligent LAN device; learns MAC addresses and forwards frames only to the specific destination port. Full-duplex, eliminates collisions, far faster than a hub.
- **Router:** Connects two or more separate networks (home LAN and ISP's WAN/Internet); inspects logical IP addresses, determines optimal path via routing tables, assigns local private IPs via DHCP.
- **Modem (Modulator-Demodulator):** Converts digital binary data into analog/optical/radio signals for ISP telephone, coaxial, or fiber lines — and demodulates incoming signals back to digital.
- **Gateway:** Entry/exit point between two networks using completely different architectures/protocols; translates data formats, protocols, security policies (e.g., corporate LAN to cloud/mainframe).

---

## 10. Wireless Networking

Transmits data through open air using electromagnetic radio waves instead of physical cables, anchored by **Wireless Access Points (WAPs)** that bridge wireless devices into a wired LAN.

### 10.1 Major Wireless Technologies

| Technology | Description |
|------------|-------------|
| **Wi-Fi (IEEE 802.11)** | Dominant WLAN technology; operates on 2.4 GHz, 5 GHz, 6 GHz bands (Wi-Fi 5, Wi-Fi 6/6E, Wi-Fi 7); connects devices over tens of meters |
| **Bluetooth (IEEE 802.15.1)** | Short-range (~10 m), low-power; for PANs — headphones, keyboards, smartwatches, file transfers |
| **Cellular (4G LTE / 5G)** | Long-range Wireless WAN; divides regions into "cells" served by base station towers; high-speed mobile internet across cities/highways |
| **NFC & RFID** | Ultra-short-range (<10 cm for NFC); contactless tap-to-pay cards, metro passes, inventory tracking |

### 10.2 Wireless Security & Trade-Offs

- **Security Protocols:** Radio signals travel openly, so wireless networks rely on **WPA2/WPA3** encryption to prevent eavesdropping and unauthorized access.
- **Advantages:** High device mobility, easy installation without running cables, effortless scalability for mobile guests.
- **Limitations:** Lower peak speeds and higher latency than wired Ethernet/fiber, susceptibility to wall attenuation and radio interference, greater exposure to interception if unencrypted.

---

## 11. The Internet

The **Internet** (Interconnected Network) is a massive, decentralized **WAN** linking millions of private, public, academic, business, and government networks worldwide via fiber-optic undersea cables, satellites, and wireless links.

- **Core Architecture (Client-Server & Packet Switching):** Your device (client) requests data from a remote computer (server); data is broken into packets, routed independently across multiple routers, reassembled at your screen.
- **No Central Owner:** No single government/company owns the Internet; global organizations like **ICANN** (manages domain names and IP allocation) and **IETF** (develops open protocols like TCP/IP, HTTP, DNS) maintain interoperability.

### 11.1 Internet Protocol (IP) Address

A unique logical numerical label assigned to every device connected to a network using the Internet Protocol. Serves two purposes:

1. **Host Identification:** Uniquely identifies the specific device on a network.
2. **Location Addressing:** Identifies which network the device belongs to so routers can forward packets to the exact destination.

### 11.2 IPv4 vs. IPv6

| Feature | IPv4 | IPv6 |
|---------|------|------|
| **Address Length** | 32 bits (4 bytes) | 128 bits (16 bytes) |
| **Format** | Dotted-decimal: four numbers (0–255) separated by dots | Hexadecimal: eight 16-bit groups separated by colons |
| **Example** | 192.168.1.1 | 2001:0db8:85a3:0000:0000:8a2e:0370:7334 |
| **Total Capacity** | ~4.3 billion (2³²) — exhausted globally | ~340 undecillion (2¹²⁸) — virtually unlimited |
| **Configuration** | Manual or DHCP | Auto-configuration (SLAAC) or DHCPv6 |
| **Built-in Security** | Optional IPsec | Built-in IPsec encryption and authentication |

### 11.3 Types of IP Addresses

**A. Public vs. Private**

- **Public IP:** Globally unique address assigned by your ISP to your router so your network can communicate across the public Internet.
- **Private IP:** Non-routable address used exclusively inside a local LAN (192.168.x.x, 10.x.x.x, 172.16.x.x–172.31.x.x). Multiple local devices share a single public IP via **NAT (Network Address Translation)**.

**B. Static vs. Dynamic**

- **Dynamic IP:** Temporarily leased by a DHCP server each time you connect; may change on reboot or lease expiration (standard for home broadband/smartphones).
- **Static IP:** Permanently configured address that never changes; essential for hosting websites, email servers, DNS servers, remote VPN gateways.

**C. IPv4 Address Classes (Classful Overview)**

| Class | Range | Use |
|-------|-------|-----|
| **Class A** | 1.0.0.0 – 126.255.255.255 | Huge networks (government/ISPs); 127.0.0.0/8 reserved for loopback (127.0.0.1 = localhost) |
| **Class B** | 128.0.0.0 – 191.255.255.255 | Medium-to-large organizations and universities |
| **Class C** | 192.0.0.0 – 223.255.255.255 | Small networks and home/office LANs |

---

## 12. Client-Server Architecture & Internet Protocols

### 12.1 Client-Server Architecture

A distributed computing model dividing tasks between service providers (**Servers**) and service requesters (**Clients**):

- **Client:** End-user device/application (web browser, mobile app) that initiates a request for data/service and displays the response.
- **Server:** Powerful, always-on remote computer (web server, database server, mail server) that listens for requests, processes them, and sends back data.
- **Request-Response Cycle:**
  1. Client opens a network connection and sends a formatted request (e.g., asking for a webpage).
  2. Server authenticates the request, fetches/computes data, returns a response.
  3. One server can serve thousands of concurrent clients simultaneously.

### 12.2 Transport Layer Protocols: TCP vs. UDP

Both use **port numbers** (Port 80 for HTTP, Port 53 for DNS) to deliver packets to the exact application running on a device.

| Feature | TCP | UDP |
|---------|-----|-----|
| **Connection Setup** | Connection-oriented (3-way handshake: SYN → SYN-ACK → ACK) | Connectionless (sends immediately) |
| **Reliability & Ordering** | Guaranteed delivery; packets arrive in exact order | Best-effort; packets may drop or arrive out of order |
| **Speed & Overhead** | Slower (20-byte header + acknowledgment traffic) | Faster (compact 8-byte header, no retransmissions) |
| **Common Use Cases** | Web browsing (HTTP/HTTPS), Email (SMTP), File Transfer (FTP) | Live video/audio streaming, Online gaming, DNS queries, VoIP |

### 12.3 Application Layer Protocols: HTTP & FTP

- **HTTP / HTTPS:** Foundational protocol of the World Wide Web; browsers (clients) request HTML pages, images, API data from web servers (default Port 80).
  - **Stateless:** Each request independent by default (cookies/sessions track login state).
  - **HTTPS (Port 443):** Secures HTTP using TLS/SSL encryption so passwords and payment details cannot be intercepted.
- **FTP:** Standard client-server protocol for uploading, downloading, managing files between a local computer and remote server (Port 21 for control commands, Port 20 for data transfer).
  - **Security Note:** Standard FTP sends credentials in plain text; modern systems use **SFTP** (SSH File Transfer Protocol) or **FTPS** for encrypted transfers.

### 12.4 DNS & URL

- **Domain Name System (DNS):** The "phonebook of the Internet" — automatically translates human-readable domain names (www.wikipedia.org) into machine-routable numeric IP addresses (198.35.26.96) so users don't memorize numbers.
- **Uniform Resource Locator (URL):** The complete, standardized web address specifying where a resource lives and how to retrieve it.

**Anatomy of a URL** — `https://example.com:443/courses/networking.html?topic=tcp#section2`

| Part | Example | Purpose |
|------|---------|---------|
| **Scheme / Protocol** | `https://` | Tells the browser which protocol to use (http, https, ftp) |
| **Domain Name / Host** | `example.com` | Human-friendly server address resolved via DNS |
| **Port** | `:443` | Optional network door number (omitted for defaults: 80 HTTP, 443 HTTPS) |
| **Path** | `/courses/networking.html` | Exact folder and file location on the web server |
| **Query String** | `?topic=tcp` | Key-value parameters passed to the server (search filters) |
| **Fragment / Anchor** | `#section2` | Jumps directly to a specific heading/section inside the loaded page |

---

*Notes compiled from the provided source material. Use the comparison tables for self-testing.*
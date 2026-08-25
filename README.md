# Computer Networking 

**How to use this file:** Read top to bottom once, then use the Rapid-Fire and Cheat Sheet sections for last-minute revision. Labels:
🟢 Beginner  🟡 Intermediate  🔴 Advanced  🔥 Frequently Asked  ⚠️ Interview Trap  ⭐ Must Know

---

## 1. What is a Computer Network? 🟢

**Simple explanation:** A group of interconnected devices (computers, servers, phones, routers) that can exchange data with each other.

**Why layered models exist:** Networking is broken into layers so each layer only worries about ONE job (e.g., routing vs reliable delivery vs raw bits) and layers can evolve independently — a change in Wi-Fi hardware (Physical layer) doesn't require rewriting how web browsers talk to servers (Application layer).

---

## 2. OSI Model vs TCP/IP Model 🟢🔥⭐

**OSI Model (7 layers) — conceptual/teaching model:**

| Layer | Name | Job | Example |
|---|---|---|---|
| 7 | Application | User-facing protocols | HTTP, FTP, SMTP |
| 6 | Presentation | Data formatting, encryption, compression | SSL/TLS, JPEG encoding |
| 5 | Session | Manages sessions/connections between apps | Session tokens, login sessions |
| 4 | Transport | Reliable/unreliable end-to-end delivery | TCP, UDP |
| 3 | Network | Routing between networks, logical addressing | IP, routers |
| 2 | Data Link | Node-to-node delivery on same network, physical addressing | Ethernet, MAC address, switches |
| 1 | Physical | Raw bits over a physical medium | Cables, radio signals, hubs |

**Mnemonic (top to bottom):** "**A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing"

**TCP/IP Model (4 layers) — what's actually implemented in real networks:**

| TCP/IP Layer | Roughly maps to OSI |
|---|---|
| Application | Application + Presentation + Session (layers 5–7) |
| Transport | Transport (layer 4) |
| Internet | Network (layer 3) |
| Network Access (Link) | Data Link + Physical (layers 1–2) |

**🔥 Interview Q&A**
- **Q: Why does the real internet use TCP/IP, not OSI?** A: TCP/IP was implemented first and became the practical standard; OSI is mainly used as a teaching/reference model to understand networking concepts in a structured, layered way.
- **Q: What layer does a router operate at?** A: Layer 3 (Network) — it makes decisions based on IP addresses.
- **Q: What layer does a switch operate at?** A: Layer 2 (Data Link) — it makes decisions based on MAC addresses.

---

## 3. IP Addressing 🟡🔥

**IPv4 address:** A 32-bit address, written as four decimal numbers (0–255) separated by dots, e.g., `192.168.1.10`.

**Public vs Private IP**

| Public IP | Private IP |
|---|---|
| Unique across the entire internet | Reusable within private/local networks (e.g., home Wi-Fi) |
| Assigned by ISPs | Common ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` |
| Directly reachable from the internet | Not directly reachable — needs NAT to reach the internet |

**NAT (Network Address Translation):** Lets multiple devices on a private network share ONE public IP address to access the internet — the router translates private IPs to the public IP (and back) for outgoing/incoming traffic.

**Subnetting (brief, conceptual level):** Dividing a larger network into smaller sub-networks using a **subnet mask** (e.g., `255.255.255.0` or `/24`), to organize traffic and improve security/efficiency. `/24` means the first 24 bits identify the network, leaving 8 bits (256 addresses, 254 usable) for hosts.

**IPv4 vs IPv6**

| IPv4 | IPv6 |
|---|---|
| 32-bit address (~4.3 billion addresses) | 128-bit address (practically unlimited) |
| Format: `192.168.1.1` | Format: `2001:0db8::1` (hex, colon-separated) |
| Running out of addresses (why NAT is widely used) | Designed to solve IPv4 exhaustion |

**🔥 Interview Q&A**
- **Q: Why do most home devices have a private IP like `192.168.x.x`?** A: To conserve scarce public IPv4 addresses — the router uses NAT so all home devices share one public IP for internet access.
- **Q: What does `/24` mean in `192.168.1.0/24`?** A: The first 24 bits (3 octets) define the network portion; the remaining 8 bits are available for host addresses within that network.

---

## 4. TCP vs UDP 🔥⭐

| TCP | UDP |
|---|---|
| **Connection-oriented** — handshake before data transfer | **Connectionless** — no handshake, just sends |
| **Reliable** — guarantees delivery, retransmits lost packets | **Unreliable** — no delivery guarantee |
| **Ordered** — packets arrive in the order sent | **Unordered** — packets may arrive out of order |
| Slower (overhead from reliability mechanisms) | Faster (minimal overhead) |
| Used for: web browsing (HTTP), email, file transfer | Used for: video streaming, online gaming, DNS, VoIP |

**Why UDP exists despite being "unreliable":** Some applications (live video, gaming) care more about **speed** than perfect delivery — a dropped video frame is less noticeable than the lag caused by TCP waiting to retransmit and re-order it.

**Three-Way Handshake (TCP connection setup)**
```text
Client                          Server
  │──────── SYN ────────────────→│   "I want to connect, my seq = x"
  │←─────── SYN-ACK ─────────────│   "OK, I acknowledge x+1, my seq = y"
  │──────── ACK ─────────────────→│   "Acknowledged, connection established"
```
**Why three steps, not two?** Both sides need to confirm they can both SEND and RECEIVE — a two-way handshake only confirms one direction works.

**Connection termination:** Uses a **four-way handshake** (FIN, ACK, FIN, ACK) since either side may still have data to finish sending when it wants to close its own end.

**🔥 Interview Q&A**
- **Q: Why is DNS typically UDP, not TCP?** A: DNS queries are small, and speed matters more than the (rare) cost of retrying a lost, connectionless query — though DNS does fall back to TCP for larger responses (e.g., zone transfers).
- **Q: What does "connection-oriented" actually guarantee?** A: An established, agreed-upon channel (via the handshake) that both ends track — enabling reliable, ordered delivery and flow control.

---

## 5. HTTP vs HTTPS 🟢🔥

| HTTP | HTTPS |
|---|---|
| Data sent in plain text | Data encrypted via TLS/SSL |
| Port 80 (default) | Port 443 (default) |
| Vulnerable to eavesdropping/tampering | Protects confidentiality and integrity of data in transit |

**How HTTPS encryption basically works (high level):** The client and server perform a **TLS handshake** — they agree on an encryption method and exchange keys (using asymmetric/public-key cryptography) to establish a shared secret key, which is then used for fast symmetric encryption of the actual data for the rest of the session.

**Common HTTP methods**

| Method | Purpose |
|---|---|
| `GET` | Retrieve data (should not change server state) |
| `POST` | Submit/create data |
| `PUT` | Update/replace a resource entirely |
| `PATCH` | Partially update a resource |
| `DELETE` | Remove a resource |

**Common HTTP status codes**

| Code range | Meaning |
|---|---|
| 2xx | Success (e.g., `200 OK`, `201 Created`) |
| 3xx | Redirection (e.g., `301 Moved Permanently`) |
| 4xx | Client error (e.g., `404 Not Found`, `401 Unauthorized`) |
| 5xx | Server error (e.g., `500 Internal Server Error`) |

**🔥 Interview Q&A**
- **Q: Is HTTPS just HTTP with encryption?** A: Essentially yes — same protocol semantics, but the connection is wrapped in TLS encryption before HTTP data is exchanged.
- **Q: Difference between `PUT` and `PATCH`?** A: `PUT` typically replaces the entire resource; `PATCH` applies a partial update, changing only specified fields.

---

## 6. DNS (Domain Name System) 🟡🔥

**What it does:** Translates human-readable domain names (`www.google.com`) into IP addresses (`142.250.x.x`) that computers actually use to route traffic — essentially "the phonebook of the internet."

**Simplified resolution flow:**
```text
Browser → checks local cache
        → OS resolver / ISP's DNS server
        → Root DNS server (points to .com servers)
        → TLD DNS server (points to google.com's servers)
        → Authoritative DNS server (returns the actual IP)
```

**Common DNS record types**

| Record | Purpose |
|---|---|
| `A` | Maps a domain to an IPv4 address |
| `AAAA` | Maps a domain to an IPv6 address |
| `CNAME` | Alias — maps a domain to another domain name |
| `MX` | Specifies the mail server for a domain |

**🔥 Interview Q&A**
- **Q: Why is DNS caching used?** A: To avoid repeating the full resolution chain for every request — drastically speeds up repeated lookups and reduces load on DNS servers.


---

## 7. Ports & Sockets 🟢🔥

**Port:** A numbered "door" (0–65535) on a device that identifies a specific service/application — an IP address gets you to the right device, a port gets you to the right application ON that device.

**Well-known ports**

| Port | Service |
|---|---|
| 20/21 | FTP |
| 22 | SSH |
| 25 | SMTP (email sending) |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL (common default) |

**Socket:** A combination of an IP address + port number, representing one endpoint of a network connection — e.g., `192.168.1.5:443`. A TCP connection is uniquely identified by a pair of sockets (source IP:port + destination IP:port).

**🔥 Interview Q&A**
- **Q: Can two different applications use the same port on the same machine?** A: Not for the same protocol simultaneously — the OS reserves a port for one listening application at a time (though a connection is really identified by the full 4-tuple: source IP/port + destination IP/port, so many *clients* can talk to the same server port concurrently).

---

## 8. Common Protocols 🟡

| Protocol | Purpose |
|---|---|
| **HTTP/HTTPS** | Web page transfer |
| **FTP** | File transfer between client and server |
| **SMTP** | Sending email |
| **POP3/IMAP** | Retrieving email (POP3 downloads and often deletes from server; IMAP syncs and keeps mail on server) |
| **DHCP** | Automatically assigns IP addresses to devices joining a network |
| **ARP** (Address Resolution Protocol) | Resolves an IP address to a MAC address on a local network |
| **SSH** | Secure remote login/command execution |

**🔥 Interview Q&A**
- **Q: What does DHCP do, step by step (brief)?** A: A device broadcasts a "discover" request, a DHCP server offers an available IP, the device requests it, and the server acknowledges — the device now has an IP, subnet mask, gateway, and DNS server info automatically.
- **Q: Why is ARP needed if we already have IP addresses?** A: IP addresses work at the Network layer (logical addressing), but delivering data on a physical local network (like Ethernet) requires the hardware MAC address — ARP bridges the two.

---

## 9. Networking Devices 🟢

| Device | Layer | Job |
|---|---|---|
| **Hub** | Physical (L1) | Broadcasts incoming data to ALL connected devices — no intelligence, causes collisions |
| **Switch** | Data Link (L2) | Forwards data only to the specific device (by MAC address) it's intended for — smarter, more efficient than a hub |
| **Router** | Network (L3) | Connects different networks, routes data based on IP address, typically connects your local network to the internet |
| **Firewall** | Varies (often L3/L4) | Filters traffic based on rules (IP, port, protocol) to block unauthorized access |

**🔥 Interview Q&A**
- **Q: Why is a switch better than a hub?** A: A hub sends every incoming packet to all ports (wasteful, causes collisions, less secure); a switch learns which MAC address is on which port and sends data only where it needs to go.
- **Q: What's the basic job of a firewall?** A: To inspect and filter incoming/outgoing traffic based on rules — blocking anything that doesn't match allowed IPs, ports, or protocols, to protect a network from unauthorized access.

---

## 10. INTERVIEW TRAPS YOU MUST KNOW ⚠️⭐

1. **Is a MAC address the same as an IP address?** No — MAC address is a hardware-assigned, physical-layer identifier (Layer 2), fixed to the network card. IP address is a logical, Layer-3 address that can change (e.g., different networks, DHCP reassignment).
2. **Does HTTPS mean a website is completely safe?** No — it only guarantees the DATA IN TRANSIT is encrypted; the website itself could still be malicious or have vulnerabilities.
3. **Is UDP "worse" than TCP?** No — it's a trade-off, not a strict downgrade. UDP is the RIGHT choice when speed matters more than guaranteed delivery (e.g., live video).
4. **Does a private IP address work on the public internet?** No — private IP ranges are not routable on the public internet; devices need NAT to translate to a public IP for internet access.
5. **Is DNS resolution part of the TCP handshake?** No — DNS resolution (finding the IP) happens BEFORE the TCP handshake (connecting to that IP) — they're separate steps.
6. **Does a switch replace the need for a router?** No — a switch only handles traffic within the SAME local network (by MAC address); a router is needed to route traffic BETWEEN different networks (e.g., local network → internet).

---

## 11. RAPID-FIRE ROUND (30) 🔥

1. **Q:** How many layers does the OSI model have? **A:** 7.
2. **Q:** How many layers does the TCP/IP model have? **A:** 4.
3. **Q:** What layer does a router operate at? **A:** Network (Layer 3).
4. **Q:** What layer does a switch operate at? **A:** Data Link (Layer 2).
5. **Q:** What protocol is connection-oriented and reliable? **A:** TCP.
6. **Q:** What protocol is connectionless and faster but unreliable? **A:** UDP.
7. **Q:** How many steps in the TCP connection handshake? **A:** Three (SYN, SYN-ACK, ACK).
8. **Q:** What port does HTTP use by default? **A:** 80.
9. **Q:** What port does HTTPS use by default? **A:** 443.
10. **Q:** What protocol encrypts HTTPS traffic? **A:** TLS/SSL.
11. **Q:** What system translates domain names to IP addresses? **A:** DNS.
12. **Q:** What protocol automatically assigns IP addresses on a network? **A:** DHCP.
13. **Q:** What protocol resolves an IP address to a MAC address? **A:** ARP.
14. **Q:** What identifies a specific application/service on a device? **A:** A port number.
15. **Q:** What's the combination of IP address + port called? **A:** A socket.
16. **Q:** What network device broadcasts to all ports, no intelligence? **A:** A hub.
17. **Q:** What network device forwards data by MAC address only to the intended port? **A:** A switch.
18. **Q:** What device connects different networks together? **A:** A router.
19. **Q:** What device filters traffic by rule (IP/port/protocol)? **A:** A firewall.
20. **Q:** What HTTP method retrieves data without changing server state? **A:** `GET`.
21. **Q:** What HTTP method fully replaces a resource? **A:** `PUT`.
22. **Q:** What HTTP status code range indicates client errors? **A:** 4xx.
23. **Q:** What HTTP status code range indicates server errors? **A:** 5xx.
24. **Q:** How many bits is an IPv4 address? **A:** 32.
25. **Q:** How many bits is an IPv6 address? **A:** 128.
26. **Q:** What allows multiple private-IP devices to share one public IP? **A:** NAT.
27. **Q:** What DNS record maps a domain to an IPv4 address? **A:** `A` record.
28. **Q:** What DNS record specifies a domain's mail server? **A:** `MX` record.
29. **Q:** What email protocol keeps mail synced on the server? **A:** IMAP.
30. **Q:** What protocol is commonly used for secure remote login? **A:** SSH.

---

## 12. MOCK INTERVIEW PRACTICE 🔥

*Try answering each yourself first — the answer key is at the end of this section.*

### Round 1 — Models & Addressing
```text
Q1.  What are the 7 layers of the OSI model, in order?
Q2.  Why does the real internet use TCP/IP rather than OSI?
Q3.  What layer does a router operate at? A switch?
Q4.  What's the difference between a public and a private IP address?
Q5.  What does NAT do, and why is it needed?
Q6.  What does the `/24` in `192.168.1.0/24` mean?
Q7.  How many bits is an IPv4 address? An IPv6 address?
Q8.  Why is IPv6 needed if we already have IPv4?
Q9.  What's the difference between a MAC address and an IP address?
Q10. What layer does a firewall typically operate at?
```

### Round 2 — Transport & Application Protocols
```text
Q11. What's the key difference between TCP and UDP?
Q12. Walk through the TCP three-way handshake.
Q13. Why does TCP need three steps instead of two?
Q14. Why would an application deliberately choose UDP over TCP?
Q15. What port does HTTP use by default? HTTPS?
Q16. What does TLS actually do in an HTTPS connection?
Q17. Difference between `PUT` and `PATCH`?
Q18. What does a 4xx HTTP status code range indicate? A 5xx?
Q19. What system translates domain names into IP addresses?
Q20. What's the difference between an `A` record and a `CNAME` record?
```

### Round 3 — Devices, Ports & Real-World Protocols
```text
Q21. What is a port, and how is it different from an IP address?
Q22. What is a socket?
Q23. Why is a switch considered "smarter" than a hub?
Q24. What does DHCP do, in a sentence?
Q25. What does ARP do, and why is it needed alongside IP?
Q26. Difference between POP3 and IMAP?
Q27. What protocol would you use for secure remote command-line access?
Q28. Does HTTPS guarantee a website is completely safe? Why/why not?
Q29. Can a private IP address be reached directly from the public internet?
Q30. Is DNS resolution part of the TCP handshake?
```

### 📋 ANSWER KEY

| # | Answer |
|---|---|
| 1 | Physical → Data Link → Network → Transport → Session → Presentation → Application — §2 |
| 2 | TCP/IP was implemented first and became the practical standard; OSI is mainly a teaching/reference model — §2 |
| 3 | Router = Network layer (L3); Switch = Data Link layer (L2) — §2, §9 |
| 4 | Public = unique, internet-routable; Private = reusable within local networks, not directly reachable from the internet — §3 |
| 5 | Lets multiple private-IP devices share one public IP for internet access, by translating addresses at the router — §3 |
| 6 | The first 24 bits (3 octets) define the network portion; remaining 8 bits are for host addresses — §3 |
| 7 | IPv4 = 32 bits; IPv6 = 128 bits — §3 |
| 8 | IPv4's ~4.3 billion addresses are running out; IPv6 provides a practically unlimited address space — §3 |
| 9 | MAC = fixed hardware address (Layer 2); IP = logical, changeable address (Layer 3) — §10 Trap #1 |
| 10 | Commonly around Layer 3/4, filtering by IP, port, and protocol — §9 |
| 11 | TCP = reliable, ordered, connection-oriented; UDP = unreliable, unordered, connectionless but faster — §4 |
| 12 | SYN (client → server) → SYN-ACK (server → client) → ACK (client → server) — §4 |
| 13 | Both sides must confirm they can both send AND receive; two steps only confirms one direction — §4 |
| 14 | When speed matters more than guaranteed delivery — e.g., live video/gaming, where a dropped packet is less costly than TCP's retransmission delay — §4 |
| 15 | HTTP = 80; HTTPS = 443 — §5 |
| 16 | Encrypts the connection — negotiates an encryption method and exchanges keys to establish a shared secret for the session — §5 |
| 17 | `PUT` replaces the entire resource; `PATCH` partially updates specific fields — §5 |
| 18 | 4xx = client error; 5xx = server error — §5 |
| 19 | DNS (Domain Name System) — §6 |
| 20 | `A` record maps a domain directly to an IPv4 address; `CNAME` maps a domain to ANOTHER domain name (an alias) — §6 |
| 21 | A port identifies a specific application/service on a device; an IP address identifies the device itself — §7 |
| 22 | A combination of IP address + port number, representing one endpoint of a connection — §7 |
| 23 | A switch forwards data only to the intended MAC address; a hub broadcasts to all connected devices — §9 |
| 24 | Automatically assigns IP addresses (and related config) to devices joining a network — §8 |
| 25 | Resolves an IP address to a MAC address for local delivery; needed because physical (Ethernet) delivery requires MAC addresses, not IPs — §8 |
| 26 | POP3 typically downloads and removes mail from the server; IMAP syncs and keeps mail on the server across devices — §8 |
| 27 | SSH — §8 |
| 28 | No — it only guarantees data in transit is encrypted; the site itself could still be malicious or vulnerable — §10 Trap #2 |
| 29 | No — private IP ranges aren't routable on the public internet; NAT is required — §10 Trap #4 |
| 30 | No — DNS resolution (finding the IP) happens BEFORE the TCP handshake (connecting to that IP) — §10 Trap #5 |

---

## 13. ONE-PAGE NETWORKING CHEAT SHEET ⭐

- **OSI (7):** Physical → Data Link → Network → Transport → Session → Presentation → Application.
- **TCP/IP (4):** Network Access → Internet → Transport → Application.
- **TCP** = reliable, ordered, connection-oriented (3-way handshake) — web, email, file transfer.
- **UDP** = fast, unreliable, connectionless — video streaming, gaming, DNS.
- **HTTP** = port 80, plaintext. **HTTPS** = port 443, TLS-encrypted.
- **DNS** = domain name → IP address ("phonebook of the internet").
- **Port** = identifies an app/service on a device. **Socket** = IP + port.
- **Hub** (broadcasts, L1) < **Switch** (MAC-based, L2) < **Router** (IP-based, connects networks, L3).
- **Public IP** = internet-routable, unique. **Private IP** = local-only, reused across networks, needs **NAT** to reach internet.
- **DHCP** = auto-assigns IPs. **ARP** = resolves IP → MAC address.
- IPv4 = 32-bit (~4.3B addresses, scarce). IPv6 = 128-bit (practically unlimited).

---

## 14. QUICK REVISION PLAN ⭐

**Pass 1 (1 hr):** Sections 1–2 — What is a network, OSI vs TCP/IP model, layer responsibilities.
**Pass 2 (1–2 hrs):** Sections 3–4 — IP addressing (public/private/NAT/subnetting), TCP vs UDP + handshake.
**Pass 3 (1 hr):** Sections 5–6 — HTTP/HTTPS, methods, status codes, DNS resolution flow.
**Pass 4 (1 hr):** Sections 7–9 — Ports/sockets, common protocols (DHCP, ARP, SMTP, SSH), networking devices.
**Final Pass (30–45 min):** Section 10 (Traps) + Section 11 (Rapid-Fire) + Section 12 (Mock Interview) + Section 13 (Cheat Sheet).

**Good luck with your Infosys interview!** 🚀

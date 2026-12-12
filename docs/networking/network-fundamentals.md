# Network Fundamentals: How a Website Request Reaches Its Destination

## Overview

These notes trace the path of a web request from a user's browser to a web server sitting on a completely different subnet, explaining what each protocol does along the way and why it matters. The aim is to understand the journey well enough to reason about where it can break, be misconfigured, or be intercepted; that understanding is the foundation under every other topic here.

This is the theory half of the networking topic. The hands-on companion, where this exact network is built, addressed, routed, and captured packet by packet, is the **routed-network lab** in `labs/networking/`.

By the end you should be able to:

- Trace how a packet crosses subnets to reach a remote host.
- Explain what ARP, DHCP, DNS, TCP and UDP do in that journey.
- Explain how switching and routing differ, and why the destination IP stays fixed while the MAC address changes at every hop.
- Explain why plain HTTP is readable in transit and what HTTPS changes.

---

## 1. Why networking matters in cybersecurity

Every attack, defense, and forensic investigation comes down to how data moves through a network. When a browser requests a page, dozens of protocols and devices cooperate to deliver it. If you understand each step, you can spot where something was manipulated, where a misconfiguration opened a hole, or where traffic was intercepted.

The question behind this entire lab is: **how does a website request reach its destination?** To answer it we need to understand addressing, routing, name resolution, and transport, all of which are covered below.

---

## 2. Two models for one conversation

Two hosts that have never met, built by different vendors and running different operating systems, still exchange a web page without a hitch. That works because both sides follow the same agreed structure instead of one large custom program. The structure is layering: the job of moving data is split into layers, each with one task and a fixed interface to the layer above and below it. A layer only needs to know how to talk to its neighbours, not how the whole stack works.

Layering buys three things:

- **Interoperability.** As long as a device honours the interface, its internals do not matter. A Linux server and a Windows laptop talk because both speak TCP over IP, whoever wrote the code.
- **Modularity.** One layer can change without disturbing the rest. Moving a laptop from Ethernet to Wi-Fi swaps layers 1 and 2 only; TCP and HTTP above never notice.
- **A troubleshooting map.** A fault lives at a layer. "I can ping the IP but the page will not load" points above the network layer; "no route to host" points at it. Naming the layer narrows the search.

Two models describe this stack. **OSI** is the seven-layer reference model from ISO, used mostly as shared vocabulary. **TCP/IP** is the four-layer model the internet actually runs on. They describe the same work at different resolutions: OSI splits it more finely, while TCP/IP groups it into the layers implementations really build.

## 2.1 The OSI model

OSI is the reference map. You rarely configure anything "at layer 5," but when someone calls ARP a layer-2 protocol or a firewall a layer-7 firewall, this is the scale they mean. Each layer is designed to hold a conversation with the matching layer on the other host, as if the two had a direct line; the layers underneath just carry it.

| Layer | Name | What it handles | Examples |
|-------|------|-----------------|----------|
| 7 | Application | Services the user interacts with | HTTP, DNS, SSH |
| 6 | Presentation | Data format, encoding, encryption | TLS, JPEG, ASCII |
| 5 | Session | Opening, maintaining and closing sessions | RPC, NetBIOS |
| 4 | Transport | End-to-end delivery, ports, reliability | TCP, UDP |
| 3 | Network | Logical addressing and routing between networks | IP, ICMP |
| 2 | Data link | Local delivery on one segment, framing, error detection | Ethernet, ARP |
| 1 | Physical | Raw bits over the medium | cables, Wi-Fi radio |

### 2.2 The TCP/IP layer model

The TCP/IP model splits network communication into four layers. Each layer wraps the data with its own header on the way down (encapsulation) and strips it off on the way up (decapsulation).

| Layer | Name | What it does | Protocols | When it breaks, ask... |
|-------|------|-------------|-----------|------------------------|
| 4 | Application | User-facing services (web pages, name resolution, file transfer) | HTTP, HTTPS, DNS, DHCP, SSH | Is the service responding? |
| 3 | Transport | End-to-end delivery, reliability, port-based multiplexing | TCP, UDP | Is the connection being established? Are segments arriving? |
| 2 | Internet | Logical addressing and routing between networks | IPv4, ICMP | Can the packet reach the destination IP? |
| 1 | Link | Physical addressing and local delivery on the same segment | Ethernet, ARP, Wi-Fi | Is the frame reaching the next device on the wire? |

### 2.3 How a message actually uses the layers

Nothing skips the stack. Every request, whether a web page, an email, or a single SSH key press, is handed down through the layers on the sender and back up through them on the receiver. Going down, each layer wraps the data in its own header (and sometimes a trailer): this is **encapsulation**. Going up, each layer reads and removes its own header: this is **decapsulation**. The unit of data takes a different name at each step, its **PDU** (protocol data unit), and each layer adds the addressing its job needs.

| TCP/IP layer | PDU | Header adds | Addressing used |
|--------------|-----|-------------|-----------------|
| Application | Data | the request itself (for example an HTTP GET) | hostname / URL |
| Transport | Segment (TCP) or Datagram (UDP) | source and destination ports, sequence numbers | port number |
| Internet | Packet | source and destination IP, TTL | IP address |
| Link | Frame | source and destination MAC, error check | MAC address |
| Physical | Bits | none | signal on the medium |

Follow one web request down the stack. The browser produces an HTTP GET (data). TCP wraps it with destination port 80 and a sequence number (segment). IP wraps that with the server's address (packet). Ethernet wraps that with the next hop's MAC and a checksum (frame). The network card puts it on the wire as bits. The server unwraps the same layers in reverse until its web service reads the original GET. In effect each layer on the server answers the matching layer on the client: its TCP acknowledges the client's TCP, its IP handles the client's IP, even though only layer 1 physically carries anything.

This is also why the destination IP stays fixed while the MAC changes at every hop (section 5). The sender sets the IP header once, but the frame around it is stripped and rebuilt by each router, which writes a new destination MAC for the next hop.

## 3. IPv4 addressing and subnets

An IPv4 address is a 32-bit number that identifies a host, written as four decimal octets such as `10.10.20.80`. On its own it is only half an address. A **subnet mask** splits it into a network part and a host part: hosts that share the same network part are on the same subnet and can reach each other directly; anything else has to go through a router.

A `/24` mask (`255.255.255.0`) is the common case in these labs:

- The first three octets identify the network.
- The last octet identifies the host.
- Each `/24` gives 254 usable addresses (`.1` to `.254`; `.0` is the network address and `.255` is broadcast).

### 3.1 Classes, and why they are history

IPv4 originally split the address space into fixed **classes** by first octet. The scheme is worth knowing because it is where default masks and the private ranges come from, and because older documentation still talks this way.

| Class | First octet | Default mask | Purpose |
|-------|-------------|--------------|---------|
| A | 1-126 | /8 | Very large networks |
| B | 128-191 | /16 | Medium networks |
| C | 192-223 | /24 | Small networks |
| D | 224-239 | n/a | Multicast |
| E | 240-255 | n/a | Reserved, experimental |

(`127.x.x.x` is reserved for loopback, which is why it is missing from class A.)

The fixed sizes wasted enormous blocks of addresses, so in 1993 classful allocation was replaced by **CIDR** (Classless Inter-Domain Routing). CIDR drops the link between the first octet and the mask: the mask can be any length, written as `/n`, and that is what decides where the network part ends. Treat classes as the origin story and CIDR with subnet masks as how addressing actually works today.

### 3.2 Public and private addresses

Most addresses are **public**, routable across the internet, and globally unique. Three ranges are set aside as **private** and are never routed on the public internet:

| Range | CIDR |
|-------|------|
| 10.0.0.0 - 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 - 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 - 192.168.255.255 | 192.168.0.0/16 |

Home and office networks use these internally, which is why `192.168.x.x` looks familiar. Because they cannot cross the internet on their own, they rely on NAT.

### 3.3 NAT (Network Address Translation)

NAT lets many private hosts share one public address. The gateway rewrites the private source address on outbound packets to its own public address, remembers the mapping, and reverses it when the reply comes back, so answers reach the right internal host. It is the reason a whole household of private addresses can browse through a single public IP.

NAT hides internal addressing from the outside, which has a side effect of obscuring the internal layout, but it is not a firewall and should not be relied on as one. It controls addressing, not what traffic is allowed.

---

## 4. MAC addresses and the local segment

Where an IP address is logical and can change, a **MAC address** is the hardware address burned into a network card. It is 48 bits, written as 12 hex digits such as `00:1A:2B:3C:4D:5E`. The first half identifies the vendor; the card holds the address in ROM and loads it into memory at boot.

MAC addresses matter only within one segment. On a LAN, devices exchange **frames** (the layer-2 unit), and the destination MAC is what picks out the receiving card. This is the division of labour to keep straight:

- The **destination IP** is the final target and stays the same for the whole journey.
- The **destination MAC** is only ever the next device on the wire, and it is rewritten at every router hop.

A MAC is meant to be unique per card, but it can be changed in software. That is why MAC-based access control is weak on its own: an attacker on the segment can read the frames going by and spoof an allowed address.

---

### 5. Switching and routing

Switches work at the data-link layer. A switch forwards frames within a single LAN by MAC address, learning which address sits behind which port and building a table from what it sees. Devices on the same switch and VLAN talk directly.

Routers work at the network layer and forward packets between different IP networks. When a host needs to reach another subnet, it sends the packet to its **default gateway**, the router's interface on the local subnet. The router reads the destination IP, consults its routing table, and sends the packet out the correct interface toward the next hop. This is the mechanism behind the IP-versus-MAC split in the previous section: routing decisions use the IP, while each individual hop is delivered by MAC.

## 6. The helper protocols: ARP, DHCP and DNS

Three protocols fill in the information a host needs before and during a request.

### 6.1 ARP (Address Resolution Protocol)

ARP maps an IPv4 address to a MAC address on the local network. Before sending a frame to another device on the same subnet, a host needs that device's MAC. If it is not cached, the host broadcasts a request ("Who has 10.10.10.1?") and the owner replies with its MAC.

ARP only reaches within a broadcast domain. When the destination is on another subnet, ARP resolves the MAC of the default gateway, not the final destination. There is no authentication in ARP, so a host on the segment can answer for an address that is not its own and quietly sit in the middle of a conversation (ARP spoofing).

### 6.2 DHCP (Dynamic Host Configuration Protocol)

DHCP hands out network settings automatically: an IP address, subnet mask, default gateway, DNS server, and a lease time. The exchange follows the DORA sequence:

1. **Discover** -- the client broadcasts, looking for DHCP servers.
2. **Offer** -- a server replies with an available address and settings.
3. **Request** -- the client broadcasts which offer it is taking.
4. **Acknowledge** -- the server confirms the lease.

It runs over UDP, server on port 67 and client on port 68. These labs assign addresses statically, but in production most hosts get their settings this way, and a rogue DHCP server that answers first can hand out a gateway or DNS server of the attacker's choosing.

### 6.3 DNS (Domain Name System)

DNS translates domain names (like `internalweb.com`) into IP addresses (like `10.10.20.80`). Without it, you would need to memorize IPs for every site.

When a host resolves a name:

1. It checks its local DNS cache.
2. If the name is not cached, it sends a query (typically UDP port 53) to its configured DNS server.
3. The DNS server looks up the record and replies with the IP.
4. The host caches the answer and connects using that IP.

A failed DNS lookup can look like a total outage even when the network and the server are perfectly healthy. That is why DNS is one of the first things to check when troubleshooting.

### 7 TCP, UDP and the three-way handshake

The transport layer has two protocols, and the choice between them is a trade between reliability and speed.

**TCP** is connection-oriented. Before any data moves, both sides agree to talk with a three-way handshake:

1. **SYN** -- the client asks to open a connection.
2. **SYN-ACK** -- the server acknowledges and sends its own request.
3. **ACK** -- the client acknowledges, and the connection is up.

![The TCP three-way handshake](images/three-way-handshake.svg)

After that, TCP gives ordered, error-checked delivery with flow control. HTTP (port 80) and HTTPS (port 443) both run on it.

**UDP** is connectionless. It sends datagrams with no handshake and no guarantee of delivery or order. That is the right trade for short exchanges and for live traffic such as online games or voice, where a late packet is worth less than a fast one and the application can absorb a little loss. DNS and DHCP use it for the same reason.

One caution: a port number names a service by convention, not by proof. Any program can listen on any port, so malware can bind to a well-known port to blend into normal traffic. The port is a hint, not an identification.

---

## 8. Common services and ports

| Service | Transport | Port | Notes |
|---------|-----------|------|-------|
| FTP | TCP | 20, 21 | File transfer; 21 control, 20 data. Plaintext. |
| SSH | TCP | 22 | Encrypted remote shell and file transfer. |
| Telnet | TCP | 23 | Remote shell, plaintext. Replaced by SSH. |
| SMTP | TCP | 25 | Sending mail. |
| DNS | UDP/TCP | 53 | Name resolution. |
| TFTP | UDP | 69 | Minimal file transfer, no authentication. |
| HTTP | TCP | 80 | Web, plaintext. |
| POP3 | TCP | 110 | Retrieving mail. |
| IMAP | TCP | 143 | Retrieving mail, server-side folders. |
| HTTPS | TCP | 443 | Web over TLS. |
| SMB | TCP | 445 | Windows file and printer sharing (legacy NetBIOS on 139). |
| SNMP | UDP | 161, 162 | Device monitoring (161) and traps (162). |
| RDP | TCP | 3389 | Remote desktop. |

Several of these (Telnet, FTP, HTTP, TFTP, older SNMP) carry everything in the clear, so anyone on the path can read it. Their encrypted replacements (SSH, SFTP, HTTPS) exist for exactly that reason, which is the problem the lab demonstrates on a live capture.

## Wrapping up

A web request is a chain. Addressing (IPv4 and subnets) says who is who. ARP and Ethernet handle local delivery on a segment. Routing moves the packet between networks, the destination IP fixed while the next-hop MAC changes at every router. DNS turns a name into an address. TCP sets up a reliable channel, and the application protocol (HTTP) rides on top of it.

Every link in that chain is also a place where something can fail or be attacked: a wrong gateway, a poisoned ARP cache, a rogue DHCP server, a hijacked DNS answer, or plaintext HTTP read off the wire. Knowing which step is responsible for what is the starting point for both troubleshooting and security analysis, and the reason this is the first topic in the collection.

The **routed-network lab** (`labs/networking/`) turns all of this into something you can build and watch: a multi-subnet network wired from scratch, routed end to end, resolving names over DNS, and then captured in Wireshark to see exactly why plain HTTP is a problem and what HTTPS hides.

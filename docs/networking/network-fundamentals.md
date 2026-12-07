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

## 2. Concepts and protocols

### 2.1 The TCP/IP layer model

The TCP/IP model splits network communication into four layers. Each one has a specific job, and each one points to a different troubleshooting question when things go wrong.

| Layer | Name | What it does | Protocols | When it breaks, ask... |
|-------|------|-------------|-----------|------------------------|
| 4 | Application | User-facing services (web pages, name resolution, file transfer) | HTTP, HTTPS, DNS, DHCP, SSH | Is the service responding? |
| 3 | Transport | End-to-end delivery, reliability, port-based multiplexing | TCP, UDP | Is the connection being established? Are segments arriving? |
| 2 | Internet | Logical addressing and routing between networks | IPv4, ICMP | Can the packet reach the destination IP? |
| 1 | Link | Physical addressing and local delivery on the same segment | Ethernet, ARP, Wi-Fi | Is the frame reaching the next device on the wire? |

When your browser requests `http://internalweb.com`, the data passes down through these layers on the sending host, crosses the network, and passes back up through them on the server. Each layer wraps the data with its own header (encapsulation); each receiving layer strips that header off (decapsulation).

### 2.2 Switching and routing

Switches operate at the Link layer. A switch forwards Ethernet frames within a single LAN based on MAC addresses. It learns which MAC is reachable through which port and builds a MAC address table for forwarding decisions. Devices on the same switch (and same VLAN) talk to each other directly.

Routers operate at the Internet layer. A router forwards packets between different IP networks. When a host needs to reach a device on another subnet, it sends the packet to its default gateway, which is the router's interface on that subnet. The router checks the destination IP, looks at its routing table, and sends the packet out the right interface.

One thing worth remembering: the destination IP stays the same throughout the packet's entire journey, but the MAC address changes at every hop. The next-hop MAC gets the frame to the next router; the destination IP tells each router where the packet ultimately needs to go. Different jobs.

### 2.3 IPv4 addressing and subnets

An IPv4 address is a 32-bit number that identifies a host. Combined with a subnet mask, it splits into a network portion and a host portion.

Every subnet in this lab uses a `/24` mask (`255.255.255.0`):

- The first three octets identify the network.
- The last octet identifies the host.
- Each `/24` gives 254 usable addresses (`.1` through `.254`; `.0` is the network address, `.255` is broadcast).

### 2.4 ARP (Address Resolution Protocol)

ARP maps an IPv4 address to a MAC address on the local network. Before a host can send a frame to another device on the same subnet, it needs the destination's MAC. If it is not cached, the host broadcasts an ARP request ("Who has 10.10.10.1? Tell 10.10.10.100") and the target replies with its MAC.

ARP only works within a broadcast domain. When the destination is on a different subnet, ARP resolves the MAC of the default gateway, not the final destination.

### 2.5 DHCP (Dynamic Host Configuration Protocol)

DHCP hands out network settings automatically. A DHCP server provides an IP address, subnet mask, default gateway, DNS server address, and a lease duration.

The DHCPv4 exchange follows the DORA sequence:

1. **Discover** -- the client broadcasts looking for DHCP servers.
2. **Offer** -- a server responds with an available address and settings.
3. **Request** -- the client broadcasts which offer it accepted.
4. **Acknowledge** -- the server confirms the lease.

DHCP uses UDP port 67 (server) and 68 (client). In this lab we assign everything statically, but DHCP matters because in production most hosts get their settings this way, and a rogue DHCP server is a real attack vector.

### 2.6 DNS (Domain Name System)

DNS translates domain names (like `internalweb.com`) into IP addresses (like `10.10.20.80`). Without it, you would need to memorize IPs for every site.

When a host resolves a name:

1. It checks its local DNS cache.
2. If the name is not cached, it sends a query (typically UDP port 53) to its configured DNS server.
3. The DNS server looks up the record and replies with the IP.
4. The host caches the answer and connects using that IP.

A failed DNS lookup can look like a total outage even when the network and the server are perfectly healthy. That is why DNS is one of the first things to check when troubleshooting.

### 2.7 TCP and UDP

TCP is connection-oriented. Before any data moves, TCP runs a three-way handshake:

1. **SYN** -- the client sends a synchronization request.
2. **SYN-ACK** -- the server acknowledges and sends its own sync.
3. **ACK** -- the client acknowledges. The connection is up.

TCP gives reliable, ordered delivery with error checking and flow control. HTTP (port 80) and HTTPS (port 443) both run over TCP.

UDP is connectionless. It fires datagrams without setting up a connection first, with no guarantee of delivery or ordering. DNS (port 53) and DHCP (ports 67/68) typically use UDP because these are short exchanges where speed matters more than guaranteed delivery.

One thing to keep in mind: a port number identifies a service on a host, but it does not prove what application is actually using that port. Any program can listen on any port. In security, this matters because malware can bind to well-known ports to blend in with normal traffic.

### 2.8 Common services and ports

| Service | Protocol and port |
|---------|-------------------|
| DNS | UDP/TCP 53 |
| DHCP | UDP 67 (server), UDP 68 (client) |
| HTTP | TCP 80 |
| HTTPS | TCP/UDP 443 |
| SSH | TCP 22 |
| RDP | TCP/UDP 3389 |

---

## Wrapping up

A web request is a chain. Addressing (IPv4 and subnets) says who is who. ARP and Ethernet handle local delivery on a segment. Routing moves the packet between networks, the destination IP fixed while the next-hop MAC changes at every router. DNS turns a name into an address. TCP sets up a reliable channel, and the application protocol (HTTP) rides on top of it.

Every link in that chain is also a place where something can fail or be attacked: a wrong gateway, a poisoned ARP cache, a rogue DHCP server, a hijacked DNS answer, or plaintext HTTP read off the wire. Knowing which step is responsible for what is the starting point for both troubleshooting and security analysis, and the reason this is the first topic in the collection.

The **routed-network lab** (`labs/networking/`) turns all of this into something you can build and watch: a multi-subnet network wired from scratch, routed end to end, resolving names over DNS, and then captured in Wireshark to see exactly why plain HTTP is a problem and what HTTPS hides.

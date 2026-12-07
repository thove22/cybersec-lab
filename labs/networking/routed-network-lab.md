# Lab: Building and Capturing a Routed Multi-Subnet Network

## Overview

This lab builds, from scratch in Cisco Packet Tracer, the full journey a web request takes across a routed network, then captures that traffic to show why plain HTTP is unsafe. It is the hands-on companion to the network-fundamentals notes in `docs/networking/`; if the terms below (subnets, gateways, ARP, DNS, static routes) are unfamiliar, read those first.

You will wire three internal subnets to a central router, add a second router for an "external" network, configure IP addressing, enable inter-subnet and external routing with static routes, stand up DNS and HTTP, open the site by name from a browser, and finally intercept the traffic both in Packet Tracer's Simulation Mode and, for real packets, in Wireshark.

What you need:

- Cisco Packet Tracer (any recent version).
- Optionally, a Linux host with Wireshark and `curl` for the real-traffic capture in the final section.

By the end you will have a working routed network and a concrete, side-by-side demonstration of the difference between HTTP and HTTPS on the wire.

---

## 1. Lab topology

### 1.1 Network diagram

![Network Topology](images/topology.png)

The network has three internal subnets (Users, Servers, Guests), each on its own switch and connected to the central router, Router1. A second router, Internet-GW, connects Router1 to an external network where ExternalServer sits, simulating a host outside the organization.

### 1.2 Addressing table

**Internal subnets:**

| Zone | Subnet | Mask | Default gateway |
|------|--------|------|-----------------|
| Users | 10.10.10.0/24 | 255.255.255.0 | 10.10.10.1 |
| Servers | 10.10.20.0/24 | 255.255.255.0 | 10.10.20.1 |
| Guests | 10.10.30.0/24 | 255.255.255.0 | 10.10.30.1 |

**Router-to-router link:**

| Link | Subnet | Mask |
|------|--------|------|
| Router1 -- Internet-GW | 192.168.1.0/30 | 255.255.255.252 |

**External network:**

| Zone | Subnet | Mask | Default gateway |
|------|--------|------|-----------------|
| External | 203.0.113.0/24 | 255.255.255.0 | 203.0.113.1 |

**Device addressing:**

| Device | Interface | IP address | Network | Role |
|--------|-----------|------------|---------|------|
| PC0 | Fa0 | 10.10.10.100 | Users | End user workstation |
| PC1 | Fa0 | 10.10.10.101 | Users | End user workstation |
| Server1 (DNS) | Fa0 | 10.10.20.100 | Servers | DNS server |
| Server0 (WEB) | Fa0 | 10.10.20.80 | Servers | Web server (internalweb.com) |
| Laptop0 | Fa0 | 10.10.30.100 | Guests | Guest device |
| Router1 | Gig0/0 | 10.10.10.1 | Users | Gateway for Users |
| Router1 | Gig0/1 | 10.10.20.1 | Servers | Gateway for Servers |
| Router1 | Gig0/2 | 10.10.30.1 | Guests | Gateway for Guests |
| Router1 | Gig0/3 | 192.168.1.1 | Point-to-point | Link to Internet-GW |
| Internet-GW | Gig0/0 | 192.168.1.2 | Point-to-point | Link to Router1 |
| Internet-GW | Gig0/1 | 203.0.113.1 | External | Gateway for ExternalServer |
| ExternalServer | Fa0 | 203.0.113.10 | External | External host |

---

## 2. Lab walkthrough

### Phase 1 -- Building the topology

Open Packet Tracer and place these devices on the workspace:

1. One Router-PT-Empty (this will become Router1). We use the empty version because we need to add network cards manually.
2. Three 2960-24TT switches. Rename them to Users, Servers, and Guests so the topology is easy to read.
3. Two PCs (PC0 and PC1) in the Users zone.
4. Two servers in the Servers zone: Server1 for DNS, Server0 for the web server.
5. One laptop (Laptop0) in the Guests zone.

Connect each group of end devices to its switch with copper straight-through cables, and connect each switch to Router1 with straight-through cables as well.

### Phase 2 -- Adding network interfaces to Router1

The Router-PT-Empty ships with zero network interfaces. You have to install them yourself.

1. Click Router1 to open its config panel.
2. Power the router OFF (click the power switch). You cannot add modules while it is running.
3. In the physical view, find the empty module slots.
4. Drag 1CGE (1-port Gigabit Ethernet) modules into the slots. You need at least four: three for the internal subnets and one for the link to Internet-GW.
5. Power the router back ON.

Router1 now has the physical ports to connect to all three subnets plus the uplink.

![Router module installation](images/router-modules.png)

### Phase 3 -- IP addressing on end devices

For each device, go to Desktop > IP Configuration and fill in the static settings.

PC0 (Users):
```
IP Address:       10.10.10.100
Subnet Mask:      255.255.255.0
Default Gateway:  10.10.10.1
DNS Server:       10.10.20.100
```

PC1 (Users):
```
IP Address:       10.10.10.101
Subnet Mask:      255.255.255.0
Default Gateway:  10.10.10.1
DNS Server:       10.10.20.100
```

Server1 / DNS (Servers):
```
IP Address:       10.10.20.100
Subnet Mask:      255.255.255.0
Default Gateway:  10.10.20.1
DNS Server:       10.10.20.100
```

Server0 / WEB (Servers):
```
IP Address:       10.10.20.80
Subnet Mask:      255.255.255.0
Default Gateway:  10.10.20.1
DNS Server:       10.10.20.100
```

Laptop0 (Guests):
```
IP Address:       10.10.30.100
Subnet Mask:      255.255.255.0
Default Gateway:  10.10.30.1
DNS Server:       10.10.20.100
```

Two things people often miss here:

The DNS server (Server1) needs its own DNS address set to `10.10.20.100`, pointing to itself. This feels redundant, but the operating system does not automatically know that it is running a DNS service. Without this entry, Server1 cannot resolve domain names for its own processes.

Every host needs a default gateway. Without one, the host can only talk to devices on its own subnet. Traffic headed anywhere else has no exit path.

### Phase 4 -- Same-network connectivity test

Before touching the router config, confirm that devices on the same subnet can reach each other. This validates the switch, the cables, and the IP settings.

From PC0, open the command prompt (Desktop > Command Prompt):

```
C:\> ping 10.10.10.101
```

You should get replies. If not, check that both PCs connect to the same switch, that the IPs are on the same subnet, and that the cable indicators are green on both ends.

Do the same between the servers. From Server1:

```
C:\> ping 10.10.20.80
```

Cross-subnet pings (like PC0 to Server1) will fail at this point because Router1 is not configured yet. That is expected.

### Phase 5 -- Router1 configuration

This is where inter-subnet communication gets enabled. We assign an IP to each of Router1's interfaces and bring them up.

Open Router1's CLI tab:

```
Router> enable
Router# configure terminal
```

Users interface (toward the 10.10.10.0/24 switch):

```
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip address 10.10.10.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
```

Servers interface (toward the 10.10.20.0/24 switch):

```
Router(config)# interface GigabitEthernet0/1
Router(config-if)# ip address 10.10.20.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
```

Guests interface (toward the 10.10.30.0/24 switch):

```
Router(config)# interface GigabitEthernet0/2
Router(config-if)# ip address 10.10.30.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
```

```
Router(config)# exit
Router# write memory
```

`no shutdown` is easy to forget. Router interfaces are administratively down by default (unlike switch ports), so without this command the interface stays off even after you assign an IP.

`write memory` saves the running config to NVRAM. Without it, everything disappears on a reboot.

Verify:

```
Router# show ip interface brief
```

All three interfaces should show their assigned IPs with status `up` and protocol `up`.

### Phase 6 -- Cross-network connectivity test

With Router1 configured, devices on different subnets can now reach each other through the router.

From PC0 (10.10.10.100):

```
C:\> ping 10.10.20.100
C:\> ping 10.10.20.80
C:\> ping 10.10.30.100
```

All should succeed. If the first ping in a sequence shows one timeout followed by replies, that is normal. The first packet triggers an ARP request to resolve the gateway's MAC, and the ICMP echo times out while ARP completes.

From Laptop0 (10.10.30.100):

```
C:\> ping 10.10.10.100
C:\> ping 10.10.20.80
```

### Phase 7 -- DNS server configuration

Now that the network is connected, we set up DNS so hosts can resolve `internalweb.com` to the web server's IP.

1. Click Server1 (DNS).
2. Go to Services > DNS.
3. Turn the DNS service ON.
4. Add a record:
   - Name: `internalweb.com`
   - Type: A Record
   - Address: `10.10.20.80`
5. Click Add.

![DNS server configuration](images/dns-config.png)

This record tells the DNS server: when someone asks for `internalweb.com`, answer with `10.10.20.80`.

Test it from PC0:

```
C:\> nslookup internalweb.com
```

The response should come back with `10.10.20.80`.

### Phase 8 -- Web server configuration

1. Click Server0 (WEB).
2. Go to Services > HTTP.
3. Make sure HTTP is ON.
4. Edit the `index.html` file:

```html
<html>
<center><font size='+2' color='blue'>Cisco Packet Tracer</font></center>
<hr>
Welcome to Cisco Packet Tracer. Opening doors to new opportunities. Mind Wide Open.
<p>Quick Links:
<br><a href='helloworld.html'>A small page</a>
<br><a href='copyrights.html'>Copyrights</a>
<br><a href='image.html'>Image page</a>
<h1>HELLO WORLD </h1>
<br><a href='cscoptlogo177x111.jpg'>Image</a>
</html>
```

The `<h1>HELLO WORLD</h1>` is our addition, so we can immediately tell this is our custom page when it loads.

![Web server HTML configuration](images/web-server-html.png)

### Phase 9 -- Accessing the website by domain name

This test validates the entire chain: IP addressing, routing, DNS resolution, and HTTP.

1. Click PC0.
2. Open Desktop > Web Browser.
3. Type `http://internalweb.com` in the URL bar.
4. Click Go.

![Successful web page load](images/browser-result.png)

If the page shows "HELLO WORLD" along with the Packet Tracer welcome text, everything is working.

Here is what happened behind the scenes:

1. PC0 needs to find the IP for `internalweb.com`. It sends a DNS query (UDP port 53) to `10.10.20.100`.
2. Since the DNS server is on a different subnet, the query goes to the default gateway at `10.10.10.1` (Router1).
3. Router1 checks its routing table and forwards the packet out the Servers interface to the DNS server.
4. The DNS server finds the A record for `internalweb.com` pointing to `10.10.20.80` and sends the answer back.
5. PC0 now knows the IP. It starts a TCP three-way handshake (SYN, SYN-ACK, ACK) with the web server on port 80.
6. Once the TCP connection is up, PC0 sends an HTTP GET for `/index.html`.
7. The web server replies with the HTML.
8. The browser renders the page.

A failure at any of these steps (wrong gateway, DNS misconfiguration, HTTP service turned off, interface down) breaks the chain. Knowing which step failed is the starting point for both troubleshooting and security analysis.

### Phase 10 -- Inter-router link and static routing

Up to this point all communication happens within the internal network. Now we connect Router1 to Internet-GW so that internal hosts can reach ExternalServer on the `203.0.113.0/24` network.

**Prepare Internet-GW:**

Internet-GW is also a Router-PT-Empty, so it needs network cards. Power it off, add at least two 1CGE modules (one for the link to Router1, one for the connection to ExternalServer), and power it back on.

Connect Router1's Gig0/3 to Internet-GW's Gig0/0 with a copper cross-over cable (router-to-router). Connect Internet-GW's Gig0/1 to ExternalServer with a copper straight-through cable.

**Configure Internet-GW's interfaces:**

```
Router> enable
Router# configure terminal
```

Interface facing Router1:

```
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip address 192.168.1.2 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit
```

Interface facing ExternalServer:

```
Router(config)# interface GigabitEthernet0/1
Router(config-if)# ip address 203.0.113.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
```

**Configure Router1's uplink interface:**

On Router1's CLI:

```
Router# configure terminal
Router(config)# interface GigabitEthernet0/3
Router(config-if)# ip address 192.168.1.1 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit
```

At this point the two routers can ping each other across the `192.168.1.0/30` link, but neither one knows how to reach the networks on the other side. That is what static routes fix.

**Static routes on Router1:**

Router1 already knows the three internal subnets (they are directly connected), but it has no idea that `203.0.113.0/24` exists. We tell it: to reach that network, forward packets to Internet-GW.

```
Router(config)# ip route 203.0.113.0 255.255.255.0 192.168.1.2
Router(config)# exit
Router# write memory
```

**Static routes on Internet-GW:**

Internet-GW knows its directly connected networks (`192.168.1.0/30` and `203.0.113.0/24`), but it has no path back to the three internal subnets. We add one route per subnet:

```
Router(config)# ip route 10.10.10.0 255.255.255.0 192.168.1.1
Router(config)# ip route 10.10.20.0 255.255.255.0 192.168.1.1
Router(config)# ip route 10.10.30.0 255.255.255.0 192.168.1.1
Router(config)# exit
Router# write memory
```

Without these return routes, packets from internal hosts would reach ExternalServer through Router1 and Internet-GW, but the replies would have no way back.

**Configure ExternalServer:**

On ExternalServer, set the static IP:

```
IP Address:       203.0.113.10
Subnet Mask:      255.255.255.0
Default Gateway:  203.0.113.1
DNS Server:       10.10.20.100
```

**Why /30 for the router link?**

The link between Router1 and Internet-GW is a point-to-point connection with only two devices. A `/30` mask (`255.255.255.252`) gives exactly two usable addresses, which is the standard practice for router-to-router links. No reason to waste a /24 (254 addresses) on a cable with two endpoints.

### Phase 11 -- External connectivity test

Time to verify that internal hosts can reach ExternalServer and that ExternalServer can reach back into the internal network.

From PC0, ping ExternalServer:

```
C:\> ping 203.0.113.10
```

![PC0 pinging ExternalServer](images/pc0-ping-external.png)

The first couple of pings may time out (ARP resolution across multiple hops takes a moment), but the rest should come back fine. The `TTL=126` in the replies confirms the packet crossed two routers: the default TTL starts at 128, and each router hop decrements it by 1.

From ExternalServer, test connectivity back to the internal web server by pinging its domain name:

```
C:\> ping internalweb.com
```

![ExternalServer pinging internalweb.com](images/external-ping-web.png)

This test is interesting because it validates two things at once: DNS resolution (ExternalServer's DNS is set to `10.10.20.100`, which is two hops away) and routing back into the internal network. The ping resolves to `10.10.20.80` and the replies come back, confirming that the static routes work in both directions.

---

## 3. Troubleshooting checklist

If something fails, work through these checks in order. If a lower-level check fails, everything above it will fail too.

| Check | Command / action | What it confirms |
|-------|-----------------|------------------|
| Interface status | `show ip interface brief` on both routers | Interfaces are up/up |
| Local connectivity | Ping between hosts on the same subnet | Switch and addressing are correct |
| Gateway reachability | `ping 10.10.10.1` from PC0 | Host can reach its gateway |
| Cross-subnet (internal) | `ping 10.10.20.80` from PC0 | Router1 is forwarding between subnets |
| Router-to-router link | `ping 192.168.1.2` from Router1 | The inter-router link is up |
| External reachability | `ping 203.0.113.10` from PC0 | Static route on Router1 works |
| Return path | `ping 10.10.10.100` from ExternalServer | Static routes on Internet-GW work |
| DNS resolution | `nslookup internalweb.com` from PC0 | DNS service is running and the record exists |
| HTTP (by IP) | Browse to `http://10.10.20.80` | Web server is serving pages (bypasses DNS) |
| HTTP (by name) | Browse to `http://internalweb.com` | Full chain works end to end |

---


## 4. Why HTTP is a problem: packet interception
 
Everything up to this point works over HTTP, which means every request and response travels in plaintext. Anyone positioned on the same network segment can read it. This phase demonstrates the problem two ways: inside Packet Tracer using Simulation Mode, and on a real machine using Wireshark.
 
### 4.1 What "plaintext" actually means
 
When PC0 browses `http://internalweb.com`, the HTTP GET request, the server's response, and any form data the user submits all travel as readable text inside TCP segments. There is no encryption. A switch forwards frames only to the correct port, which limits casual eavesdropping on a switched network, but an attacker with access to the wire, a span/mirror port, ARP poisoning, or a position on the same wifi segment can capture and read everything.
 
HTTPS wraps that same HTTP conversation inside a TLS tunnel. The TCP segments still cross the network, but their payload is encrypted. An interceptor sees the TLS handshake and ciphertext, nothing more.

### 4.2 Inspecting HTTP packets in Packet Tracer (Simulation Mode)
 
Packet Tracer has a built-in packet inspector. It does not use Wireshark; instead, it pauses the network and lets you step through each packet one at a time.
 
1. At the bottom-right of the Packet Tracer window, click the **Simulation** tab (the stopwatch icon) to switch from Realtime mode.
2. In the Event List Filters, make sure HTTP is checked (click Edit Filters > IPv4 > HTTP if it is not visible).
3. On PC0, open Desktop > Web Browser and type `http://internalweb.com`. Click Go.
4. Back in the Simulation panel, click **Capture / Forward** to step through each event. You will see DNS packets first (the name resolution), then TCP handshake packets (SYN, SYN-ACK, ACK), then the HTTP packets.
5. Click on any HTTP packet in the event list. A window opens showing the packet at each OSI layer.
6. Expand the Layer 7 (Application) section. The HTTP GET request and the server's HTML response are fully readable.

This is the equivalent of what an attacker sees when intercepting HTTP traffic: the full URL, headers, and body content, all in the clear.

### 4.3 Intercepting real HTTP traffic with Wireshark
 
Packet Tracer's virtual network is self-contained. Its packets never touch your host machine's network interfaces, so Wireshark on your computer cannot see them. To demonstrate interception with Wireshark, we use real HTTP traffic against a public test endpoint.
 
**Setup:**
 
Wireshark needs permission to capture on your network interfaces. On Arch Linux (and most distributions), add your user to the `wireshark` group and log out/in:
 
```bash
sudo usermod -aG wireshark $(whoami)
```
 
After logging back in, open Wireshark. You should see your real network interfaces listed (names like `enp3s0`, `wlp2s0`, or similar). Select the one you are using for internet access and start a capture.
 
**Sending a plaintext HTTP POST:**
 
Open a terminal and send a POST request over plain HTTP:
 
```bash
curl --http1.1 http://httpbin.org/post -X POST -d "username=testuser&password=FAKE-DEMO-123"
```
 
`curl` is a real HTTP client, not a simulation. It sends genuine TCP packets through your network stack, the same packets a browser would send. The `--http1.1` flag forces HTTP/1.1, which is plaintext and easy to read in Wireshark (HTTP/2 uses binary framing and is harder to inspect even before encryption).
 
`httpbin.org` is a public test service that accepts requests and echoes them back. The `/post` endpoint mirrors whatever data you send so you can verify what the server received.
 
**Reading the captured POST in Wireshark:**
 
In Wireshark's display filter bar, type:
 
```
http.request.method == "POST"
```
 
![Wireshark capturing the HTTP POST request](images/wireshark-http-post.png)
 
You should see your POST request. Click on it, then right-click and select **Follow > TCP Stream**. The stream window shows the entire HTTP conversation in readable text:
 
![TCP stream showing plaintext credentials](images/wireshark-http-stream.png)
 
Everything is exposed: the request method, the host, the headers, and the POST body with `username=testuser&password=FAKE-DEMO-123` in full cleartext. On a shared or compromised network, anyone capturing packets would see these credentials.
 
**Sending the same request over HTTPS:**
 
Now send the same data over HTTPS:
 
```bash
curl --http1.1 https://httpbin.org/post -X POST -d "username=testuser&password=FAKE-DEMO-123"
```
 
In Wireshark, change the display filter to:
 
```
tls
```
 
Note: the filter `tls.request.method == "POST"` does not exist and Wireshark will reject it (the filter bar turns red). TLS is an encryption layer, not an application protocol. It has no concept of request methods. It just wraps everything in ciphertext. The `tls` filter shows TLS handshake and encrypted data packets.
 
![Wireshark showing TLS encrypted traffic](images/wireshark-tls.png)
 
You will see the TLS handshake (ClientHello, ServerHello, certificate exchange) and then Application Data packets. Follow the TCP stream for these packets and you get unreadable ciphertext. The username and password are in there somewhere, but they are encrypted. No amount of filtering will extract them.
 
### 4.4 The real-world scenario
 
The comparison above is exactly what makes open wifi networks dangerous. The attack is called **passive sniffing**: an attacker on the same network puts their adapter into promiscuous mode (capturing all traffic on the segment, not just packets addressed to their MAC), opens Wireshark, and filters for HTTP. Every plaintext request from anyone on that network is readable, including login forms, session cookies, and personal data.
 
A more aggressive variant is the **evil twin** attack: the attacker creates a wifi hotspot with the same name as a legitimate one, often with a stronger signal. People connect to it by mistake, and all their traffic routes through the attacker's machine.
 
HTTPS does not hide *that* a connection happened (the attacker can still see you connected to `httpbin.org`), but it makes the content unreadable. That is why browsers now warn you when a site uses plain HTTP, and why every login page, payment form, and API endpoint should use HTTPS.

---

## Conclusion

Starting from empty routers, this lab produced a working multi-subnet network: addressing on every host, three internal subnets routed through a central router, a second router and static routes reaching an external network in both directions, DNS resolving `internalweb.com`, and HTTP serving the page, confirmed by opening the site by name from a browser. The troubleshooting checklist maps each possible failure to the layer responsible for it.

The final section turned the same setup into a security lesson: captured in Simulation Mode and in Wireshark, plain HTTP exposes its full contents, including a submitted password, while the identical request over HTTPS is just ciphertext. That contrast is the bridge from "the network works" to "the network can be attacked," and it sets up everything that follows in the other topics: servers and hardening, finding and scoring weaknesses, exploiting them, and finally detecting the attack.

To extend this lab, try adding a second web server and load-balancing by DNS, segmenting the guest subnet off from the servers with an access control list, or replacing the static routes with a dynamic routing protocol and watching the routing tables converge.

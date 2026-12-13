# Learn Networking from Scratch in 15 Days

Prepared by Nisar Muhammad · @nisarmohammed

## Contents

- [Course orientation | Start here](#start)
- [Course orientation | Set up Packet Tracer](#install)
- [Day 01 | What Is Computer Networking?](#day-01)
- [Day 02 | Networking Devices Explained](#day-02)
- [Day 03 | Network Topologies and Cables](#day-03)
- [Day 04 | Understanding the OSI Model](#day-04)
- [Day 05 | Understanding TCP/IP](#day-05)
- [Day 06 | Understanding IP Addresses](#day-06)
- [Day 07 | Subnet Masks and Subnetting](#day-07)
- [Day 08 | MAC Addresses and ARP](#day-08)
- [Day 09 | Understanding DHCP](#day-09)
- [Day 10 | Understanding DNS](#day-10)
- [Day 11 | Ports and Network Protocols](#day-11)
- [Day 12 | Understanding VLANs](#day-12)
- [Day 13 | Routing, Default Gateway and NAT](#day-13)
- [Day 14 | Network Security Fundamentals](#day-14)
- [Day 15 | Network Troubleshooting](#day-15)
- [Packet Tracer Lab 1 | Build and verify a basic LAN](#lab-1)
- [Packet Tracer Lab 2 | Observe two IPv4 subnets](#lab-2)
- [Packet Tracer Lab 3 | Create VLANs and inter-VLAN routing](#lab-3)
- [Packet Tracer Lab 4 | Enable DHCP and internal DNS](#lab-4)
- [Packet Tracer Lab 5 | Route to a simulated upstream network](#lab-5)
- [Packet Tracer Lab 6 | Share an outside address using PAT](#lab-6)
- [Packet Tracer Lab 7 | Enforce guest access policy](#lab-7)
- [Packet Tracer Lab 8 | Diagnose controlled configuration faults](#lab-8)
- [Practical activity | Read a lab packet capture](#wireshark)
- [Final practical lab | Implement a small-business network](#capstone)
- [Study resources | Subnetting practice workbook](#subnet-workbook)
- [Study resources | Subnetting answer key](#subnet-key)
- [Study resources | Troubleshooting scenarios](#troubleshooting)
- [Study resources | Interview questions and answers](#interview)
- [Study resources | Networking command reference](#commands)
- [Study resources | Common ports and protocol variants](#ports)
- [Study resources | Networking glossary](#glossary)
- [Assessment | Final assessment](#assessment)
- [Assessment | Learning and validation checklists](#checklist)
- [Study resources | Official and companion resources](#references)

<a id="start"></a>

## Course orientation | Start here

This course begins at the cable and follows the traffic. It is for students, career starters, IT support staff and administrators who want a practical networking foundation.

### What you will be able to do

- Build an isolated LAN, configure unique IP addresses and explain how Ethernet, IP and transport protocols work together.

- Calculate an IPv4 subnet, configure DHCP and DNS, separate departments with VLANs, and route between them.

- Verify routing, port translation and guest policy. Troubleshoot a failure using evidence from link, addressing, routing, DNS and the application.

### Prerequisites

Use a desktop or laptop compatible with Cisco Packet Tracer, a Cisco Networking Academy account, and permission to install software. Windows PowerShell examples work on a Windows machine or isolated VM. Wireshark is optional for the packet capture activity. Basic computer use is enough to begin.

### How to study

Read the concepts and illustration, try the exercise, and compare your observation with the expected result. Save each Packet Tracer checkpoint as a separate file. Practice work is designed for an isolated simulation or a lab you control. A simulated outside link uses documentation addresses and has no connection to the real internet.

### How verification is labeled

Expected results describe what the design should produce. The supplied exercises are documentation-reviewed. No simulator runtime evidence or Packet Tracer project file is supplied.

<a id="install"></a>

## Course orientation | Set up Packet Tracer

### Download and install using Cisco resources

[Cisco Packet Tracer download hub](https://www.netacad.com/resources/lab-downloads)

[Cisco Packet Tracer installation instructions](https://www.netacad.com/skillsforall/files/Cisco_Packet_Tracer_Download_and_Installation_Instructions.pdf)

1. Sign in to Cisco Networking Academy. Open the Resource Hub and select a Packet Tracer installer for the operating system Cisco lists for that release.

2. Run the downloaded installer. On Windows review the prompts and accept the license if appropriate. Launch Packet Tracer and sign in when prompted.

3. Choose File > New. The lower device palette contains switches, routers, end devices and connections. Use Logical workspace for the course.

4. Place a PC and a 2960 switch. Select Connections, choose copper straight-through or automatic, then click each device and select a port. Save the file locally.

5. Use Realtime for normal tests. Use Simulation with Edit Filters and Capture/Forward to inspect protocol events. Return to Realtime after a trace.

### Know your device and CLI

The lab uses two Cisco 2911 routers and one Catalyst 2960 switch in Packet Tracer. Verify physical interface names with show ip interface brief or the connection menu. On a replacement model, map interfaces consistently across cabling, subinterfaces, routes, access lists and NAT. Where port names differ, adapt the guide before pasting commands.

```text
Router> enable
Router# configure terminal
Router(config)# end
Router# show ip interface brief
```

Prompt text illustrates CLI modes. Enter only the commands after the prompt. If a fresh device asks about an initial configuration dialog, exit the dialog and use the CLI. Commands and simulation events vary by build and device model.

<a id="day-01"></a>

## Day 01 | What Is Computer Networking?

### Learning objectives

Identify local and wide-area networks and distinguish two ways devices share resources.

A network is a set of devices connected so they can exchange data. A link is the path between devices, a protocol is an agreed set of rules, and an endpoint is a device sending or receiving information. A frame carries data over a local link and a packet carries addressed data across networks.

A Local Area Network (LAN) covers a limited area such as a home or office. A Wireless Local Area Network (WLAN) uses Wi-Fi for access. A Wide Area Network (WAN) connects locations over a larger area. The internet is a network of networks. An office WAN can be private and need not be the public internet.

In client-server networking a client makes a request and a server provides a service. A file server may handle hundreds of clients. In peer-to-peer sharing, endpoints can each request and provide resources. Those roles describe the application exchange and are independent of whether the cables form a star.

![Fig. 01  |  What Is Computer Networking?](../Diagrams/Lesson_01.png)

### In practice

At home, a phone joins Wi-Fi and prints to a nearby printer. An office client requests a file from a file server on its local network. A company with two offices can use a WAN between sites.

## Day 01 | Practice and verify

### Exercise

1. Draw a laptop and phone attached to the same home Wi-Fi router. Draw an office PC and server attached to a switch.

2. Draw a router at each office edge and a WAN link between the routers. Label the office segments LAN and the wireless home access WLAN.

3. Open Packet Tracer and complete Lab 1. Establish the physical links before configuring addresses.

### Expected result

Both lab PCs have active links to the switch. On the drawing, the local file exchange stays local and the interoffice line crosses a WAN.

### Verification

Check the interface indicators after waiting for switch initialization. A green link verifies physical connectivity only. Use Lab 1 ping to test IPv4 connectivity.

### Common mistake and troubleshooting

Treating Wi-Fi and internet access as the same thing. A local network can work during an internet outage. Compare local and remote tests.

### Knowledge check

Which device is the server when a PC opens a file from a central share? Which links belong to the local network?

Check your answer: The device providing the file is the server. Links connecting devices in one limited area belong to the LAN or WLAN.

### Summary and learning checklist

- Label LAN, WLAN and WAN on a real or simulated diagram and identify the client and server.

### Read further

[Cisco networking fundamentals](https://www.cisco.com/site/us/en/learn/topics/networking/what-is-computer-networking.html)

<a id="day-02"></a>

## Day 02 | Networking Devices Explained

### Learning objectives

Explain interface, switching, routing, security and access roles along a packet path.

A Network Interface Card (NIC) sends and receives traffic over a link. It can be built into a computer and may be wired or wireless. A hub is a legacy repeater: it repeats bits out other ports, sharing a collision domain. A switch learns source Media Access Control addresses and can send a known unicast frame out only the associated port.

A router forwards Internet Protocol packets between networks. An access point connects wireless clients to the wired network. A modem or other provider termination device handles the access medium. Fiber often terminates at an Optical Network Terminal (ONT) instead of a cable modem.

A firewall applies traffic policy. A stateful firewall tracks connection state and can recognize replies to permitted traffic. The same box can implement multiple roles. A home router often combines routing, switching, Wi-Fi, firewalling and address assignment.

![Fig. 02  |  Networking Devices Explained](../Diagrams/Lesson_02.png)

### In practice

A staff laptop uses a wireless access point. The wired uplink reaches a switch. Local file traffic stays on the switch path, while remote traffic uses an edge router and firewall.

## Day 02 | Practice and verify

### Exercise

1. In the Lab 1 topology, identify the two NICs and trace paths through the switch.

2. Generate a ping, then run show mac address-table dynamic on S1 in privileged EXEC mode.

3. Sketch where an access point, router and modem would attach if the lab gained an upstream connection.

### Expected result

After traffic, the switch can learn the PCs' source addresses on their respective ports. No router is needed for two hosts on a single subnet.

### Verification

Use show interfaces status and compare the learned ports with the physical cabling. Repeat the ping if entries have aged out.

### Common mistake and troubleshooting

Expecting an access point to provide routing by itself. Check which device owns the gateway address and whether the switch has learned the client.

### Knowledge check

Which device makes the next-hop decision for a remote destination? How does a switch learn a local address?

Check your answer: A router makes the next-hop decision. A switch learns a frame's source MAC and ingress port.

### Summary and learning checklist

- Explain the role of each device from an endpoint to the provider.

### Read further

[Cisco networking fundamentals](https://www.cisco.com/site/us/en/learn/topics/networking/what-is-computer-networking.html)

<a id="day-03"></a>

## Day 03 | Network Topologies and Cables

### Learning objectives

Compare layouts and choose links for realistic constraints.

A star joins devices at a central switch. A bus uses a shared backbone, as in legacy coaxial Ethernet. A ring connects each node to two neighbors in a loop. A full mesh connects each pair, increasing redundancy and cost. Physical topology describes cables, while logical topology describes how traffic flows. Avoid creating uncontrolled switch loops.

Twisted-pair copper carries electrical signals. Category 5e, Category 6 and Category 6A specify cabling performance; the supported Ethernet speed and distance also depend on equipment and installation. Modular Ethernet connectors are commonly called RJ45. Fiber carries light; match fiber type, connector and transceiver at both ends.

Wi-Fi uses shared radio airtime and is affected by interference, distance and obstructions. Wired Ethernet is often more predictable. Choose based on mobility, distance, capacity and the installation.

![Fig. 03  |  Network Topologies and Cables](../Diagrams/Lesson_03.png)

### In practice

A small shop cables fixed tills to a switch, uses Wi-Fi for mobile scanners and uses fiber between buildings to cover distance and avoid a conductive link.

## Day 03 | Practice and verify

### Exercise

1. Build the Lab 1 star or add a third PC with a free switch port. Ping between two original PCs first.

2. Disconnect exactly one PC link in the simulator. Test from the remaining pair if a third PC is present.

3. Reconnect the cable and record which endpoints lost and regained access. Predict the impact of removing the central switch.

### Expected result

One disconnected cable affects its endpoint. Removing the central switch affects all attached endpoints.

### Verification

Look at the link indicators and show interfaces status. Confirm the cable endpoints with port labels before reconnecting.

### Common mistake and troubleshooting

Using a device's external connector shape as a speed guarantee. Check the cable category and link negotiation. A link can be up while error counts rise.

### Knowledge check

Why might fiber be preferable between buildings? Which topology uses a single shared backbone?

Check your answer: Fiber can cover longer distances and avoid a conductive link. A bus uses a shared backbone.

### Summary and learning checklist

- Identify four topologies and explain one reason to select copper, fiber or Wi-Fi.

### Read further

[Cisco networking fundamentals](https://www.cisco.com/site/us/en/learn/topics/networking/what-is-computer-networking.html)

<a id="day-04"></a>

## Day 04 | Understanding the OSI Model

### Learning objectives

Describe seven layers and use them to narrow down a fault.

Open Systems Interconnection (OSI) is a reference model. Layers 7, 6 and 5 are Application (services for applications), Presentation (format and encoding) and Session (dialogue). The model helps organize tasks; implementations do not always have separate components for each layer.

Layer 4 Transport delivers data end to end. Layer 3 Network handles logical addresses and forwarding. Layer 2 Data Link frames traffic for a local link. Layer 1 Physical transmits bits as signals. For example, IP routing is Layer 3, local Ethernet framing is Layer 2 and light in fiber is Layer 1.

Encapsulation adds control information around data. In a typical stack, TCP adds a transport header, IP adds an IP header and Ethernet adds a header and a frame-check trailer. The receiver interprets and removes these structures in reverse. A router replaces the incoming frame with one appropriate for its next link.

![Fig. 04  |  Understanding the OSI Model](../Diagrams/Lesson_04.png)

### In practice

A workstation has an unlit Ethernet port. A cable check is faster than editing its DNS settings. If local and remote IP connectivity both work, test service ports and name resolution separately.

## Day 04 | Practice and verify

![Each header surrounds the higher-layer data](../Diagrams/encapsulation.png)

### Exercise

1. In Lab 1 switch to Simulation mode, select Address Resolution Protocol and Internet Control Message Protocol events, and ping a peer.

2. Use Capture/Forward. Open a packet event and locate its Ethernet and IP fields when shown. Compare the initial address-resolution event with the ping.

3. Save a separate copy. Disconnect one endpoint and rerun the test. Reconnect it and retest.

### Expected result

The frame contains local link addresses. The IP packet contains source and destination IP addresses. A disconnected link interrupts delivery before those addresses matter.

### Verification

Check the link lights first, compare Layer 2 and Layer 3 fields, and verify successful delivery after restoring the link.

### Common mistake and troubleshooting

Treating a ping failure as proof of a Layer 1 fault. Identify the first missing evidence and check whether ICMP is filtered.

### Knowledge check

Which layer forwards packets? What does Ethernet add around the packet?

Check your answer: The Network layer handles forwarding. Ethernet adds a frame header and trailer.

### Summary and learning checklist

- Identify all seven layers and explain why you start at the physical link for a dark Ethernet light.

### Read further

[ITU-T X.200 OSI model](https://www.itu.int/rec/T-REC-X.200)

[RFC 9293: TCP](https://www.rfc-editor.org/rfc/rfc9293)

<a id="day-05"></a>

## Day 05 | Understanding TCP/IP

### Learning objectives

Map the Internet suite and recognize TCP setup and UDP delivery.

Transmission Control Protocol/Internet Protocol (TCP/IP) is a suite of protocols. A four-layer model groups Application (services such as DNS), Transport (TCP or UDP), Internet (IP forwarding) and Link (local delivery). Its application layer approximates the top three OSI layers. The mapping is a teaching aid.

TCP opens a connection with SYN, SYN-ACK and ACK (synchronize and acknowledge). Sequence numbers and acknowledgment support ordered delivery and retransmission. TCP is a byte stream and does not preserve application message boundaries. A successful handshake establishes transport connectivity, not the health of the application.

User Datagram Protocol (UDP) sends datagrams without a transport handshake, built-in retries or ordering. Applications can add behavior on top. Live voice may prefer a late packet be dropped; modern HTTP/3 uses QUIC over UDP and gains reliability from QUIC.

![Fig. 05  |  Understanding TCP/IP](../Diagrams/Lesson_05.png)

### In practice

An office website can load over TCP with encrypted HTTP, while a time-sensitive voice application can use UDP datagrams.

## Day 05 | Practice and verify

![UDP starts with a datagram; TCP sets up a connection](../Diagrams/udp.png)

### Exercise

1. Open the Services topology in Lab 4 and enable its HTTP service. In Simulation, filter TCP, HTTP and DNS.

2. Browse by server IP; note the TCP handshake. Then browse by a fresh name backed by the local DNS record.

3. Open event details and look for the TCP flags and a DNS query using UDP. On a real authorized lab, use the Wireshark exercise.

### Expected result

The TCP sequence shows a client SYN, a server SYN-ACK and a client ACK. A small DNS query normally uses UDP in this exercise.

### Verification

Compare transport headers and ports. A cached name might suppress a fresh DNS query; use a fresh test name or clear the lab cache.

### Common mistake and troubleshooting

Assuming connectionless means the application can never recover loss. The app or another protocol can implement recovery.

### Knowledge check

Which protocol has a byte stream? Which layer forwards IP packets?

Check your answer: TCP has a byte stream. The Internet layer forwards IP packets.

### Summary and learning checklist

- Describe each layer and identify direction and purpose of each handshake message.

### Read further

[RFC 1122: Internet layers](https://www.rfc-editor.org/rfc/rfc1122)

[RFC 9293: TCP](https://www.rfc-editor.org/rfc/rfc9293)

[RFC 768: UDP](https://www.rfc-editor.org/rfc/rfc768)

<a id="day-06"></a>

## Day 06 | Understanding IP Addresses

### Learning objectives

Read addresses and prefixes and distinguish common address scopes.

An IP address identifies a network interface. IPv4 uses 32 bits shown as four decimal octets, each 0 to 255. IPv6 uses 128 bits in hexadecimal groups. A double colon compresses one consecutive zero run, as in 2001:db8::10. A prefix indicates how many leading bits identify the network.

RFC 1918 reserves 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16 for private IPv4. Globally routable public addresses can be carried across the internet when advertised and permitted. Special-use addresses are a separate category. Examples here use private addresses inside and documentation ranges outside.

Static assignment is entered manually; Dynamic Host Configuration Protocol (DHCP) can assign an address automatically. IPv4 loopback includes 127.0.0.1, IPv6 loopback is ::1. Windows may self-assign 169.254/16 via Automatic Private IP Addressing (APIPA) when DHCP is unavailable. IPv6 link-local addresses come from fe80::/10 and are used on the local link.

![Fig. 06  |  Understanding IP Addresses](../Diagrams/Lesson_06.png)

### In practice

A shop printer is configured consistently so clients can find it. An employee laptop obtains different settings at home and work. A Windows PC with only an IPv4 link-local address may have missed its DHCP lease.

## Day 06 | Practice and verify

### Exercise

1. On Lab 1 PC-A use Desktop > IP Configuration and enter 192.168.10.11 with mask 255.255.255.192.

2. Set PC-B to 192.168.10.12 with the same mask. Leave gateway and DNS blank in this local-only lab.

3. Ping PC-B from PC-A. On Windows use ipconfig /all to identify the active adapter without changing settings.

### Expected result

The two lab PCs can communicate on a shared subnet. A local-only lab can work without a gateway.

### Verification

Compare address, subnet mask and adapter status. Check that the address is unique. For a packet trace, repeat the first ping if address resolution delayed it.

### Common mistake and troubleshooting

Reading any 172.x address as private. Only 172.16.0.0 through 172.31.255.255 belongs to that RFC 1918 block.

### Knowledge check

Why can two isolated businesses both use 192.168.10.11? What is ::1?

Check your answer: Private addresses can be reused on independent networks. ::1 is IPv6 loopback.

### Summary and learning checklist

- Read a prefix and recognize private, documentation, loopback and link-local examples.

### Read further

[RFC 8200: IPv6](https://www.rfc-editor.org/rfc/rfc8200)

[RFC 1918: private IPv4](https://www.rfc-editor.org/rfc/rfc1918)

[RFC 3927: IPv4 link-local](https://www.rfc-editor.org/rfc/rfc3927)

[RFC 5737: IPv4 documentation ranges](https://www.rfc-editor.org/rfc/rfc5737)

<a id="day-07"></a>

## Day 07 | Subnet Masks and Subnetting

### Learning objectives

Calculate network, broadcast and usable range using bits and block boundaries.

Each IPv4 octet has bit weights 128, 64, 32, 16, 8, 4, 2 and 1. Turn on the weights that add to the value. Decimal 73 is 64 + 8 + 1, or 01001001. A subnet mask uses leading ones for network bits. Classless Inter-Domain Routing (CIDR) writes their count after a slash.

/26 is 255.255.255.192; its final octet is 11000000. There are 32 - 26 = 6 host bits, so each block has 2^6 = 64 addresses. In the partially masked octet, 256 - 192 also gives 64. The blocks are 0-63, 64-127, 128-191 and 192-255. Dot 73 lies in 64-127. Set the host bits to zero for network .64 and to one for broadcast .127.

For 192.168.10.73/26, usable hosts span 192.168.10.65-192.168.10.126, giving 64 - 2 = 62. The subtraction applies to ordinary IPv4 broadcast subnets. On an RFC 3021 point-to-point /31, both addresses can be endpoints. A /32 denotes one exact IPv4 address, often used as a host route or loopback prefix.

![Fig. 07  |  Subnet Masks and Subnetting](../Diagrams/Lesson_07.png)

### In practice

A department expects 50 endpoints plus one gateway. A /27 offers only 30 ordinary usable addresses. A /26 offers 62, leaving room for the gateway and growth.

## Day 07 | Practice and verify

### Exercise

1. Convert 192 and 73 to binary. Apply a bitwise AND to 11000000 and 01001001 to get 01000000 (64).

2. Write all four /26 block starts and the last address in each. Add one to the start and subtract one from the end for usable hosts.

3. Follow Lab 2 to configure hosts on two distinct /26 blocks. Work the separate subnet workbook before opening the key.

### Expected result

The AND result matches the block-range method. The first correct host in the selected block is .65 and the last is .126.

### Verification

Check the mask and both endpoints independently. A /26 subnet boundary is a multiple of 64 in this example.

### Common mistake and troubleshooting

Using a /24 shortcut for every prefix. For /23 the interesting octet is the third, and the fourth runs from 0 to 255 within each part of the block.

### Knowledge check

Which block contains .199/26? How many ordinary usable addresses does a /27 have?

Check your answer: The .192-.255 block contains .199. A /27 has 32 total, 30 ordinary usable.

### Summary and learning checklist

- Derive mask, block size, network, broadcast and host range. Explain why /31 and /32 differ.

### Read further

[Cisco IPv4 subnetting](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-3.html)

[RFC 4632: CIDR](https://www.rfc-editor.org/rfc/rfc4632)

[RFC 3021: /31 point-to-point](https://www.rfc-editor.org/rfc/rfc3021)

<a id="day-08"></a>

## Day 08 | MAC Addresses and ARP

### Learning objectives

Distinguish local delivery, address resolution and switch forwarding state.

A Media Access Control (MAC) address identifies a local link interface. Common Ethernet MAC addresses are 48 bits, usually written in hexadecimal. An IP address guides the packet to its network; the frame uses a local next-hop address. Switches learn source MAC addresses per VLAN and can forward known unicast frames to the learned port.

Address Resolution Protocol (ARP) helps IPv4 find the MAC for an on-link IP address. A host broadcasts a request, and the owner usually unicasts a reply. The requester caches the mapping. If a destination is remote, the host resolves the next-hop router rather than the remote host.

IPv6 uses Neighbor Discovery. It uses Internet Control Message Protocol version 6 (ICMPv6) Neighbor Solicitation and Advertisement rather than ARP. An initial address-resolution solicitation commonly targets a solicited-node multicast group. Neighbor Discovery also supports router discovery and reachability checks.

![Fig. 08  |  MAC Addresses and ARP](../Diagrams/Lesson_08.png)

### In practice

When a laptop sends to a local printer, it resolves the printer's MAC. When it sends to a remote web service, it resolves the gateway's MAC for the first frame.

## Day 08 | Practice and verify

### Exercise

1. On the two-PC lab switch to Simulation mode and filter ARP and ICMP. Start with new PCs or a fresh topology to avoid cached mappings.

2. Ping PC-B from PC-A. Observe the broadcast request, owner response and subsequent ICMP frames.

3. On Windows run arp -a on an authorized lab adapter. On S1 use show mac address-table dynamic.

### Expected result

The host table maps IPv4 addresses to MACs. The switch table maps learned MACs to ports in a VLAN.

### Verification

Check the broadcast destination ff:ff:ff:ff:ff:ff on the request. Compare the reply's source MAC to the peer's adapter.

### Common mistake and troubleshooting

Expecting a switch MAC table to show IP addresses. If the destination is unknown, a switch can flood the frame within its VLAN.

### Knowledge check

Whose MAC is needed to send to a remote subnet? What mechanism does IPv6 use?

Check your answer: The first-hop router's MAC is needed. IPv6 uses Neighbor Discovery.

### Summary and learning checklist

- Explain request, reply, cache and switch learning without confusing the two tables.

### Read further

[RFC 826: ARP](https://www.rfc-editor.org/rfc/rfc826)

[RFC 4861: IPv6 Neighbor Discovery](https://www.rfc-editor.org/rfc/rfc4861)

<a id="day-09"></a>

## Day 09 | Understanding DHCP

### Learning objectives

Describe lease allocation and diagnose basic configuration failures.

Dynamic Host Configuration Protocol (DHCP) assigns IPv4 settings such as address, mask, gateway, DNS server and lease duration. A scope or pool describes a network and available ranges. Use exclusions for infrastructure IPs and reservations when a known client needs a predictable address. Client identifiers can differ from a visible hardware address.

A common first lease exchange is Discover, Offer, Request and Acknowledge (DORA). Discover often starts as a broadcast before the client knows its address. UDP destination ports are 67 at the server and 68 at the client. Renewals often use shorter flows. The server tracks leases so addresses can be returned to the pool.

Routers normally do not forward local broadcasts. A DHCP relay forwards messages to a server on another subnet and supplies information the server uses to select the scope. Exhaustion happens when no suitable free lease remains.

![Fig. 09  |  Understanding DHCP](../Diagrams/Lesson_09.png)

### In practice

After onboarding several temporary devices, a guest pool fills. Existing clients keep valid leases, while a new Windows client might show 169.254.x.x. Check capacity and lease history before changing the lease period.

## Day 09 | Practice and verify

### Exercise

1. Open Lab 4 where the edge router provides DHCP and the server provides DNS.

2. Select DHCP for the staff PC. Record address, mask, default gateway and DNS address from the client.

3. Run show ip dhcp binding and show ip dhcp pool. Filter DHCP in Simulation to observe first allocation.

### Expected result

The staff client receives a free address between 192.168.10.20 and .62, gateway .1, and DNS 192.168.30.10.

### Verification

Check that the scope network matches the client VLAN and reserved infrastructure addresses are excluded. If the server is remote, check relay and the return path.

### Common mistake and troubleshooting

Assuming any 169.254 result proves pool exhaustion. Check VLAN, relay, availability and address capacity. Use the companion DHCP guide for Windows Server scope and relay walkthroughs.

### Knowledge check

Which settings may a lease supply? Why is relay needed with a separate server subnet?

Check your answer: Address, mask, gateway, DNS and lease time are typical. Relay carries DHCP messages across routed boundaries.

### Summary and learning checklist

- Explain DORA and show a lease that matches its client VLAN.

### Read further

[RFC 2131: DHCP](https://www.rfc-editor.org/rfc/rfc2131)

[Cisco IOS DHCP configuration](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_4_e/configurationguide/b_1524e_consolidated_2960p_2960c_cg/m_1522e_sec_dhcp_2960_cg.html)

[Companion DHCP Server guide](https://github.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/blob/main/Bonus-01-DHCP-Server/README.md)

<a id="day-10"></a>

## Day 10 | Understanding DNS

### Learning objectives

Follow recursive resolution, read common records and test a resolver.

The Domain Name System (DNS) is distributed. A client asks a recursive resolver. If the answer is not cached, the resolver may query a root server for a top-level domain referral, a TLD server for the domain's authoritative server, and the authoritative server for the record. The resolver returns an answer or error. Referrals may be cached.

A record holds IPv4, AAAA holds IPv6, CNAME aliases one DNS name to another, MX names mail exchangers, TXT holds text, and PTR supports reverse lookups. The Time to Live (TTL) controls cache lifetime. A negative answer can also be cached. The OS and application may each cache answers.

DNS commonly uses UDP or TCP 53. TCP is needed in situations including zone transfers and retry after a truncated UDP response. Encrypted DNS has other transport options. Packet Tracer Server-PT provides a simplified local DNS service; it does not reproduce the complete public hierarchy.

![Fig. 10  |  Understanding DNS](../Diagrams/Lesson_10.png)

### In practice

An enterprise migrates an app server. One resolver already has the new record and another retains the old one until its cached TTL expires.

## Day 10 | Practice and verify

### Exercise

1. In Lab 4 enable DNS on Server-PT and add an A record for intranet.example.test at 192.168.30.10.

2. From a staff client, run nslookup intranet.example.test or use the browser if that Packet Tracer build lacks nslookup.

3. On Windows compare nslookup www.example.com with an authorized query to your intended resolver. Record the resolver and any error separately.

### Expected result

The lab record returns 192.168.30.10. Removing only the record can break lookup while a browser by IP still connects.

### Verification

Compare lookup by name with direct IP reachability, confirm client DNS settings, and distinguish NXDOMAIN (no such name) from timeout (no timely answer).

### Common mistake and troubleshooting

Pointing a private client at a resolver that cannot answer its lab-only name. Restore the configured resolver and re-query.

### Knowledge check

Who issues the .com referral? Which record points to IPv6?

Check your answer: A .com TLD server refers the resolver to authoritative servers. AAAA holds IPv6.

### Summary and learning checklist

- Trace a resolver's referrals and verify an A record with a controlled lookup.

### Read further

[RFC 1034: DNS concepts](https://www.rfc-editor.org/rfc/rfc1034)

[RFC 1035: DNS implementation](https://www.rfc-editor.org/rfc/rfc1035)

<a id="day-11"></a>

## Day 11 | Ports and Network Protocols

### Learning objectives

Match a network service to its transport and distinguish path from application health.

A transport port is a number used to deliver data to the appropriate process. A client usually uses an ephemeral source port and targets a known server port. TCP 53 and UDP 53 are different transport endpoints. Actual deployments can configure different ports.

HTTP is Hypertext Transfer Protocol. HTTPS protects HTTP with encryption and authentication. HTTP/1.1 and HTTP/2 over TLS commonly use TCP 443; HTTP/3 uses QUIC over UDP, commonly UDP 443. Compare TCP 3389 and UDP 3389 for Remote Desktop Protocol (RDP); transport availability depends on client, server and policy.

Secure Shell (SSH) is commonly TCP 22, including SSH File Transfer Protocol (SFTP). File Transfer Protocol (FTP) uses TCP 21 for control and a separate data connection. Prefer SSH over Telnet and SFTP or another managed encrypted protocol for file transfers. Review mail, directory and file sharing protocols in the ports reference.

![Fig. 11  |  Ports and Network Protocols](../Diagrams/Lesson_11.png)

### In practice

A helpdesk analyst can reach a server by IP but web requests fail. Testing TCP 443 helps separate a transport reachability problem from a certificate, sign-in or application problem.

## Day 11 | Practice and verify

### Exercise

1. On Windows PowerShell run Test-NetConnection www.example.com -Port 443 if your environment allows internet access.

2. Record RemoteAddress, RemotePort and TcpTestSucceeded. Compare it with a browser result. In Packet Tracer use the client web browser and the lab's HTTP server.

3. Read the service ports table and identify a client source port in an authorized Wireshark capture.

### Expected result

TCP success means the transport connection reached the endpoint. Browser success also requires working name resolution, protocol negotiation and application behavior.

### Verification

Confirm the destination address, transport and port. A TCP test cannot verify a UDP service. A proxy can make browser traffic follow a different path.

### Common mistake and troubleshooting

Reading an open TCP port as proof a login works. Repeat a service-level test and record the distinction.

### Knowledge check

What is the typical HTTPS TCP port? What does HTTP/3 usually use instead?

Check your answer: Conventional HTTPS uses TCP 443. HTTP/3 commonly uses QUIC on UDP 443.

### Summary and learning checklist

- Match TCP and UDP endpoints to services and explain an example where ping is insufficient.

### Read further

[RFC 9114: HTTP/3 over QUIC](https://www.rfc-editor.org/rfc/rfc9114)

[Microsoft RDP ports](https://learn.microsoft.com/en-us/troubleshoot/windows-server/remote/ports-used-by-rds)

[IANA service and port registry](https://www.iana.org/assignments/service-names-port-numbers)

<a id="day-12"></a>

## Day 12 | Understanding VLANs

### Learning objectives

Use VLANs to segment a switch, carry traffic on a trunk and route between VLANs.

A Virtual Local Area Network (VLAN) is a logical broadcast domain. A single switch can hold several VLANs. An access port normally admits untagged endpoint frames into its configured VLAN. A trunk carries multiple VLANs; IEEE 802.1Q tags identify VLAN membership. The configured native VLAN is typically untagged on Cisco trunks. Match trunk settings at both ends.

Hosts in separate VLANs normally use separate IP subnets. Traffic crossing between them requires Layer 3 forwarding. Router-on-a-stick uses router subinterfaces on one Ethernet link, with each subinterface associated with an 802.1Q VLAN. A Layer 3 switch can instead route through switch virtual interfaces.

Create the VLANs, set access ports explicitly, set the router-facing switch port to trunk, and verify membership and allowed VLANs. Segmentation can contain broadcasts but inter-VLAN access still depends on policy.

![Fig. 12  |  Understanding VLANs](../Diagrams/Lesson_12.png)

### In practice

Staff, guest and service devices share a closet switch. A staff PC sits in VLAN 10 and a guest PC in VLAN 20. Their traffic can reach other subnets through the router if policy allows.

## Day 12 | Practice and verify

### Exercise

1. Build Lab 3. Put PC-A and PC-B in VLANs 10 and 20 and set static addresses and gateways.

2. Test connectivity before routing is configured. Configure S1 trunk and the R1 subinterfaces, then repeat.

3. Run show vlan brief, show interfaces trunk and show ip interface brief. Compare access VLAN numbers to the addressing table.

### Expected result

Each PC first needs a gateway reachable on its own VLAN. The router can then forward permitted traffic between VLANs.

### Verification

The router physical interface and each relevant subinterface must be up. Verify that 10, 20 and 30 are created and allowed across the trunk.

### Common mistake and troubleshooting

Configuring the router's physical interface as an access port on S1, or putting the wrong dot1Q number on a subinterface. Match both sides to the topology.

### Knowledge check

Why can two devices on the same switch need a router to talk? What is tagged on the trunk?

Check your answer: Different VLANs are separate broadcast domains. A trunk tags the non-native VLAN traffic in this lab.

### Summary and learning checklist

- Explain access vs trunk and verify a router-on-a-stick path.

### Read further

[Cisco inter-VLAN routing](https://www.cisco.com/c/en/us/support/docs/lan-switching/inter-vlan-routing/14976-50.html)

[Cisco Catalyst 2960 commands and ACLs](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/command/reference/2960_cr/cli1.html)

<a id="day-13"></a>

## Day 13 | Routing, Default Gateway and NAT

### Learning objectives

Follow the next hop and explain static routing, OSPF and PAT.

The host compares the destination address with its own subnet. For a remote address it uses a matching route, often the default gateway. A router searches its routing table and uses the longest matching prefix; a default route (0.0.0.0/0 for IPv4) matches when there is no more specific route.

A connected route follows an active addressed interface. A static route is configured by an administrator. Open Shortest Path First (OSPF) is an interior dynamic routing protocol: routers share link-state information and compute paths using a cost metric. The course uses static routes in the simulator to make the decisions visible.

Network Address Translation (NAT) changes address information. Port Address Translation (PAT), also called NAT overload, can share one outside IPv4 address across flows by tracking ports and other protocol identifiers. Routing still needs a valid outgoing and return path. NAT does not replace firewall policy.

![Fig. 13  |  Routing, Default Gateway and NAT](../Diagrams/Lesson_13.png)

### In practice

At a small business, two staff clients open the same upstream site. The edge uses one outside address but can send replies back to each client using different translated flow identifiers.

## Day 13 | Practice and verify

### Exercise

1. Build the transit and upstream server from Lab 5. Test using static routes before enabling PAT.

2. Apply Lab 6's inside/outside assignments and translation rule. Open HTTP from two inside clients to 203.0.113.10.

3. Inspect show ip route, show ip nat translations and show ip nat statistics. Compare inside local and inside global.

### Expected result

The clients can reach the simulated upstream web service. Their translated inside global IPv4 is 198.51.100.2. The actual allocated ports can vary.

### Verification

Confirm the default route to 198.51.100.1, the upstream server gateway, VLAN subinterfaces marked inside, and transit marked outside.

### Common mistake and troubleshooting

Trying to verify PAT with same-LAN traffic. Generate new inside-to-outside traffic that matches the NAT selection access list.

### Knowledge check

Which route wins between a matching /24 and /0? How can two clients share one translated IPv4?

Check your answer: The /24 is more specific. PAT tracks the flows with identifiers such as translated TCP or UDP ports.

### Summary and learning checklist

- Trace a remote request and reply and locate the record of a translated flow.

### Read further

[RFC 2328: OSPFv2](https://www.rfc-editor.org/rfc/rfc2328)

[RFC 3022: NAT and NAPT](https://www.rfc-editor.org/rfc/rfc3022)

[RFC 5737: IPv4 documentation ranges](https://www.rfc-editor.org/rfc/rfc5737)

[Cisco IOS NAT configuration](https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/13772-12.html)

<a id="day-14"></a>

## Day 14 | Network Security Fundamentals

### Learning objectives

Apply segmentation, access policy, encrypted access and secure management.

A firewall permits or denies traffic by policy and a stateful firewall can track sessions. An Access Control List (ACL) is an ordered set of match rules. Basic Cisco IPv4 ACLs generally use first-match evaluation and an implicit deny at the end. Address selection for NAT and interface filtering are different uses of ACL matches.

A Virtual Private Network (VPN) can protect data across untrusted networks with encryption, integrity protection and authenticated peers. Segmentation reduces shared reachability. Keep guest Wi-Fi separate, use Wi-Fi Protected Access 3 (WPA3) where supported, and secure administration using SSH or HTTPS with access limited to trusted management networks.

Common risks include stolen passwords, unpatched devices, rogue access points and unauthorized lateral access. Use unique credentials, patching, least privilege and monitoring. A network should have multiple controls so one error has limited impact. The simulator lab uses a simple stateless policy to make order and direction visible.

![Fig. 14  |  Network Security Fundamentals](../Diagrams/Lesson_14.png)

### In practice

Guests can use the simulated web service and the approved DNS server but cannot open the staff or services subnet. Staff can reach the internal intranet under the normal routing policy.

## Day 14 | Practice and verify

![A VPN protects traffic between tunnel endpoints](../Diagrams/vpn.png)

### Exercise

1. Save a copy of Lab 6. Apply the guest ACL from Lab 7 inbound on the guest subinterface.

2. Try staff intranet HTTP, guest DNS, guest intranet HTTP and guest external HTTP. Record each expected permit or denial.

3. Inspect show access-lists and show ip interface gigabitEthernet0/0.20. Compare the rule order to the intended policy.

### Expected result

Only the guest's approved DNS exception reaches the internal DNS address from VLAN 20. Guest intranet HTTP fails while staff intranet and guest upstream HTTP work.

### Verification

Check interface direction and rule order. Confirm both positive and negative test cases rather than interpreting one failed connection as proof of policy.

### Common mistake and troubleshooting

Putting a subnet deny before the DNS permit. Removing the explicit DHCP allowance in a restricted inbound policy can prevent clients from getting a lease.

### Knowledge check

Why put DNS permits before a broader destination deny? Does a VLAN alone regulate routed traffic?

Check your answer: The first matching rule wins. Routed traffic also needs a filtering policy if the organization wants restrictions.

### Summary and learning checklist

- Verify that the expected traffic succeeds and the unwanted path is blocked.

### Read further

[Cisco inter-VLAN routing](https://www.cisco.com/c/en/us/support/docs/lan-switching/inter-vlan-routing/14976-50.html)

[Cisco Catalyst 2960 commands and ACLs](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/command/reference/2960_cr/cli1.html)

<a id="day-15"></a>

## Day 15 | Network Troubleshooting

### Learning objectives

Test from link to application, interpret results and verify a fix.

Start with who, where, when and what changed. Identify whether one endpoint, one VLAN, one application or all users are affected. Establish known-good evidence. Change one variable at a time and write down both the old setting and the rollback.

Check link and power, active adapter, address/mask, gateway and route. Compare ping by address and name, tracert on Windows or traceroute on other systems, and nslookup for DNS. Use arp -a for local IPv4 neighbors, route print for routes, and netstat -ano for local sockets and process IDs.

Ping measures ICMP echo behavior. Success does not prove a TCP port or application works. Failure does not necessarily mean a host is offline: filtering, rate limits or one-way paths can prevent replies. Test the actual service. Capture only traffic you own or are authorized to inspect.

![Fig. 15  |  Network Troubleshooting](../Diagrams/Lesson_15.png)

### In practice

A user can ping the default gateway but cannot reach a website. Resolve the name, test TCP 443, and compare browser behavior before changing the gateway.

## Day 15 | Practice and verify

### Exercise

1. Run ipconfig /all and ping your known lab gateway. Test a permitted remote address and compare it with the same service by name.

2. Run Test-NetConnection www.example.com -Port 443 in Windows PowerShell where external testing is allowed. Read TcpTestSucceeded and document any DNS error separately.

3. Use Lab 8 fault drills and the Wireshark activity. Restore one fault at a time and repeat both the original failed test and a known-good check.

### Expected result

Your ticket explains the symptom, affected scope, observed evidence, cause, change, rollback and the result of both checks.

### Verification

Prefer a positive and a negative control. If an intermediate hop ignores traceroute but later hops reply, its display alone does not prove forwarding failure.

### Common mistake and troubleshooting

Flushing caches or rebooting before collecting data. Record cached entries and current configuration before changing anything.

### Knowledge check

What can a successful ping prove? How do you test the suspected service?

Check your answer: It shows an echo exchange succeeded at that moment. Test the target transport and then the application.

### Summary and learning checklist

- Isolate one fault and reproduce the correct result after the fix.

### Read further

[Microsoft Windows TCP/IP troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/troubleshoot-tcp-ip-communication-guidance)

[Microsoft Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)

[Wireshark user guide](https://www.wireshark.org/docs/wsug_html_chunked/)

<a id="lab-1"></a>

## Packet Tracer Lab 1 | Build and verify a basic LAN

### Objective and devices

Build and verify a basic LAN. Two PC-PT devices, one 2960 switch, two copper straight-through links.

![Topology for this stage](../Diagrams/lan.png)

| Device / interface | Address or VLAN | Gateway / route |
| --- | --- | --- |
| PC-A / FastEthernet0 | 192.168.10.11/26 | None in Lab 1 |
| PC-B / FastEthernet0 | 192.168.10.12/26 | None in Lab 1 |
| S1 / Fa0/1 and Fa0/2 | Layer 2 ports | None |

### Build and test

1. Create a new file. Name the PCs PC-A and PC-B and the switch S1. Connect each PC FastEthernet0 to S1 Fa0/1 and Fa0/2 respectively.

2. From each PC choose Desktop > IP Configuration > Static. Enter the table values using mask 255.255.255.192. Leave gateway and DNS blank.

3. On S1 enter enable, then configure terminal, hostname S1, end. The two switchports keep their default VLAN 1 access behavior on a fresh 2960.

4. At PC-A Desktop > Command Prompt run ping 192.168.10.12. Repeat after ARP learning if the first probe times out.

## Packet Tracer Lab 1 | Configuration and verification

### Name the switch

```text
enable
configure terminal
hostname S1
end
```

### How it works

hostname sets the CLI name. The switch learns source MAC addresses when frames arrive. It forwards local frames without an IP address on its access ports.

### Expected result

Both link indicators come up after initialization and ping receives replies.

### Verify

S1: show interfaces status; show vlan brief; show mac address-table dynamic. PCs: ipconfig and ping 192.168.10.12.

### Common mistakes and troubleshooting

Check port choice, address uniqueness and mask. Use separate simulation saves if experimenting with a disconnected cable.

### Reset / cleanup

Save Lab01.pkt as your own checkpoint. Restore any disconnected cable.

<a id="lab-2"></a>

## Packet Tracer Lab 2 | Observe two IPv4 subnets

### Objective and devices

Observe two IPv4 subnets. Lab 1 devices and cabling. Work on a copy.

![Topology for this stage](../Diagrams/lan.png)

| Device / interface | Address or VLAN | Gateway / route |
| --- | --- | --- |
| PC-A | 192.168.10.11/26 | None |
| PC-B during test | 192.168.10.73/26 | None |
| S1 | Both ports in VLAN 1 | None |

### Build and test

1. Record the original ping result. Keep PC-A at .11/26 and change PC-B to .73/26.

2. Compute both networks and broadcast addresses. For .11, they are .0 and .63. For .73, they are .64 and .127.

3. Test ping across the two IP subnets. Both links remain on the same switch and VLAN, but there is no configured gateway between subnets.

4. Restore PC-B to .12/26 and repeat the test.

## Packet Tracer Lab 2 | Configuration and verification

### How it works

Changing an address and keeping the mask changes the subnet in this case. Switch VLAN membership is unchanged. This exercise separates the Layer 2 broadcast domain from the Layer 3 addressing plan.

### Expected result

Ping across the two subnets fails in this design. Restoring the original IP re-establishes local connectivity.

### Verify

PCs: ipconfig and ping both test addresses as appropriate. S1: show vlan brief and show interfaces status.

### Common mistakes and troubleshooting

Keep mask /26 on both devices. A mistaken /24 can make the host treat .73 as directly reachable.

### Reset / cleanup

Restore the Lab 1 addresses or reopen your baseline. Save the fault copy only if you want to retest.

<a id="lab-3"></a>

## Packet Tracer Lab 3 | Create VLANs and inter-VLAN routing

### Objective and devices

Create VLANs and inter-VLAN routing. S1 2960, EDGE 2911, two PCs and one Server-PT. Use straight-through or automatic links.

![Topology for this stage](../Diagrams/vlans.png)

| Device / interface | Address or VLAN | Gateway / route |
| --- | --- | --- |
| PC-A / S1 Fa0/1 / VLAN 10 | 192.168.10.11/26 | 192.168.10.1 |
| PC-B / S1 Fa0/2 / VLAN 20 | 192.168.20.11/26 | 192.168.20.1 |
| INTERNAL / S1 Fa0/3 / VLAN 30 | 192.168.30.10/26 | 192.168.30.1 |
| EDGE / Gi0/0.10 | 192.168.10.1/26 | Connected |
| EDGE / Gi0/0.20 | 192.168.20.1/26 | Connected |
| EDGE / Gi0/0.30 | 192.168.30.1/26 | Connected |

### Build and test

1. Attach the server on S1 Fa0/3 and connect S1 Gi0/1 to EDGE Gi0/0. Set the endpoint IP, mask 255.255.255.192 and gateway from the table.

2. Enter the S1 commands below. Verify the VLANs and trunk before moving to routing.

3. Before configuring EDGE, test PC-A toward PC-B and record the failure. Configure the EDGE subinterfaces.

4. Ping each local gateway, then ping from PC-A to PC-B. Save a checkpoint and label each access segment.

## Packet Tracer Lab 3 | Device configuration

### S1 switch

```text
enable
configure terminal
hostname S1
vlan 10
 name STAFF
exit
vlan 20
 name GUEST
exit
vlan 30
 name SERVICES
exit
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
exit
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
exit
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
exit
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
end
copy running-config startup-config
```

### EDGE subinterfaces

```text
enable
configure terminal
hostname EDGE
interface GigabitEthernet0/0
 no shutdown
exit
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.192
exit
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.192
exit
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.192
end
```

## Packet Tracer Lab 3 | Verify and reset

### How it works

switchport access vlan assigns untagged endpoint frames to a VLAN. The trunk allows VLANs 10, 20 and 30. encapsulation dot1Q binds a router subinterface to tagged frames for its VLAN.

### Expected result

The trunk carries the three VLANs. PC-A can reach PC-B via EDGE after routing is active.

### Verify

S1: show vlan brief; show interfaces trunk. EDGE: show ip interface brief; show ip route. PCs: ping the local gateway, then the peer.

### Common mistakes and troubleshooting

Check the parent port, allowed VLANs, gateway and exact subinterface tags. On 2960 use switchport mode trunk without forcing a trunk encapsulation command.

### Reset / cleanup

Save Lab03.pkt. Make the next lab in a copy.

<a id="lab-4"></a>

## Packet Tracer Lab 4 | Enable DHCP and internal DNS

### Objective and devices

Enable DHCP and internal DNS. Lab 3 setup, DHCP on EDGE, DNS and HTTP on INTERNAL Server-PT.

![Topology for this stage](../Diagrams/vlans.png)

| Device / interface | Address or VLAN | Gateway / route |
| --- | --- | --- |
| PC-A / VLAN 10 | DHCP .20-.62 on 192.168.10.0/26 | 192.168.10.1 |
| PC-B / VLAN 20 | DHCP .20-.62 on 192.168.20.0/26 | 192.168.20.1 |
| INTERNAL / S1 Fa0/3 / VLAN 30 | 192.168.30.10/26 | 192.168.30.1 |
| EDGE / Gi0/0.10 | 192.168.10.1/26 | Connected |
| EDGE / Gi0/0.20 | 192.168.20.1/26 | Connected |
| EDGE / Gi0/0.30 | 192.168.30.1/26 | Connected |

### Build and test

1. Leave INTERNAL static at 192.168.30.10/26, gateway 192.168.30.1. In Services > DNS switch DNS On. Add A record intranet.example.test with 192.168.30.10.

2. In Services > HTTP switch HTTP On. Use a distinct page title such as Internal training portal if editing the default index page is available.

3. Apply the two DHCP pools on EDGE. Change PC-A and PC-B to DHCP in their Desktop settings and record their leases.

4. In the client web browser open http://intranet.example.test. Use Simulation to inspect the first allocation and a DNS lookup.

## Packet Tracer Lab 4 | Configuration and verification

### EDGE DHCP pools

```text
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.19
ip dhcp excluded-address 192.168.20.1 192.168.20.19
ip dhcp pool STAFF
 network 192.168.10.0 255.255.255.192
 default-router 192.168.10.1
 dns-server 192.168.30.10
exit
ip dhcp pool GUEST
 network 192.168.20.0 255.255.255.192
 default-router 192.168.20.1
 dns-server 192.168.30.10
end
```

### How it works

Excluded addresses reserve .1-.19 on client networks. The network statement selects the scope. The router is attached to the client VLANs, so a relay is unnecessary in this design. If DHCP is moved to a separate device, use the actual remote server IP with ip helper-address on the client-facing subinterfaces, ensure matching remote scopes, and disable the corresponding local pools to avoid competing offers.

### Expected result

Both clients receive the correct /26, local gateway and DNS 192.168.30.10. The internal name resolves and the simulated HTTP page opens before guest policy is applied.

### Verify

EDGE: show ip dhcp pool; show ip dhcp binding. Client: ipconfig /all if supported; otherwise read Desktop settings. Try nslookup intranet.example.test if available.

### Common mistakes and troubleshooting

If one VLAN fails, check its access port, trunk membership, subinterface and pool network. If both leases work but lookup fails, inspect DNS service state and client DNS.

### Reset / cleanup

Save Lab04.pkt. For a fresh allocation use a new disposable client or toggle DHCP in the lab and inspect whether it retains the original lease.

<a id="lab-5"></a>

## Packet Tracer Lab 5 | Route to a simulated upstream network

### Objective and devices

Route to a simulated upstream network. Lab 4 plus UPSTREAM 2911 and WEB Server-PT.

![Topology for this stage](../Diagrams/capstone.png)

| Device / interface | Address or VLAN | Gateway / route |
| --- | --- | --- |
| PC-A / VLAN 10 | DHCP .20-.62 on 192.168.10.0/26 | 192.168.10.1 |
| PC-B / VLAN 20 | DHCP .20-.62 on 192.168.20.0/26 | 192.168.20.1 |
| INTERNAL / S1 Fa0/3 / VLAN 30 | 192.168.30.10/26 | 192.168.30.1 |
| EDGE / Gi0/0.10 | 192.168.10.1/26 | Connected |
| EDGE / Gi0/0.20 | 192.168.20.1/26 | Connected |
| EDGE / Gi0/0.30 | 192.168.30.1/26 | Connected |
| EDGE / Gi0/1 | 198.51.100.2/30 | 198.51.100.1 |
| UPSTREAM / Gi0/0 | 198.51.100.1/30 | Connected |
| UPSTREAM / Gi0/1 | 203.0.113.1/24 | Connected |
| WEB / FastEthernet0 | 203.0.113.10/24 | 203.0.113.1 |

### Build and test

1. Connect EDGE Gi0/1 to UPSTREAM Gi0/0 and UPSTREAM Gi0/1 to WEB using automatic cable selection or crossover.

2. Set WEB to 203.0.113.10/24, gateway 203.0.113.1, and enable HTTP. Leave its DNS blank.

3. Configure transit and the default route on EDGE. Configure UPSTREAM interfaces and add three temporary static return routes.

4. Test EDGE-to-UPSTREAM ping, then browse http://203.0.113.10 from staff and guest. This is an isolated simulation.

## Packet Tracer Lab 5 | Device configuration

### EDGE transit and default route

```text
configure terminal
interface GigabitEthernet0/1
 description Transit-to-UPSTREAM
 ip address 198.51.100.2 255.255.255.252
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 198.51.100.1
end
```

### UPSTREAM interfaces

```text
enable
configure terminal
hostname UPSTREAM
interface GigabitEthernet0/0
 ip address 198.51.100.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 203.0.113.1 255.255.255.0
 no shutdown
end
```

### UPSTREAM temporary return routes

```text
configure terminal
ip route 192.168.10.0 255.255.255.192 198.51.100.2
ip route 192.168.20.0 255.255.255.192 198.51.100.2
ip route 192.168.30.0 255.255.255.192 198.51.100.2
end
```

## Packet Tracer Lab 5 | Verify and reset

### How it works

Each transit interface shares a /30 with one other device. The default route points from EDGE to UPSTREAM. Before PAT, return traffic needs a route to each private inside network.

### Expected result

The two clients reach the simulated webpage using direct routing. No actual internet connection is present.

### Verify

On routers: show ip interface brief and show ip route. From clients: ping 203.0.113.10 and open the URL. Compare a forward and reverse route.

### Common mistakes and troubleshooting

The server needs its gateway even if its local router can ping it. A successful transit ping alone does not prove the return path to staff.

### Reset / cleanup

Save Lab05.pkt before moving to translation. Lab 6 removes the temporary private routes.

<a id="lab-6"></a>

## Packet Tracer Lab 6 | Share an outside address using PAT

### Objective and devices

Share an outside address using PAT. Lab 5 topology. Use a new file copy.

![Topology for this stage](../Diagrams/capstone.png)

| Device / interface | Address or VLAN | Gateway / route |
| --- | --- | --- |
| PC-A / VLAN 10 | DHCP .20-.62 on 192.168.10.0/26 | 192.168.10.1 |
| PC-B / VLAN 20 | DHCP .20-.62 on 192.168.20.0/26 | 192.168.20.1 |
| INTERNAL / S1 Fa0/3 / VLAN 30 | 192.168.30.10/26 | 192.168.30.1 |
| EDGE / Gi0/0.10 | 192.168.10.1/26 | Connected |
| EDGE / Gi0/0.20 | 192.168.20.1/26 | Connected |
| EDGE / Gi0/0.30 | 192.168.30.1/26 | Connected |
| EDGE / Gi0/1 | 198.51.100.2/30 | 198.51.100.1 |
| UPSTREAM / Gi0/0 | 198.51.100.1/30 | Connected |
| UPSTREAM / Gi0/1 | 203.0.113.1/24 | Connected |
| WEB / FastEthernet0 | 203.0.113.10/24 | 203.0.113.1 |

### Build and test

1. Add inside and outside roles and the PAT rule on EDGE as shown.

2. On UPSTREAM remove the temporary private return routes. The two documentation networks remain directly connected.

3. From both client browsers open http://203.0.113.10. Immediately inspect translations on EDGE.

4. Compare the translated source address and port to the original client flows. Ports may vary between attempts.

## Packet Tracer Lab 6 | Configuration and verification

### EDGE overload rule

```text
configure terminal
interface GigabitEthernet0/0.10
 ip nat inside
exit
interface GigabitEthernet0/0.20
 ip nat inside
exit
interface GigabitEthernet0/0.30
 ip nat inside
exit
interface GigabitEthernet0/1
 ip nat outside
exit
access-list 1 permit 192.168.10.0 0.0.0.63
access-list 1 permit 192.168.20.0 0.0.0.63
access-list 1 permit 192.168.30.0 0.0.0.63
ip nat inside source list 1 interface GigabitEthernet0/1 overload
end
```

### UPSTREAM remove temporary routes

```text
configure terminal
no ip route 192.168.10.0 255.255.255.192 198.51.100.2
no ip route 192.168.20.0 255.255.255.192 198.51.100.2
no ip route 192.168.30.0 255.255.255.192 198.51.100.2
end
```

### How it works

The wildcard 0.0.0.63 matches a /26. ACL 1 selects source subnets for translation and is never applied to a port as a filter. overload enables multiple flows to share EDGE Gi0/1's address.

### Expected result

Both clients reach WEB without private return routes on UPSTREAM. EDGE shows their inside sources translated to 198.51.100.2 while the upstream test is active.

### Verify

EDGE: show ip nat translations; show ip nat statistics; show access-lists; show ip route. UPSTREAM: show ip route.

### Common mistakes and troubleshooting

Check direction and that traffic actually exits Gi0/1. Translations may age out; re-trigger a browser request. Device/build support may differ.

### Reset / cleanup

Save Lab06.pkt. Restore the Lab 5 checkpoint for a clean comparison with direct routing.

<a id="lab-7"></a>

## Packet Tracer Lab 7 | Enforce guest access policy

### Objective and devices

Enforce guest access policy. Lab 6 topology and address plan. Copy the saved lab file.

![Topology for this stage](../Diagrams/capstone.png)

| Device / interface | Address or VLAN | Gateway / route |
| --- | --- | --- |
| PC-A / VLAN 10 | DHCP .20-.62 on 192.168.10.0/26 | 192.168.10.1 |
| PC-B / VLAN 20 | DHCP .20-.62 on 192.168.20.0/26 | 192.168.20.1 |
| INTERNAL / S1 Fa0/3 / VLAN 30 | 192.168.30.10/26 | 192.168.30.1 |
| EDGE / Gi0/0.10 | 192.168.10.1/26 | Connected |
| EDGE / Gi0/0.20 | 192.168.20.1/26 | Connected |
| EDGE / Gi0/0.30 | 192.168.30.1/26 | Connected |
| EDGE / Gi0/1 | 198.51.100.2/30 | 198.51.100.1 |
| UPSTREAM / Gi0/0 | 198.51.100.1/30 | Connected |
| UPSTREAM / Gi0/1 | 203.0.113.1/24 | Connected |
| WEB / FastEthernet0 | 203.0.113.10/24 | 203.0.113.1 |

### Build and test

1. Verify staff and guest can open the internal and simulated upstream sites before applying policy.

2. Apply GUEST-IN on EDGE Gi0/0.20 inbound. Preserve the rule order. The inbound DHCP rule allows a client that does not yet have an address.

3. Test guest lookup of intranet.example.test, guest access to http://192.168.30.10, guest access to http://203.0.113.10, and staff access to both sites.

4. Test a guest-to-staff ping, then re-request a guest lease. Record the expected and observed results separately.

## Packet Tracer Lab 7 | Configuration and verification

### EDGE guest inbound policy

```text
configure terminal
ip access-list extended GUEST-IN
 permit udp any eq 68 any eq 67
 permit udp 192.168.20.0 0.0.0.63 host 192.168.30.10 eq 53
 permit tcp 192.168.20.0 0.0.0.63 host 192.168.30.10 eq 53
 deny ip 192.168.20.0 0.0.0.63 192.168.10.0 0.0.0.63
 deny ip 192.168.20.0 0.0.0.63 192.168.30.0 0.0.0.63
 permit ip 192.168.20.0 0.0.0.63 any
exit
interface GigabitEthernet0/0.20
 ip access-group GUEST-IN in
end
```

### How it works

The first matching rule wins. Allow UDP/TCP DNS to the known server before blocking its subnet. Deny traffic to staff and services, then permit other traffic from the guest range. This is a teaching policy; production guest networks also restrict management access and may use stateful controls.

### Expected result

Guest DHCP and DNS work. Guest internal HTTP and guest-to-staff traffic are blocked. Guest upstream HTTP and staff internal HTTP work.

### Verify

EDGE: show access-lists; show ip interface GigabitEthernet0/0.20; show ip nat translations. From PC-B use both allowed and denied tests.

### Common mistakes and troubleshooting

Check the ingress direction and don't add GUEST-IN as the NAT selector. Some Packet Tracer versions simulate ACL counters or GUI responses differently; use packet observation and end-to-end tests.

### Reset / cleanup

Save Lab07.pkt. On a disposable copy remove the binding with no ip access-group GUEST-IN in under Gi0/0.20 to compare policy removal.

<a id="lab-8"></a>

## Packet Tracer Lab 8 | Diagnose controlled configuration faults

### Objective and devices

Diagnose controlled configuration faults. Copy of Lab 7, all devices unchanged. Inject one owned-lab fault at a time.

![Topology for this stage](../Diagrams/capstone.png)

| Device / interface | Address or VLAN | Gateway / route |
| --- | --- | --- |
| PC-A / VLAN 10 | DHCP .20-.62 on 192.168.10.0/26 | 192.168.10.1 |
| PC-B / VLAN 20 | DHCP .20-.62 on 192.168.20.0/26 | 192.168.20.1 |
| INTERNAL / S1 Fa0/3 / VLAN 30 | 192.168.30.10/26 | 192.168.30.1 |
| EDGE / Gi0/0.10 | 192.168.10.1/26 | Connected |
| EDGE / Gi0/0.20 | 192.168.20.1/26 | Connected |
| EDGE / Gi0/0.30 | 192.168.30.1/26 | Connected |
| EDGE / Gi0/1 | 198.51.100.2/30 | 198.51.100.1 |
| UPSTREAM / Gi0/0 | 198.51.100.1/30 | Connected |
| UPSTREAM / Gi0/1 | 203.0.113.1/24 | Connected |
| WEB / FastEthernet0 | 203.0.113.10/24 | 203.0.113.1 |

### Build and test

1. Establish baseline using staff internal HTTP, guest DNS and guest upstream HTTP. Save a clean snapshot.

2. On S1 assign Fa0/2 to VLAN 10 instead of 20. Compare lease and gateway evidence, then restore switchport access vlan 20 and obtain the correct lease.

3. Disable DNS service only on INTERNAL. Compare PC-A browser by IP versus name, then restore DNS and retest using a fresh lookup.

4. On EDGE remove the default route. Compare local and transit reachability with the simulated web path, then restore the route exactly as shown.

## Packet Tracer Lab 8 | Configuration and verification

### Temporary fault and restoration on EDGE

```text
configure terminal
no ip route 0.0.0.0 0.0.0.0 198.51.100.1
end
! Diagnose, then restore
configure terminal
ip route 0.0.0.0 0.0.0.0 198.51.100.1
end
```

### How it works

A lease can outlive a VLAN change. Renewal may yield the wrong pool or fail until the port is restored. Verify Layer 2 placement before the lease. DNS failure can leave IP connectivity intact. Removing the default route interrupts traffic beyond connected networks.

### Expected result

Three independent faults produce distinguishable evidence. All baseline outcomes return after each restore and renew step.

### Verify

S1: show vlan brief. EDGE: show ip route; show ip dhcp binding. Clients: address/gateway review, ping, lookup and HTTP.

### Common mistakes and troubleshooting

Avoid introducing two faults simultaneously. Browser caching can hide a DNS check; test a fresh query and confirm server state.

### Reset / cleanup

Reopen Lab07.pkt if any change is uncertain. Save a separate incident log, not a modified baseline.

<a id="wireshark"></a>

## Practical activity | Read a lab packet capture

A capture file records packets seen on an interface. A display filter narrows the view after capture. Wireshark usually cannot see conversations between two other switch ports without a mirror or authorized shared capture. Packet Tracer Simulation is separate from Wireshark.

### Controlled capture and interpretation

[Wireshark user guide](https://www.wireshark.org/docs/wsug_html_chunked/)

1. Use two Windows/Linux lab endpoints you control on an isolated segment. Identify the correct adapter from its address and recent activity. Select that adapter in Wireshark and start a capture.

2. Ping the lab peer once. Apply arp || icmp. If ARP is cached, start with a freshly attached disposable peer. Identify Ethernet source/destination, any ARP request/reply, and ICMP echo request/reply.

3. If your lab has DNS and HTTP services, request a fresh test name and open your lab web page. Filter dns, then tcp.flags.syn == 1. For a three-way handshake, follow the stream and include the final ACK (the SYN filter alone hides it).

4. Stop the capture and save only if permitted. Note the interface, time, addresses, protocol, expected evidence and result. Close the capture after reviewing it.

### Expected evidence and common mistakes

An echo exchange has corresponding request and reply. ARP may already be cached. DNS can be absent because of caching or encrypted resolution. Select the correct interface and check the display filter before concluding traffic is missing. Avoid sharing raw captures containing unrelated traffic or credentials.

<a id="capstone"></a>

## Final practical lab | Implement a small-business network

Start from an empty file. Use two PC-PT clients, one Catalyst 2960, two 2911 routers and two Server-PT devices. The outside server models an internet service inside Packet Tracer.

![Staff and guest edge with internal DNS and simulated outside web](../Diagrams/capstone.png)

### Addressing plan

| Device / interface | Address or pool | Gateway / route |
| --- | --- | --- |
| PC-A / VLAN 10 | DHCP .20-.62 on 192.168.10.0/26 | 192.168.10.1 |
| PC-B / VLAN 20 | DHCP .20-.62 on 192.168.20.0/26 | 192.168.20.1 |
| INTERNAL / S1 Fa0/3 / VLAN 30 | 192.168.30.10/26 | 192.168.30.1 |
| EDGE / Gi0/0.10 | 192.168.10.1/26 | Connected |
| EDGE / Gi0/0.20 | 192.168.20.1/26 | Connected |
| EDGE / Gi0/0.30 | 192.168.30.1/26 | Connected |
| EDGE / Gi0/1 | 198.51.100.2/30 | 198.51.100.1 |
| UPSTREAM / Gi0/0 | 198.51.100.1/30 | Connected |
| UPSTREAM / Gi0/1 | 203.0.113.1/24 | Connected |
| WEB / FastEthernet0 | 203.0.113.10/24 | 203.0.113.1 |

All three inside subnets use mask 255.255.255.192. Transit uses 255.255.255.252; WEB uses 255.255.255.0. Client DNS is 192.168.30.10. The switch forwards at Layer 2 and needs no management IP for this exercise.

## Final practical lab | Cable and configure the switch

1. Connect PC-A to S1 Fa0/1, PC-B to Fa0/2, and INTERNAL to Fa0/3. Connect S1 Gi0/1 to EDGE Gi0/0. Use straight-through or automatic cable selection.

2. Connect EDGE Gi0/1 to UPSTREAM Gi0/0 and UPSTREAM Gi0/1 to WEB. Use automatic cable selection or crossover for those direct routed links.

3. Apply the S1 configuration. Verify show vlan brief and show interfaces trunk. If the trunk is down while EDGE is unconfigured, enable EDGE Gi0/0 on the next page before retesting.

### Switch S1

```text
enable
configure terminal
hostname S1
vlan 10
 name STAFF
exit
vlan 20
 name GUEST
exit
vlan 30
 name SERVICES
exit
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
exit
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
exit
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
exit
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
end
copy running-config startup-config
```

At a copy prompt, press Enter to accept the destination filename. PortFast is used on endpoint access ports only. The router uplink is explicitly a trunk.

## Final practical lab | Configure the edge and client leases

### Router EDGE

```text
enable
configure terminal
hostname EDGE
interface GigabitEthernet0/0
 no shutdown
exit
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.192
exit
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.192
exit
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.192
end
configure terminal
interface GigabitEthernet0/1
 description Transit-to-UPSTREAM
 ip address 198.51.100.2 255.255.255.252
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 198.51.100.1
end
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.19
ip dhcp excluded-address 192.168.20.1 192.168.20.19
ip dhcp pool STAFF
 network 192.168.10.0 255.255.255.192
 default-router 192.168.10.1
 dns-server 192.168.30.10
exit
ip dhcp pool GUEST
 network 192.168.20.0 255.255.255.192
 default-router 192.168.20.1
 dns-server 192.168.30.10
end
```

802.1Q subinterfaces provide all three inside gateways. The /30 connects to UPSTREAM and gives EDGE a default next hop. The two independent DHCP pools reserve .1-.19 and deliver the same internal DNS address.

Set PC-A and PC-B to DHCP. Set INTERNAL static at 192.168.30.10/26, gateway 192.168.30.1. In Services enable DNS and HTTP, and add A intranet.example.test -> 192.168.30.10.

## Final practical lab | Configure the upstream and PAT

### Router UPSTREAM

```text
enable
configure terminal
hostname UPSTREAM
interface GigabitEthernet0/0
 ip address 198.51.100.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 203.0.113.1 255.255.255.0
 no shutdown
end
```

Configure WEB with 203.0.113.10/24 and gateway 203.0.113.1. Enable HTTP under Services. No private return routes are needed on this fresh upstream router when PAT is active.

### Router EDGE translation

```text
configure terminal
interface GigabitEthernet0/0.10
 ip nat inside
exit
interface GigabitEthernet0/0.20
 ip nat inside
exit
interface GigabitEthernet0/0.30
 ip nat inside
exit
interface GigabitEthernet0/1
 ip nat outside
exit
access-list 1 permit 192.168.10.0 0.0.0.63
access-list 1 permit 192.168.20.0 0.0.0.63
access-list 1 permit 192.168.30.0 0.0.0.63
ip nat inside source list 1 interface GigabitEthernet0/1 overload
end
```

Test the upstream page from PC-A and PC-B. Check show ip route and show ip nat translations on EDGE while traffic is fresh. The address shared by translations is 198.51.100.2. This site is simulated.

## Final practical lab | Apply guest policy and validate

### EDGE guest ACL

```text
configure terminal
ip access-list extended GUEST-IN
 permit udp any eq 68 any eq 67
 permit udp 192.168.20.0 0.0.0.63 host 192.168.30.10 eq 53
 permit tcp 192.168.20.0 0.0.0.63 host 192.168.30.10 eq 53
 deny ip 192.168.20.0 0.0.0.63 192.168.10.0 0.0.0.63
 deny ip 192.168.20.0 0.0.0.63 192.168.30.0 0.0.0.63
 permit ip 192.168.20.0 0.0.0.63 any
exit
interface GigabitEthernet0/0.20
 ip access-group GUEST-IN in
end
```

The two specific DNS allowances precede the internal denies. DHCP is allowed before the guest has a lease. Inbound means packets arriving on EDGE from the guest network.

### Acceptance checks

| Test | Expected | Evidence |
| --- | --- | --- |
| Staff obtains a lease | 192.168.10.20-.62 /26 | ipconfig; show ip dhcp binding |
| Guest obtains a lease | 192.168.20.20-.62 /26 | Inspect client settings and scope |
| Staff opens intranet | HTTP page loads | http://intranet.example.test |
| Guest resolves intranet | A record 192.168.30.10 | nslookup or simulation DNS event |
| Guest opens internal IP | Denied by GUEST-IN | http://192.168.30.10 |
| Guest reaches staff IP | Denied by GUEST-IN | Ping actual staff lease |
| Both browse upstream | Simulated HTTP page loads | http://203.0.113.10 |
| PAT translates sources | Outside IP 198.51.100.2 | show ip nat translations |

Use show access-lists on EDGE and test both successes and denials. If a test fails, isolate link, VLAN, lease, route and policy in order. Save the file; copy it before changing anything for the assessment. After practice, close the isolated simulation or restore its clean saved copy.

<a id="subnet-workbook"></a>

## Study resources | Subnetting practice workbook

### Try before viewing the answer key

Find the interesting octet, calculate the block size and locate the given address. Use ordinary IPv4 broadcast subnet rules unless an exercise specifies a special prefix.

1. 192.168.10.73/26 - Find mask, network, broadcast, first and last host.

2. 192.168.10.199/26 - Find the containing /26 and ordinary usable count.

3. 192.168.20.31/27 - Explain why this address is not a host address for its /27.

4. 192.168.20.35/27 - Find its boundaries and usable host range.

5. 192.168.30.14/28 - Is it an ordinary usable host? Find network and broadcast.

6. 192.168.30.48/28 - Is it a network, usable host or broadcast address?

7. 10.21.15.200/23 - Calculate the network, mask, broadcast and available hosts.

8. 172.16.33.81/20 - Calculate the network and broadcast; identify the interesting octet.

9. 10.40.8.22/30 - Find both usable host addresses.

10. 10.40.8.22/31 - List both endpoints if used as an RFC 3021 point-to-point link.

11. 192.0.2.99/32 - Explain the meaning of this exact route.

12. 192.168.50.0/24 - Split into four equal subnets. List all four boundaries.

13. 192.168.60.0/24 - Reserve the first clean block large enough for 50 hosts plus a gateway, then the next clean block for 25 hosts plus a gateway.

14. 192.168.70.17/29 - Find the mask, network, broadcast and ordinary usable count.

15. 10.0.11.253/22 - Find the network, broadcast and last usable address.

<a id="subnet-key"></a>

## Study resources | Subnetting answer key

1. 192.168.10.64/26 | mask 255.255.255.192 | broadcast 192.168.10.127 | usable 192.168.10.65 through 192.168.10.126 (62).

2. 192.168.10.192/26 | mask 255.255.255.192 | broadcast 192.168.10.255 | usable 192.168.10.193 through 192.168.10.254 (62).

3. 192.168.20.0/27 | mask 255.255.255.224 | broadcast 192.168.20.31 | usable 192.168.20.1 through 192.168.20.30 (30). The given .31 is the broadcast.

4. 192.168.20.32/27 | mask 255.255.255.224 | broadcast 192.168.20.63 | usable 192.168.20.33 through 192.168.20.62 (30).

5. 192.168.30.0/28 | mask 255.255.255.240 | broadcast 192.168.30.15 | usable 192.168.30.1 through 192.168.30.14 (14). The given .14 is usable.

6. 192.168.30.48/28 | mask 255.255.255.240 | broadcast 192.168.30.63 | usable 192.168.30.49 through 192.168.30.62 (14). The given .48 is the network.

7. 10.21.14.0/23 | mask 255.255.254.0 | broadcast 10.21.15.255 | usable 10.21.14.1 through 10.21.15.254 (510).

8. 172.16.32.0/20 | mask 255.255.240.0 | broadcast 172.16.47.255 | usable 172.16.32.1 through 172.16.47.254 (4094). The third octet is the interesting octet, with blocks of 16.

9. 10.40.8.20/30 | mask 255.255.255.252 | broadcast 10.40.8.23 | usable 10.40.8.21 through 10.40.8.22 (2).

10. 10.40.8.22/31 uses 10.40.8.22 and 10.40.8.23 as point-to-point endpoints. There is no directed broadcast on this link.

11. 192.0.2.99/32 matches only 192.0.2.99, with mask 255.255.255.255.

12. Starts and ends: 192.168.50.0-192.168.50.63, 192.168.50.64-192.168.50.127, 192.168.50.128-192.168.50.191, 192.168.50.192-192.168.50.255. Each has 62 ordinary usable hosts.

13. Staff 192.168.60.0/26 (.1-.62, broadcast .63); next free Guest 192.168.60.64/27 (.65-.94, broadcast .95). A /27 cannot fit Staff's 51 addresses; a /27 fits Guest's 26.

14. 192.168.70.16/29 | mask 255.255.255.248 | broadcast 192.168.70.23 | usable 192.168.70.17 through 192.168.70.22 (6).

15. 10.0.8.0/22 | mask 255.255.252.0 | broadcast 10.0.11.255 | usable 10.0.8.1 through 10.0.11.254 (1022).

<a id="troubleshooting"></a>

## Study resources | Troubleshooting scenarios

### 1. One desk has no link light

Check power, adapter and both cable ends; compare with a known-good port and cable. Replace the failed link component; verify negotiated link and gateway reachability.

### 2. Laptop joins Wi-Fi but internet fails

Test local gateway, public path and name resolution separately. If local connectivity is sound, investigate upstream or DNS before changing Wi-Fi.

### 3. Two PCs share an IPv4 address

Compare static settings and ARP mappings; inspect DHCP exclusions. Assign unique addresses; restore reservation/exclusion policy and reconnect clients.

### 4. PC gets 169.254.x.x

Check active NIC, access VLAN, DHCP scope and server path. Restore the missing DHCP path or capacity, then verify the renewed lease.

### 5. New clients fail as a pool fills

Read utilization and active leases; confirm exclusions and reservations. Reclaim legitimately expired leases or resize deliberately; validate a new client.

### 6. One VLAN misses leases after DHCP is moved

Check relay on the client subinterface and server scope for that subnet. Restore relay and return routing; verify correct lease options.

## Study resources | Troubleshooting scenarios

### 7. Wrong mask on a workstation

Compare the prefix with the addressing plan; check on-link assumptions. Correct the mask and test a local peer and a remote subnet.

### 8. Same-subnet traffic works, remote traffic fails

Check default gateway address and arp -a for the next hop. Correct the configured gateway and retest a remote address.

### 9. Workstation gets a staff lease in guest area

Review the switch access port VLAN and lease age. Move the port back to guest VLAN and renew; test policy behavior.

### 10. One VLAN fails across the uplink

Check both allowed VLAN lists, VLAN state and trunk operational mode. Allow the missing VLAN on the intended trunk and verify it is forwarding.

### 11. Native VLAN mismatch warning

Compare both trunk endpoints and determine where untagged traffic is intended. Align the configuration on an authorized lab copy; recheck trunk state.

### 12. Reachable gateways but no inter-VLAN service

Check the destination subnet, server gateway and ACL direction. Restore correct route or policy; retest the permitted service and blocked case.

## Study resources | Troubleshooting scenarios

### 13. App works by IP but fails by name

Query the configured resolver and compare record answer with the intended IP. Fix DNS reachability or data; repeat lookup and application test.

### 14. Users receive an old address after a move

Compare cached answers and TTL at multiple authorized resolvers. Correct authoritative data if wrong; wait for expiration or clear the specific lab cache.

### 15. Only one DNS record returns NXDOMAIN

Ask the appropriate authority or lab service and check the exact name. Add or correct the record, then validate after negative cache expiry.

### 16. Ping succeeds but HTTPS fails

Use Test-NetConnection -Port 443, then test TLS, hostname and application health. Fix the identified service or path issue and confirm browser behavior.

### 17. Ping fails while HTTPS works

Confirm a service request succeeds and check ICMP filtering or policy. Document the difference; preserve intended filtering and use service probes.

### 18. Trace shows stars at an intermediate hop

Check whether later hops and the destination still respond. Treat silent transit responses as inconclusive unless later tests fail too.

## Study resources | Troubleshooting scenarios

### 19. No route to simulated upstream

Inspect transit interface state and the default route; check upstream return path. Restore the missing route and retest using the documented server address.

### 20. PAT table stays empty

Generate fresh inside-to-outside HTTP; inspect roles, ACL 1 and route selection. Correct the mismatched part, repeat the flow and verify a translation.

### 21. Guest loses DNS after policy update

Review ACL order, transport and the exact server address. Put the intended TCP and UDP DNS permits before broader denies and retest.

### 22. Unexpected access after ACL change

Check interface binding, ingress direction and the first matching rule. Restore the intended order; verify both denied and permitted traffic.

### 23. Port responds but web login fails

Check certificate, server name, authentication and application logs. Escalate with transport evidence; confirm a successful application login after fix.

### 24. Intermittent loss during a busy shift

Compare timestamps, interface counters, wireless airtime and affected clients. Fix the confirmed physical or capacity issue and compare repeated measurements.

<a id="interview"></a>

## Study resources | Interview questions and answers

### 1. What is a network link?

A physical or wireless path that connects devices for data transfer.

### 2. How do LAN and WAN differ?

A LAN covers a limited local area. A WAN connects sites over broader geography.

### 3. Can a local printer work when the ISP link fails?

Yes. If the local path and printer still work, traffic can stay on the LAN.

### 4. When is a device a client?

When it requests a service. An endpoint can be a client for one exchange and a server for another.

### 5. What is peer-to-peer sharing?

Endpoints offer or request resources directly without requiring a central serving role in the exchange.

### 6. How does a switch learn a MAC address?

It learns the source MAC on an ingress port in the corresponding VLAN.

### 7. When does a switch flood?

Broadcasts and unknown unicasts may be sent to eligible ports within the VLAN, except the incoming port.

### 8. What does a router do?

It forwards packets between networks based on destination routes and policy.

### 9. What is the practical difference between a hub and switch?

A hub repeats bits to its other ports. A switch learns and selectively forwards known unicasts.

### 10. Can an access point be part of a router?

Yes. A home gateway commonly combines a router, access point, firewall and switch.

## Study resources | Interview questions and answers

### 11. What is the main failure concern in a star?

The central device is shared. Its failure can disconnect all spokes.

### 12. When might a company choose fiber?

For longer runs, required capacity or to avoid a conductive link between sites.

### 13. What does Layer 1 cover?

Signals, media, connectors and physical transmission.

### 14. Which layer handles Ethernet framing?

Data Link, Layer 2.

### 15. What does Ethernet add during encapsulation?

A link header and a frame-check trailer around the carried data.

### 16. What changes when a router forwards to another Ethernet link?

The router creates a new link frame for that hop. The IP hop count limit also decreases.

### 17. What are the four TCP/IP layers?

Application, Transport, Internet and Link.

### 18. What is the TCP handshake?

Client SYN, server SYN-ACK, client ACK. It establishes connection state and synchronizes sequence information.

### 19. Why might a voice application use UDP?

It can tolerate small losses rather than delay real-time audio while waiting for retransmission.

### 20. Does UDP prevent an application from adding reliability?

No. QUIC is an example that adds transport capabilities over UDP.

## Study resources | Interview questions and answers

### 21. How many bits are in IPv4 and IPv6?

IPv4 uses 32; IPv6 uses 128.

### 22. Which 172.x addresses are private?

172.16.0.0 through 172.31.255.255 (172.16.0.0/12).

### 23. Why can a host have several IP addresses?

Interfaces can have multiple addresses or address families and a device can have multiple interfaces.

### 24. What does 169.254.x.x suggest on Windows?

IPv4 link-local self-assignment can follow an unsuccessful DHCP lease. Verify scope, link and DHCP path.

### 25. What do 127.0.0.1 and ::1 have in common?

They are host loopback addresses for IPv4 and IPv6 respectively.

### 26. How many ordinary usable addresses fit in a /26?

62: 2^(32 - 26) minus network and broadcast.

### 27. What subnet contains 192.168.10.73/26?

192.168.10.64/26, broadcast 192.168.10.127.

### 28. Can both /31 addresses be used?

Yes on suitable RFC 3021 point-to-point IPv4 links. Verify platform support.

### 29. What is a /32?

One exact IPv4 address, commonly expressed as a host route.

### 30. What does ARP return for a remote IPv4 destination?

The host resolves its next-hop router; ARP itself resolves local on-link addresses.

## Study resources | Interview questions and answers

### 31. How is the ARP cache different from a switch MAC table?

ARP maps local IPv4 addresses to MACs. A switch maps learned MACs to ports and VLANs.

### 32. What replaces ARP for IPv6 address resolution?

ICMPv6 Neighbor Discovery uses Neighbor Solicitation and Advertisement.

### 33. What does DORA stand for?

Discover, Offer, Request and Acknowledge, the typical first IPv4 lease exchange.

### 34. Why does DHCP need a relay in some designs?

Client broadcasts are local. A relay carries DHCP to a server on a different IP subnet.

### 35. What is scope exhaustion?

A pool has no suitable free leases, so a new client may fail to get an address.

### 36. What is the difference between a DHCP reservation and an exclusion?

A reservation assigns a predictable address to a known client. An exclusion removes a range from ordinary dynamic allocation.

### 37. What does a recursive resolver do when its cache misses?

It follows referrals to an authority or forwards to another resolver, then returns a result.

### 38. What is the difference between A and AAAA?

A stores IPv4. AAAA stores IPv6.

### 39. Why can two resolvers briefly disagree after a record change?

They can have cached results that expire at different times.

### 40. How do NXDOMAIN and a DNS timeout differ?

NXDOMAIN answers that the queried name does not exist. A timeout means no timely response was received.

## Study resources | Interview questions and answers

### 41. Does a destination port alone identify the protocol?

No. Transport and service behavior matter, and ports can be reassigned.

### 42. What transport is used by typical HTTP/3?

QUIC over UDP, commonly destination port 443.

### 43. How does RDP use port 3389?

Direct RDP commonly uses TCP and can also use UDP 3389. Deployment settings matter.

### 44. What differentiates an access port and a trunk?

An access port handles one endpoint VLAN in the basic design. A trunk transports several VLANs.

### 45. What is a native VLAN?

On a typical Cisco 802.1Q trunk it is the VLAN associated with untagged frames. Configure it consistently.

### 46. Why is a routed path needed across VLANs?

Each VLAN is a different Layer 2 domain; IP traffic must cross a Layer 3 interface.

### 47. Which route wins: /24 or default?

The matching /24. Routing chooses the longest matching prefix.

### 48. What is OSPF?

An interior link-state routing protocol that computes routes using a cost metric.

### 49. How can many flows share one public IPv4 address?

PAT tracks flow identifiers and usually translates source ports to separate connections.

### 50. Why is rule order important in an ACL?

The first matching rule normally controls the packet. Put intended narrow exceptions before broad denies.

## Study resources | Interview questions and answers

### 51. What does a VPN protect?

A properly configured VPN protects traffic between tunnel endpoints; security beyond endpoints depends on other controls.

### 52. Is a successful ping proof the website works?

No. ICMP echo success does not establish TCP, TLS or application success.

### 53. What can explain a failed ping to a reachable server?

Filtering, rate limits, ICMP policy or a broken return path can prevent echo replies.

### 54. What controls should accompany guest Wi-Fi?

Separate its VLAN or network, restrict routed access and use suitable wireless security and monitoring.

### 55. What should a fault ticket include?

Scope, observed symptoms and tests, evidence of cause, the change, rollback and post-fix verification.

<a id="commands"></a>

## Study resources | Networking command reference

### ipconfig /all  [Windows]

Inspect active adapter, address, mask, gateway, DHCP and DNS. Expected: Match the lab settings; a disconnected adapter can be skipped.

### ping 192.168.10.1  [Windows]

Test ICMP echo to the staff gateway. Expected: Replies show echo reachability; a timeout has multiple possible causes.

### tracert -d 203.0.113.10  [Windows]

Trace numeric hops inside a matching routed lab. Expected: Edge and transit hops may appear. Silent hops can still forward.

### traceroute -n 203.0.113.10  [Linux/macOS]

Trace hops in a matching isolated topology; probe options differ by OS. Expected: Look for later replies before interpreting a silent intermediate hop.

### nslookup intranet.example.test 192.168.30.10  [Windows]

Query the specified lab resolver from a permitted client. Expected: Expect A 192.168.30.10 if DNS is enabled and the record exists.

### arp -a  [Windows]

Inspect IPv4-to-MAC mappings by interface. Expected: After local traffic expect the relevant local peer or next-hop entry.

### route print -4  [Windows]

Read IPv4 host routes and the default route. Expected: Check network, mask, gateway, interface and metric.

### netstat -ano  [Windows]

Show sockets, numerical addresses and process identifiers. Expected: LISTENING indicates a local TCP listener, not remote reachability.

## Study resources | Networking command reference

### Test-NetConnection www.example.com -Port 443  [PowerShell]

Test TCP 443 in an environment with permitted internet access. Expected: TcpTestSucceeded can be True even if TLS or the application then fails.

### Get-NetIPConfiguration  [PowerShell]

List Windows adapter addresses, DNS and gateways. Expected: Confirm the intended interface and compare with ipconfig.

### ipconfig /renew  [Windows]

Request renewal on DHCP-enabled lab adapters. Expected: Record the lease first. Avoid running on a remote session that could be interrupted.

### show interfaces status  [IOS]

Inspect switch ports and access VLANs at a glance. Expected: Access ports used by endpoints should be in their assigned VLANs.

### show vlan brief  [IOS]

List VLANs and access members. Expected: Fa0/1 staff 10, Fa0/2 guest 20, Fa0/3 services 30 in this course.

### show interfaces trunk  [IOS]

Inspect operational trunks and VLAN allowance. Expected: S1 Gi0/1 should carry VLANs 10, 20 and 30.

### show mac address-table dynamic  [IOS]

Inspect source MAC learning on S1. Expected: After traffic, entries show a learned VLAN and ingress port.

### show ip interface brief  [IOS]

Summarize status and IPv4 interfaces on a router. Expected: Gi0/0 and relevant subinterfaces should be operational.

## Study resources | Networking command reference

### show ip route  [IOS]

Separate connected routes from configured static routes. Expected: EDGE has the three inside subnets and a default via 198.51.100.1.

### show ip dhcp binding  [IOS]

Read allocated leases on EDGE. Expected: Active clients should appear in their own pool ranges.

### show ip dhcp pool  [IOS]

Check pool networks and utilization. Expected: Network, exclusions and available capacity should match the design.

### show ip nat translations  [IOS]

Inspect inside/local and inside/global entries. Expected: Reopen the upstream webpage if a translation has aged out.

### show access-lists  [IOS]

Read filtering rule order and counters where supported. Expected: GUEST-IN includes DHCP, then DNS, then internal deny and final guest permit.

### show ip interface GigabitEthernet0/0.20  [IOS]

Verify policy binding on the guest router subinterface. Expected: Inbound access list should be GUEST-IN.

<a id="ports"></a>

## Study resources | Common ports and protocol variants

These are common deployment defaults. Configuration, product and protocol version may change the transport or endpoint.

| Protocol / application | Transport and port | Notes |
| --- | --- | --- |
| FTP control | TCP 21 | Separate data channel: active mode commonly TCP 20 server source; passive mode uses a negotiated server port. Plain FTP is legacy. |
| SSH / SFTP | TCP 22 | Secure Shell and SSH File Transfer Protocol by default. SFTP is distinct from FTP over TLS. |
| Telnet | TCP 23 | Legacy cleartext remote terminal. Use SSH for ordinary administration. |
| SMTP | TCP 25 | Simple Mail Transfer Protocol for server relay. Client submission commonly TCP 587 (STARTTLS) or TCP 465 (implicit TLS). |
| DNS | UDP/TCP 53 | Domain Name System. TCP also serves larger/fallback queries and zone transfers. DNS over TLS commonly uses TCP 853; DNS over HTTPS normally uses HTTPS. |
| DHCPv4 | UDP 67/68 | Server listens on 67 and client on 68. DHCPv6 uses UDP 547 server/relay and 546 client. |
| HTTP | TCP 80 | Hypertext Transfer Protocol in conventional cleartext deployments. |
| HTTPS | TCP 443 | HTTP over TLS commonly uses TCP 443 for HTTP/1.1 or HTTP/2. HTTP/3 runs over QUIC and commonly uses UDP 443. |

## Study resources | Common ports and protocol variants

Verify transport and service together. ICMP and ARP do not use TCP or UDP ports.

| Protocol / application | Transport and port | Notes |
| --- | --- | --- |
| POP3 / POP3 over TLS | TCP 110 / 995 | Post Office Protocol version 3 retrieves mail. 995 uses implicit TLS. |
| IMAP / IMAP over TLS | TCP 143 / 993 | Internet Message Access Protocol accesses mailboxes. 993 uses implicit TLS. |
| LDAP / LDAP over TLS | TCP 389 / 636 | Lightweight Directory Access Protocol. StartTLS can protect TCP 389; implicit TLS commonly uses TCP 636. Microsoft CLDAP discovery also uses UDP 389. |
| SMB | TCP 445 | Server Message Block direct-hosted file sharing. Legacy NetBIOS transport commonly used TCP 139; SMB over QUIC can use UDP 443 in supported deployments. |
| RDP | TCP/UDP 3389 | Remote Desktop Protocol can use TCP and UDP. Gateway-based deployments may expose a different endpoint. Avoid exposing management services casually. |
| NTP | UDP 123 | Network Time Protocol, common server transport. |
| ICMP and ARP | No TCP/UDP port | Ping uses ICMP echo. ARP operates over the local link. |

<a id="glossary"></a>

## Study resources | Networking glossary

Access port: Switch port assigned to one endpoint VLAN in a conventional setup.

ACL: Access Control List: ordered packet or traffic match rules.

APIPA: Automatic Private IP Addressing: Windows IPv4 link-local configuration.

ARP: Address Resolution Protocol: resolves IPv4 addresses on a link to hardware addresses.

Broadcast: Traffic sent to all recipients in a broadcast domain. IPv4 subnet broadcast uses all host bits set to one.

CIDR: Classless Inter-Domain Routing: represents prefixes with a slash and bit count.

Client: A device or application requesting a service.

Default gateway: Local router used when the chosen route points outside the local link.

DHCP: Dynamic Host Configuration Protocol: distributes addressing and other network settings.

DNS: Domain Name System: distributed lookup service for name records.

DORA: Discover, Offer, Request and Acknowledge, a typical first DHCPv4 lease sequence.

Ethernet: A family of wired network standards for framing and physical transmission.

Firewall: Policy enforcement for network traffic; stateful firewalls also track connection state.

Frame: Link-layer unit that carries data across a local link.

ICMP: Internet Control Message Protocol: control and diagnostic messages, including echo.

Internet Protocol: Addressed packet delivery across connected networks.

IP prefix: The leading bits that identify an address block.

LAN: Local Area Network: connects devices in a limited area.

Lease: Time-limited assignment of network settings to a client.

Loopback: An address or interface that stays within the local system.

MAC: Media Access Control address used for local Ethernet delivery.

Modem: Device that modulates and demodulates signals for a provider access medium.

## Study resources | Networking glossary

NAT: Network Address Translation: changes address information in packets.

NIC: Network Interface Card or controller connecting a host to a link.

Neighbor Discovery: IPv6 mechanism for locating neighbors and routers and checking reachability.

OSI: Open Systems Interconnection: a seven-layer reference model.

OSPF: Open Shortest Path First: interior link-state routing protocol.

PAT: Port Address Translation: maps multiple flows through one or more outside addresses.

PDU: Protocol Data Unit: unit of information exchanged at a layer.

Port: A transport service number, or a physical connector, depending on context.

Recursive resolver: DNS server that obtains or forwards a query on behalf of a client and returns the result.

Router: Device forwarding packets between networks using a routing table.

Scope: A DHCP range plus its configuration rules and options.

Segment: A TCP unit carrying a header and possibly data; also used generically for part of a network.

Subnet: An IP address block defined by a network prefix.

Switch: Device that forwards local frames based on learned link-layer addresses.

TCP: Transmission Control Protocol: reliable ordered byte-stream transport.

Trunk: Link configured to carry traffic for multiple VLANs.

TTL: Time to Live. DNS uses seconds of cache lifetime; the IPv4 header uses a hop-limiting field.

UDP: User Datagram Protocol: connectionless datagram transport.

VLAN: Virtual Local Area Network: logical Layer 2 broadcast domain.

VPN: Virtual Private Network: protected connectivity over a shared or untrusted network when securely configured.

WAN: Wide Area Network: connects networks or sites across a broad area.

WLAN: Wireless Local Area Network: local network access over radio.

<a id="assessment"></a>

## Assessment | Final assessment

### Scenario

A small company needs staff and guest networks, an internal name and web service, and a simulated outside service. Build the capstone, then inject one fault in a disposable copy and document how you found and corrected it.

### Scoring / 30 points

| Evidence | Points | How to earn credit |
| --- | --- | --- |
| Topology and addressing | 6 | All links and table entries match the design; no duplicate IPs. |
| VLANs and routing | 6 | Correct access ports and trunk; local gateways and upstream routing work. |
| DHCP and DNS | 6 | Both pools lease correct options; the internal A record answers. |
| PAT and guest policy | 8 | Both clients reach the simulated site; translations visible; guest deny and allow tests pass. |
| Troubleshooting record | 4 | Present baseline, fault, evidence, fix, rollback and post-fix check. |

### Short answer and practical checks

1. Calculate the host range and broadcast of 192.168.20.0/26. Explain why addresses .1-.19 are excluded from the dynamic pool.

2. Explain why a guest browser can resolve the intranet name yet fail to open the internal web page.

3. Show which route EDGE uses for 203.0.113.10, then show the corresponding translation.

Answer guide: .1-.62 ordinary usable and .63 broadcast. The exclusion reserves room for infrastructure. DNS is explicitly permitted, but TCP to the services subnet is denied. The default route points to 198.51.100.1 and PAT uses 198.51.100.2.

<a id="checklist"></a>

## Assessment | Learning and validation checklists

### 15-day learning checklist

- Day 01 | Draw and label a LAN, WLAN and WAN.

- Day 02 | Trace a path through the interface, switch, router and firewall.

- Day 03 | Compare the four topologies and choose a medium for a link.

- Day 04 | Identify the seven OSI layers and explain encapsulation.

- Day 05 | Identify a TCP handshake and a UDP exchange.

- Day 06 | Read IPv4/IPv6 addresses, scope and prefixes.

- Day 07 | Calculate a subnet and explain /31 and /32.

- Day 08 | Distinguish IPv4 ARP, switch learning and IPv6 Neighbor Discovery.

- Day 09 | Read a DHCP lease and check pool, scope and relay logic.

- Day 10 | Resolve a name and explain recursion, referrals and caching.

- Day 11 | Match a service, port and transport.

- Day 12 | Verify VLAN access ports, trunk and inter-VLAN path.

- Day 13 | Explain default routing and verify PAT.

- Day 14 | Verify an allowed and blocked flow and explain defense in depth.

- Day 15 | Record an incident with cause, change, verification and rollback.

### Lab validation checklist

- Record Packet Tracer build, device models, addresses and names before testing.

- Verify switch ports, subinterfaces, lease options and simulated HTTP.

- Verify intended guest access and denial; document actual outcomes and any unsupported commands.

- Save a clean checkpoint, capture evidence and keep fault copies separate.

<a id="references"></a>

## Study resources | Official and companion resources

[1. Cisco networking fundamentals](https://www.cisco.com/site/us/en/learn/topics/networking/what-is-computer-networking.html)

[2. ITU-T X.200 OSI model](https://www.itu.int/rec/T-REC-X.200)

[3. Cisco IPv4 subnetting](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-3.html)

[4. RFC 2131: DHCP](https://www.rfc-editor.org/rfc/rfc2131)

[5. RFC 1122: Internet layers](https://www.rfc-editor.org/rfc/rfc1122)

[6. RFC 9293: TCP](https://www.rfc-editor.org/rfc/rfc9293)

[7. RFC 768: UDP](https://www.rfc-editor.org/rfc/rfc768)

[8. RFC 8200: IPv6](https://www.rfc-editor.org/rfc/rfc8200)

[9. RFC 1918: private IPv4](https://www.rfc-editor.org/rfc/rfc1918)

[10. RFC 3927: IPv4 link-local](https://www.rfc-editor.org/rfc/rfc3927)

[11. RFC 4632: CIDR](https://www.rfc-editor.org/rfc/rfc4632)

[12. RFC 3021: /31 point-to-point](https://www.rfc-editor.org/rfc/rfc3021)

[13. RFC 826: ARP](https://www.rfc-editor.org/rfc/rfc826)

[14. RFC 4861: IPv6 Neighbor Discovery](https://www.rfc-editor.org/rfc/rfc4861)

[15. RFC 1034: DNS concepts](https://www.rfc-editor.org/rfc/rfc1034)

[16. RFC 1035: DNS implementation](https://www.rfc-editor.org/rfc/rfc1035)

[17. RFC 9114: HTTP/3 over QUIC](https://www.rfc-editor.org/rfc/rfc9114)

[18. Microsoft RDP ports](https://learn.microsoft.com/en-us/troubleshoot/windows-server/remote/ports-used-by-rds)

## Study resources | Official and companion resources

[19. IANA service and port registry](https://www.iana.org/assignments/service-names-port-numbers)

[20. Cisco inter-VLAN routing](https://www.cisco.com/c/en/us/support/docs/lan-switching/inter-vlan-routing/14976-50.html)

[21. RFC 2328: OSPFv2](https://www.rfc-editor.org/rfc/rfc2328)

[22. RFC 3022: NAT and NAPT](https://www.rfc-editor.org/rfc/rfc3022)

[23. RFC 5737: IPv4 documentation ranges](https://www.rfc-editor.org/rfc/rfc5737)

[24. Cisco IOS NAT configuration](https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/13772-12.html)

[25. Cisco IOS DHCP configuration](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_4_e/configurationguide/b_1524e_consolidated_2960p_2960c_cg/m_1522e_sec_dhcp_2960_cg.html)

[26. Cisco Catalyst 2960 commands and ACLs](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/command/reference/2960_cr/cli1.html)

[27. Microsoft Windows TCP/IP troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/troubleshoot-tcp-ip-communication-guidance)

[28. Microsoft Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)

[29. Wireshark user guide](https://www.wireshark.org/docs/wsug_html_chunked/)

[30. Cisco Packet Tracer download hub](https://www.netacad.com/resources/lab-downloads)

[31. Cisco Packet Tracer installation instructions](https://www.netacad.com/skillsforall/files/Cisco_Packet_Tracer_Download_and_Installation_Instructions.pdf)

[32. Learn Active Directory in 15 Days](https://github.com/nisarnis-prog/Learn-Active-Directory-in-15-Days)

[33. Companion DHCP Server guide](https://github.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/blob/main/Bonus-01-DHCP-Server/README.md)

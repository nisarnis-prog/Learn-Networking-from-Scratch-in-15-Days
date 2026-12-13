# 15-day visual learning guide

Prepared by Nisar Muhammad · @nisarmohammed

## Day 01 | What Is Computer Networking?

![Day 01 poster](../Posters/Day_01.png)

### Learning objectives

Identify local and wide-area networks and distinguish two ways devices share resources.

### Practical exercise

1. Draw a laptop and phone attached to the same home Wi-Fi router. Draw an office PC and server attached to a switch.

2. Draw a router at each office edge and a WAN link between the routers. Label the office segments LAN and the wireless home access WLAN.

3. Open Packet Tracer and complete Lab 1. Establish the physical links before configuring addresses.

### Expected result

Both lab PCs have active links to the switch. On the drawing, the local file exchange stays local and the interoffice line crosses a WAN.

### Knowledge check

Which device is the server when a PC opens a file from a central share? Which links belong to the local network?

## Day 02 | Networking Devices Explained

![Day 02 poster](../Posters/Day_02.png)

### Learning objectives

Explain interface, switching, routing, security and access roles along a packet path.

### Practical exercise

1. In the Lab 1 topology, identify the two NICs and trace paths through the switch.

2. Generate a ping, then run show mac address-table dynamic on S1 in privileged EXEC mode.

3. Sketch where an access point, router and modem would attach if the lab gained an upstream connection.

### Expected result

After traffic, the switch can learn the PCs' source addresses on their respective ports. No router is needed for two hosts on a single subnet.

### Knowledge check

Which device makes the next-hop decision for a remote destination? How does a switch learn a local address?

## Day 03 | Network Topologies and Cables

![Day 03 poster](../Posters/Day_03.png)

### Learning objectives

Compare layouts and choose links for realistic constraints.

### Practical exercise

1. Build the Lab 1 star or add a third PC with a free switch port. Ping between two original PCs first.

2. Disconnect exactly one PC link in the simulator. Test from the remaining pair if a third PC is present.

3. Reconnect the cable and record which endpoints lost and regained access. Predict the impact of removing the central switch.

### Expected result

One disconnected cable affects its endpoint. Removing the central switch affects all attached endpoints.

### Knowledge check

Why might fiber be preferable between buildings? Which topology uses a single shared backbone?

## Day 04 | Understanding the OSI Model

![Day 04 poster](../Posters/Day_04.png)

### Learning objectives

Describe seven layers and use them to narrow down a fault.

### Practical exercise

1. In Lab 1 switch to Simulation mode, select Address Resolution Protocol and Internet Control Message Protocol events, and ping a peer.

2. Use Capture/Forward. Open a packet event and locate its Ethernet and IP fields when shown. Compare the initial address-resolution event with the ping.

3. Save a separate copy. Disconnect one endpoint and rerun the test. Reconnect it and retest.

### Expected result

The frame contains local link addresses. The IP packet contains source and destination IP addresses. A disconnected link interrupts delivery before those addresses matter.

### Knowledge check

Which layer forwards packets? What does Ethernet add around the packet?

## Day 05 | Understanding TCP/IP

![Day 05 poster](../Posters/Day_05.png)

### Learning objectives

Map the Internet suite and recognize TCP setup and UDP delivery.

### Practical exercise

1. Open the Services topology in Lab 4 and enable its HTTP service. In Simulation, filter TCP, HTTP and DNS.

2. Browse by server IP; note the TCP handshake. Then browse by a fresh name backed by the local DNS record.

3. Open event details and look for the TCP flags and a DNS query using UDP. On a real authorized lab, use the Wireshark exercise.

### Expected result

The TCP sequence shows a client SYN, a server SYN-ACK and a client ACK. A small DNS query normally uses UDP in this exercise.

### Knowledge check

Which protocol has a byte stream? Which layer forwards IP packets?

## Day 06 | Understanding IP Addresses

![Day 06 poster](../Posters/Day_06.png)

### Learning objectives

Read addresses and prefixes and distinguish common address scopes.

### Practical exercise

1. On Lab 1 PC-A use Desktop > IP Configuration and enter 192.168.10.11 with mask 255.255.255.192.

2. Set PC-B to 192.168.10.12 with the same mask. Leave gateway and DNS blank in this local-only lab.

3. Ping PC-B from PC-A. On Windows use ipconfig /all to identify the active adapter without changing settings.

### Expected result

The two lab PCs can communicate on a shared subnet. A local-only lab can work without a gateway.

### Knowledge check

Why can two isolated businesses both use 192.168.10.11? What is ::1?

## Day 07 | Subnet Masks and Subnetting

![Day 07 poster](../Posters/Day_07.png)

### Learning objectives

Calculate network, broadcast and usable range using bits and block boundaries.

### Practical exercise

1. Convert 192 and 73 to binary. Apply a bitwise AND to 11000000 and 01001001 to get 01000000 (64).

2. Write all four /26 block starts and the last address in each. Add one to the start and subtract one from the end for usable hosts.

3. Follow Lab 2 to configure hosts on two distinct /26 blocks. Work the separate subnet workbook before opening the key.

### Expected result

The AND result matches the block-range method. The first correct host in the selected block is .65 and the last is .126.

### Knowledge check

Which block contains .199/26? How many ordinary usable addresses does a /27 have?

## Day 08 | MAC Addresses and ARP

![Day 08 poster](../Posters/Day_08.png)

### Learning objectives

Distinguish local delivery, address resolution and switch forwarding state.

### Practical exercise

1. On the two-PC lab switch to Simulation mode and filter ARP and ICMP. Start with new PCs or a fresh topology to avoid cached mappings.

2. Ping PC-B from PC-A. Observe the broadcast request, owner response and subsequent ICMP frames.

3. On Windows run arp -a on an authorized lab adapter. On S1 use show mac address-table dynamic.

### Expected result

The host table maps IPv4 addresses to MACs. The switch table maps learned MACs to ports in a VLAN.

### Knowledge check

Whose MAC is needed to send to a remote subnet? What mechanism does IPv6 use?

## Day 09 | Understanding DHCP

![Day 09 poster](../Posters/Day_09.png)

### Learning objectives

Describe lease allocation and diagnose basic configuration failures.

### Practical exercise

1. Open Lab 4 where the edge router provides DHCP and the server provides DNS.

2. Select DHCP for the staff PC. Record address, mask, default gateway and DNS address from the client.

3. Run show ip dhcp binding and show ip dhcp pool. Filter DHCP in Simulation to observe first allocation.

### Expected result

The staff client receives a free address between 192.168.10.20 and .62, gateway .1, and DNS 192.168.30.10.

### Knowledge check

Which settings may a lease supply? Why is relay needed with a separate server subnet?

## Day 10 | Understanding DNS

![Day 10 poster](../Posters/Day_10.png)

### Learning objectives

Follow recursive resolution, read common records and test a resolver.

### Practical exercise

1. In Lab 4 enable DNS on Server-PT and add an A record for intranet.example.test at 192.168.30.10.

2. From a staff client, run nslookup intranet.example.test or use the browser if that Packet Tracer build lacks nslookup.

3. On Windows compare nslookup www.example.com with an authorized query to your intended resolver. Record the resolver and any error separately.

### Expected result

The lab record returns 192.168.30.10. Removing only the record can break lookup while a browser by IP still connects.

### Knowledge check

Who issues the .com referral? Which record points to IPv6?

## Day 11 | Ports and Network Protocols

![Day 11 poster](../Posters/Day_11.png)

### Learning objectives

Match a network service to its transport and distinguish path from application health.

### Practical exercise

1. On Windows PowerShell run Test-NetConnection www.example.com -Port 443 if your environment allows internet access.

2. Record RemoteAddress, RemotePort and TcpTestSucceeded. Compare it with a browser result. In Packet Tracer use the client web browser and the lab's HTTP server.

3. Read the service ports table and identify a client source port in an authorized Wireshark capture.

### Expected result

TCP success means the transport connection reached the endpoint. Browser success also requires working name resolution, protocol negotiation and application behavior.

### Knowledge check

What is the typical HTTPS TCP port? What does HTTP/3 usually use instead?

## Day 12 | Understanding VLANs

![Day 12 poster](../Posters/Day_12.png)

### Learning objectives

Use VLANs to segment a switch, carry traffic on a trunk and route between VLANs.

### Practical exercise

1. Build Lab 3. Put PC-A and PC-B in VLANs 10 and 20 and set static addresses and gateways.

2. Test connectivity before routing is configured. Configure S1 trunk and the R1 subinterfaces, then repeat.

3. Run show vlan brief, show interfaces trunk and show ip interface brief. Compare access VLAN numbers to the addressing table.

### Expected result

Each PC first needs a gateway reachable on its own VLAN. The router can then forward permitted traffic between VLANs.

### Knowledge check

Why can two devices on the same switch need a router to talk? What is tagged on the trunk?

## Day 13 | Routing, Default Gateway and NAT

![Day 13 poster](../Posters/Day_13.png)

### Learning objectives

Follow the next hop and explain static routing, OSPF and PAT.

### Practical exercise

1. Build the transit and upstream server from Lab 5. Test using static routes before enabling PAT.

2. Apply Lab 6's inside/outside assignments and translation rule. Open HTTP from two inside clients to 203.0.113.10.

3. Inspect show ip route, show ip nat translations and show ip nat statistics. Compare inside local and inside global.

### Expected result

The clients can reach the simulated upstream web service. Their translated inside global IPv4 is 198.51.100.2. The actual allocated ports can vary.

### Knowledge check

Which route wins between a matching /24 and /0? How can two clients share one translated IPv4?

## Day 14 | Network Security Fundamentals

![Day 14 poster](../Posters/Day_14.png)

### Learning objectives

Apply segmentation, access policy, encrypted access and secure management.

### Practical exercise

1. Save a copy of Lab 6. Apply the guest ACL from Lab 7 inbound on the guest subinterface.

2. Try staff intranet HTTP, guest DNS, guest intranet HTTP and guest external HTTP. Record each expected permit or denial.

3. Inspect show access-lists and show ip interface gigabitEthernet0/0.20. Compare the rule order to the intended policy.

### Expected result

Only the guest's approved DNS exception reaches the internal DNS address from VLAN 20. Guest intranet HTTP fails while staff intranet and guest upstream HTTP work.

### Knowledge check

Why put DNS permits before a broader destination deny? Does a VLAN alone regulate routed traffic?

## Day 15 | Network Troubleshooting

![Day 15 poster](../Posters/Day_15.png)

### Learning objectives

Test from link to application, interpret results and verify a fix.

### Practical exercise

1. Run ipconfig /all and ping your known lab gateway. Test a permitted remote address and compare it with the same service by name.

2. Run Test-NetConnection www.example.com -Port 443 in Windows PowerShell where external testing is allowed. Read TcpTestSucceeded and document any DNS error separately.

3. Use Lab 8 fault drills and the Wireshark activity. Restore one fault at a time and repeat both the original failed test and a known-good check.

### Expected result

Your ticket explains the symptom, affected scope, observed evidence, cause, change, rollback and the result of both checks.

### Knowledge check

What can a successful ping prove? How do you test the suspected service?

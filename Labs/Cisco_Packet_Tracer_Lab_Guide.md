# Cisco Packet Tracer lab guide

Prepared by Nisar Muhammad · @nisarmohammed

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

### Packet Tracer Lab 1 | Build and verify a basic LAN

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

### Packet Tracer Lab 1 | Configuration and verification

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

### Packet Tracer Lab 2 | Observe two IPv4 subnets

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

### Packet Tracer Lab 2 | Configuration and verification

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

### Packet Tracer Lab 3 | Create VLANs and inter-VLAN routing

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

### Packet Tracer Lab 3 | Device configuration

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

### Packet Tracer Lab 3 | Verify and reset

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

### Packet Tracer Lab 4 | Enable DHCP and internal DNS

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

### Packet Tracer Lab 4 | Configuration and verification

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

### Packet Tracer Lab 5 | Route to a simulated upstream network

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

### Packet Tracer Lab 5 | Device configuration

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

### Packet Tracer Lab 5 | Verify and reset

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

### Packet Tracer Lab 6 | Share an outside address using PAT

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

### Packet Tracer Lab 6 | Configuration and verification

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

### Packet Tracer Lab 7 | Enforce guest access policy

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

### Packet Tracer Lab 7 | Configuration and verification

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

### Packet Tracer Lab 8 | Diagnose controlled configuration faults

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

### Packet Tracer Lab 8 | Configuration and verification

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

### Practical activity | Read a lab packet capture

A capture file records packets seen on an interface. A display filter narrows the view after capture. Wireshark usually cannot see conversations between two other switch ports without a mirror or authorized shared capture. Packet Tracer Simulation is separate from Wireshark.

### Controlled capture and interpretation

[Wireshark user guide](https://www.wireshark.org/docs/wsug_html_chunked/)

1. Use two Windows/Linux lab endpoints you control on an isolated segment. Identify the correct adapter from its address and recent activity. Select that adapter in Wireshark and start a capture.

2. Ping the lab peer once. Apply arp || icmp. If ARP is cached, start with a freshly attached disposable peer. Identify Ethernet source/destination, any ARP request/reply, and ICMP echo request/reply.

3. If your lab has DNS and HTTP services, request a fresh test name and open your lab web page. Filter dns, then tcp.flags.syn == 1. For a three-way handshake, follow the stream and include the final ACK (the SYN filter alone hides it).

4. Stop the capture and save only if permitted. Note the interface, time, addresses, protocol, expected evidence and result. Close the capture after reviewing it.

### Expected evidence and common mistakes

An echo exchange has corresponding request and reply. ARP may already be cached. DNS can be absent because of caching or encrypted resolution. Select the correct interface and check the display filter before concluding traffic is missing. Avoid sharing raw captures containing unrelated traffic or credentials.

### Final practical lab | Implement a small-business network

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

### Final practical lab | Cable and configure the switch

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

### Final practical lab | Configure the edge and client leases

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

### Final practical lab | Configure the upstream and PAT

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

### Final practical lab | Apply guest policy and validate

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

# Networking interview questions and answers

Prepared by Nisar Muhammad · @nisarmohammed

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

# Networking command reference

Prepared by Nisar Muhammad · @nisarmohammed

| System | Command | Use | Expected evidence |
| --- | --- | --- | --- |
| Windows | ipconfig /all | Inspect active adapter, address, mask, gateway, DHCP and DNS. | Match the lab settings; a disconnected adapter can be skipped. |
| Windows | ping 192.168.10.1 | Test ICMP echo to the staff gateway. | Replies show echo reachability; a timeout has multiple possible causes. |
| Windows | tracert -d 203.0.113.10 | Trace numeric hops inside a matching routed lab. | Edge and transit hops may appear. Silent hops can still forward. |
| Linux/macOS | traceroute -n 203.0.113.10 | Trace hops in a matching isolated topology; probe options differ by OS. | Look for later replies before interpreting a silent intermediate hop. |
| Windows | nslookup intranet.example.test 192.168.30.10 | Query the specified lab resolver from a permitted client. | Expect A 192.168.30.10 if DNS is enabled and the record exists. |
| Windows | arp -a | Inspect IPv4-to-MAC mappings by interface. | After local traffic expect the relevant local peer or next-hop entry. |
| Windows | route print -4 | Read IPv4 host routes and the default route. | Check network, mask, gateway, interface and metric. |
| Windows | netstat -ano | Show sockets, numerical addresses and process identifiers. | LISTENING indicates a local TCP listener, not remote reachability. |
| PowerShell | Test-NetConnection www.example.com -Port 443 | Test TCP 443 in an environment with permitted internet access. | TcpTestSucceeded can be True even if TLS or the application then fails. |
| PowerShell | Get-NetIPConfiguration | List Windows adapter addresses, DNS and gateways. | Confirm the intended interface and compare with ipconfig. |
| Windows | ipconfig /renew | Request renewal on DHCP-enabled lab adapters. | Record the lease first. Avoid running on a remote session that could be interrupted. |
| IOS | show interfaces status | Inspect switch ports and access VLANs at a glance. | Access ports used by endpoints should be in their assigned VLANs. |
| IOS | show vlan brief | List VLANs and access members. | Fa0/1 staff 10, Fa0/2 guest 20, Fa0/3 services 30 in this course. |
| IOS | show interfaces trunk | Inspect operational trunks and VLAN allowance. | S1 Gi0/1 should carry VLANs 10, 20 and 30. |
| IOS | show mac address-table dynamic | Inspect source MAC learning on S1. | After traffic, entries show a learned VLAN and ingress port. |
| IOS | show ip interface brief | Summarize status and IPv4 interfaces on a router. | Gi0/0 and relevant subinterfaces should be operational. |
| IOS | show ip route | Separate connected routes from configured static routes. | EDGE has the three inside subnets and a default via 198.51.100.1. |
| IOS | show ip dhcp binding | Read allocated leases on EDGE. | Active clients should appear in their own pool ranges. |
| IOS | show ip dhcp pool | Check pool networks and utilization. | Network, exclusions and available capacity should match the design. |
| IOS | show ip nat translations | Inspect inside/local and inside/global entries. | Reopen the upstream webpage if a translation has aged out. |
| IOS | show access-lists | Read filtering rule order and counters where supported. | GUEST-IN includes DHCP, then DNS, then internal deny and final guest permit. |
| IOS | show ip interface GigabitEthernet0/0.20 | Verify policy binding on the guest router subinterface. | Inbound access list should be GUEST-IN. |

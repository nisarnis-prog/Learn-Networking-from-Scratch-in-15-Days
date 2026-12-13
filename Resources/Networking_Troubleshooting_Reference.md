# Networking troubleshooting reference

Prepared by Nisar Muhammad · @nisarmohammed

### 1. One desk has no link light

Check: Check power, adapter and both cable ends; compare with a known-good port and cable.

Verify or correct: Replace the failed link component; verify negotiated link and gateway reachability.

### 2. Laptop joins Wi-Fi but internet fails

Check: Test local gateway, public path and name resolution separately.

Verify or correct: If local connectivity is sound, investigate upstream or DNS before changing Wi-Fi.

### 3. Two PCs share an IPv4 address

Check: Compare static settings and ARP mappings; inspect DHCP exclusions.

Verify or correct: Assign unique addresses; restore reservation/exclusion policy and reconnect clients.

### 4. PC gets 169.254.x.x

Check: Check active NIC, access VLAN, DHCP scope and server path.

Verify or correct: Restore the missing DHCP path or capacity, then verify the renewed lease.

### 5. New clients fail as a pool fills

Check: Read utilization and active leases; confirm exclusions and reservations.

Verify or correct: Reclaim legitimately expired leases or resize deliberately; validate a new client.

### 6. One VLAN misses leases after DHCP is moved

Check: Check relay on the client subinterface and server scope for that subnet.

Verify or correct: Restore relay and return routing; verify correct lease options.

### 7. Wrong mask on a workstation

Check: Compare the prefix with the addressing plan; check on-link assumptions.

Verify or correct: Correct the mask and test a local peer and a remote subnet.

### 8. Same-subnet traffic works, remote traffic fails

Check: Check default gateway address and arp -a for the next hop.

Verify or correct: Correct the configured gateway and retest a remote address.

### 9. Workstation gets a staff lease in guest area

Check: Review the switch access port VLAN and lease age.

Verify or correct: Move the port back to guest VLAN and renew; test policy behavior.

### 10. One VLAN fails across the uplink

Check: Check both allowed VLAN lists, VLAN state and trunk operational mode.

Verify or correct: Allow the missing VLAN on the intended trunk and verify it is forwarding.

### 11. Native VLAN mismatch warning

Check: Compare both trunk endpoints and determine where untagged traffic is intended.

Verify or correct: Align the configuration on an authorized lab copy; recheck trunk state.

### 12. Reachable gateways but no inter-VLAN service

Check: Check the destination subnet, server gateway and ACL direction.

Verify or correct: Restore correct route or policy; retest the permitted service and blocked case.

### 13. App works by IP but fails by name

Check: Query the configured resolver and compare record answer with the intended IP.

Verify or correct: Fix DNS reachability or data; repeat lookup and application test.

### 14. Users receive an old address after a move

Check: Compare cached answers and TTL at multiple authorized resolvers.

Verify or correct: Correct authoritative data if wrong; wait for expiration or clear the specific lab cache.

### 15. Only one DNS record returns NXDOMAIN

Check: Ask the appropriate authority or lab service and check the exact name.

Verify or correct: Add or correct the record, then validate after negative cache expiry.

### 16. Ping succeeds but HTTPS fails

Check: Use Test-NetConnection -Port 443, then test TLS, hostname and application health.

Verify or correct: Fix the identified service or path issue and confirm browser behavior.

### 17. Ping fails while HTTPS works

Check: Confirm a service request succeeds and check ICMP filtering or policy.

Verify or correct: Document the difference; preserve intended filtering and use service probes.

### 18. Trace shows stars at an intermediate hop

Check: Check whether later hops and the destination still respond.

Verify or correct: Treat silent transit responses as inconclusive unless later tests fail too.

### 19. No route to simulated upstream

Check: Inspect transit interface state and the default route; check upstream return path.

Verify or correct: Restore the missing route and retest using the documented server address.

### 20. PAT table stays empty

Check: Generate fresh inside-to-outside HTTP; inspect roles, ACL 1 and route selection.

Verify or correct: Correct the mismatched part, repeat the flow and verify a translation.

### 21. Guest loses DNS after policy update

Check: Review ACL order, transport and the exact server address.

Verify or correct: Put the intended TCP and UDP DNS permits before broader denies and retest.

### 22. Unexpected access after ACL change

Check: Check interface binding, ingress direction and the first matching rule.

Verify or correct: Restore the intended order; verify both denied and permitted traffic.

### 23. Port responds but web login fails

Check: Check certificate, server name, authentication and application logs.

Verify or correct: Escalate with transport evidence; confirm a successful application login after fix.

### 24. Intermittent loss during a busy shift

Check: Compare timestamps, interface counters, wireless airtime and affected clients.

Verify or correct: Fix the confirmed physical or capacity issue and compare repeated measurements.

# Subnetting answer key

Prepared by Nisar Muhammad · @nisarmohammed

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

# Common network ports reference

Prepared by Nisar Muhammad · @nisarmohammed

Common deployment defaults; confirm the protocol, transport and product.

| Service | Transport and port | Notes |
| --- | --- | --- |
| FTP control | TCP 21 | Separate data channel: active mode commonly TCP 20 server source; passive mode uses a negotiated server port. Plain FTP is legacy. |
| SSH / SFTP | TCP 22 | Secure Shell and SSH File Transfer Protocol by default. SFTP is distinct from FTP over TLS. |
| Telnet | TCP 23 | Legacy cleartext remote terminal. Use SSH for ordinary administration. |
| SMTP | TCP 25 | Simple Mail Transfer Protocol for server relay. Client submission commonly TCP 587 (STARTTLS) or TCP 465 (implicit TLS). |
| DNS | UDP/TCP 53 | Domain Name System. TCP also serves larger/fallback queries and zone transfers. DNS over TLS commonly uses TCP 853; DNS over HTTPS normally uses HTTPS. |
| DHCPv4 | UDP 67/68 | Server listens on 67 and client on 68. DHCPv6 uses UDP 547 server/relay and 546 client. |
| HTTP | TCP 80 | Hypertext Transfer Protocol in conventional cleartext deployments. |
| HTTPS | TCP 443 | HTTP over TLS commonly uses TCP 443 for HTTP/1.1 or HTTP/2. HTTP/3 runs over QUIC and commonly uses UDP 443. |
| POP3 / POP3 over TLS | TCP 110 / 995 | Post Office Protocol version 3 retrieves mail. 995 uses implicit TLS. |
| IMAP / IMAP over TLS | TCP 143 / 993 | Internet Message Access Protocol accesses mailboxes. 993 uses implicit TLS. |
| LDAP / LDAP over TLS | TCP 389 / 636 | Lightweight Directory Access Protocol. StartTLS can protect TCP 389; implicit TLS commonly uses TCP 636. Microsoft CLDAP discovery also uses UDP 389. |
| SMB | TCP 445 | Server Message Block direct-hosted file sharing. Legacy NetBIOS transport commonly used TCP 139; SMB over QUIC can use UDP 443 in supported deployments. |
| RDP | TCP/UDP 3389 | Remote Desktop Protocol can use TCP and UDP. Gateway-based deployments may expose a different endpoint. Avoid exposing management services casually. |
| NTP | UDP 123 | Network Time Protocol, common server transport. |
| ICMP and ARP | No TCP/UDP port | Ping uses ICMP echo. ARP operates over the local link. |

[IANA service and port registry](https://www.iana.org/assignments/service-names-port-numbers)

[RFC 9114: HTTP/3 over QUIC](https://www.rfc-editor.org/rfc/rfc9114)

[Microsoft RDP ports](https://learn.microsoft.com/en-us/troubleshoot/windows-server/remote/ports-used-by-rds)

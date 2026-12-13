# Networking lab validation checklist

Prepared by Nisar Muhammad · @nisarmohammed

Record date, Packet Tracer version, device models and filename. Expected results below are planning criteria. Record actual results and evidence separately.

- [ ] Staff obtains a lease | Expected: 192.168.10.20-.62 /26 | Verify: ipconfig; show ip dhcp binding | Actual: __________
- [ ] Guest obtains a lease | Expected: 192.168.20.20-.62 /26 | Verify: Inspect client settings and scope | Actual: __________
- [ ] Staff opens intranet | Expected: HTTP page loads | Verify: http://intranet.example.test | Actual: __________
- [ ] Guest resolves intranet | Expected: A record 192.168.30.10 | Verify: nslookup or simulation DNS event | Actual: __________
- [ ] Guest opens internal IP | Expected: Denied by GUEST-IN | Verify: http://192.168.30.10 | Actual: __________
- [ ] Guest reaches staff IP | Expected: Denied by GUEST-IN | Verify: Ping actual staff lease | Actual: __________
- [ ] Both browse upstream | Expected: Simulated HTTP page loads | Verify: http://203.0.113.10 | Actual: __________
- [ ] PAT translates sources | Expected: Outside IP 198.51.100.2 | Verify: show ip nat translations | Actual: __________
- [ ] Verify switch access VLANs 10/20/30 and trunk allow list.
- [ ] Verify default route, server gateway and simulated outside address.
- [ ] Log unsupported commands and alternate evidence.
- [ ] Restore the clean checkpoint after diagnostics.

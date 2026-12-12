# Host settings (set in Packet Tracer GUI)

| Host | Method | IP / mask | Gateway | DNS | Notes |
|---|---|---|---|---|---|
| DNS-SRV | Static | 192.168.10.98 /28 | 192.168.10.97 | n/a | Services → DNS **On**, A record `www.lab.com → 203.0.113.2`. DHCP service **Off** |
| WEB-SRV | Static | 203.0.113.2 /24 | 203.0.113.1 | n/a | HTTP service On (default page) |
| Printer0 | Static | 192.168.10.10 /26 | 192.168.10.1 | n/a | inside Sales exclusion range |
| Printer1 | Static | 192.168.10.74 /27 | 192.168.10.65 | n/a | inside Staff exclusion range |
| PC0 | DHCP | leased 192.168.10.11 | 192.168.10.1 | 192.168.10.98 | |
| PC1 | DHCP | leased 192.168.10.75 | 192.168.10.65 | 192.168.10.98 | |

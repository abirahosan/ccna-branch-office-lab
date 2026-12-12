# Addressing table

| Device | Interface | IP address | Mask | Default gateway | Connected to |
|---|---|---|---|---|---|
| R1 | Gi0/0 | 192.168.10.1 | 255.255.255.192 (/26) | n/a | SALES Fa0/1 |
| R1 | Gi0/1 | 192.168.10.65 | 255.255.255.224 (/27) | n/a | STAFF Fa0/1 |
| R1 | Gi0/2 | 192.168.10.97 | 255.255.255.240 (/28) | n/a | SERVER Fa0/1 |
| R1 | S0/0/0 (DTE) | 198.51.100.2 | 255.255.255.252 (/30) | n/a | ISP S0/0/0 |
| ISP | S0/0/0 (DCE) | 198.51.100.1 | 255.255.255.252 (/30) | n/a | R1 S0/0/0 |
| ISP | Gi0/0 | 203.0.113.1 | 255.255.255.0 (/24) | n/a | SW-INTERNET Fa0/1 |
| DNS-SRV | Fa0 | 192.168.10.98 | 255.255.255.240 | 192.168.10.97 | SERVER Fa0/2 |
| WEB-SRV | Fa0 | 203.0.113.2 | 255.255.255.0 | 203.0.113.1 | SW-INTERNET Fa0/2 |
| Printer0 | Fa0 | 192.168.10.10 | 255.255.255.192 | 192.168.10.1 | SALES Fa0/3 |
| Printer1 | Fa0 | 192.168.10.74 | 255.255.255.224 | 192.168.10.65 | STAFF Fa0/3 |
| PC0 | Fa0 | DHCP (got .11) | 255.255.255.192 | 192.168.10.1 | SALES Fa0/2 |
| PC1 | Fa0 | DHCP (got .75) | 255.255.255.224 | 192.168.10.65 | STAFF Fa0/2 |

## DHCP pools (on R1)
| Pool | Network | Excluded | Leased range | Gateway | DNS |
|---|---|---|---|---|---|
| sales | 192.168.10.0/26 | .1 – .10 | .11 – .62 | 192.168.10.1 | 192.168.10.98 |
| staff | 192.168.10.64/27 | .65 – .74 | .75 – .94 | 192.168.10.65 | 192.168.10.98 |

## Reserved / free space
| Block | Purpose |
|---|---|
| 192.168.10.112/30 | Future WAN link to HQ (Project 4) |
| 192.168.10.116/30, .120/29, .128/25 | Free |

# Project 1: Branch Office Network from Scratch

A small branch office built in Cisco Packet Tracer: VLSM addressing, static routing, a router-based DHCP server, an internal DNS server, and PAT so private hosts can reach a simulated Internet.

Part of my network engineering portfolio (CCNA track). Every config line here was typed and verified by me.

## The problem
A company is opening a branch office. The ISP provides one public WAN link, and the company assigns **192.168.10.0/24** for everything inside the branch. The branch needs:

| Requirement | Detail |
|---|---|
| Sales LAN | 60 hosts, addresses via DHCP |
| Staff LAN | 28 hosts, addresses via DHCP |
| Server LAN | 12 hosts, static IPs, internal DNS server |
| Growth | One /30 reserved for a future link to HQ |
| Internet | Static default route to the ISP; users reach `www.lab.com` by name |

## Topology
![Topology](topology/topology.png)

- **R1**: Cisco 2911 + HWIC-2T, branch edge router (DHCP server, NAT)
- **ISP**: Cisco 2911 + HWIC-2T, provider router (DCE end of the serial link)
- **SALES / STAFF / SERVER / SW-INTERNET**: Cisco 2960 switches
- **DNS-SRV**: internal DNS server · **WEB-SRV**: public web server ("the Internet")
- **PC0, PC1**: DHCP clients · **Printer0, Printer1**: static IPs

## Design

### VLSM plan (largest subnet first)
| Subnet | Hosts needed | Network | Mask | Usable range | Broadcast | Gateway |
|---|---|---|---|---|---|---|
| Sales | 60 | 192.168.10.0/26 | 255.255.255.192 | .1 – .62 | .63 | 192.168.10.1 |
| Staff | 28 | 192.168.10.64/27 | 255.255.255.224 | .65 – .94 | .95 | 192.168.10.65 |
| Servers | 12 | 192.168.10.96/28 | 255.255.255.240 | .97 – .110 | .111 | 192.168.10.97 |
| HQ link (future) | 2 | 192.168.10.112/30 | 255.255.255.252 | .113 – .114 | .115 | n/a |
| Free | | .116/30, .120/29, .128/25 | | | | |

Allocating the largest subnet first keeps every block aligned on a multiple of its own size, so there are no gaps or wasted addresses. 116 of 256 addresses are used, and the largest free block (192.168.10.128/25) leaves room to grow.

Full per-device table: [docs/addressing-table.md](docs/addressing-table.md)

### Outside addressing
WAN and "Internet" addresses use RFC 5737 documentation ranges, so they never clash with real networks:
- WAN R1 ↔ ISP: **198.51.100.0/30** (ISP .1, R1 .2)
- Internet LAN: **203.0.113.0/24** (ISP .1, WEB-SRV .2)

### Services
- **Routing:** R1 has a static default route `0.0.0.0/0 via 198.51.100.1`. The ISP has *no* route to 192.168.10.0/24, as on the real Internet, where private (RFC 1918) addresses are never routed.
- **DHCP:** R1 serves the Sales and Staff pools. The first 10 addresses of each LAN are excluded for gateways and printers.
- **DNS:** DNS-SRV (192.168.10.98) holds an A record `www.lab.com → 203.0.113.2`.
- **Hardening:** proxy ARP disabled on the LAN interfaces (see break-and-fix 1), `service password-encryption`, `enable secret`.
- **NAT/PAT:** R1 translates all inside sources (ACL 1, 192.168.10.0/24) to its WAN IP 198.51.100.2 with `overload`.

## Configs
- [configs/r1.txt](configs/r1.txt)
- [configs/isp.txt](configs/isp.txt)
- [configs/hosts.md](configs/hosts.md) (static IPs of servers and printers)
- Lab file: [topology/project1-branch-office.pkt](topology/project1-branch-office.pkt) (Packet Tracer 9.0)

Passwords are removed from the published configs.

## Verification
| Test | Result | Output |
|---|---|---|
| All R1/ISP interfaces up/up | ✅ | [verification/r1.txt](verification/r1.txt), [verification/isp.txt](verification/isp.txt) |
| Default route installed (`S*`) | ✅ | [verification/r1.txt](verification/r1.txt) |
| PCs get correct IP/mask/gateway/DNS from DHCP | ✅ PC0 .11, PC1 .75 | [verification/clients.txt](verification/clients.txt) |
| `nslookup www.lab.com` → 203.0.113.2 | ✅ | [verification/clients.txt](verification/clients.txt) |
| `ping www.lab.com` from both LANs | ✅ 0% loss, TTL 126 | [verification/clients.txt](verification/clients.txt) |
| `tracert` shows R1 → ISP → WEB-SRV | ✅ 3 hops | [verification/clients.txt](verification/clients.txt) |
| PAT translation visible | ✅ 192.168.10.11:1028 → 198.51.100.2:1028 | [verification/r1.txt](verification/r1.txt) |
| Web page loads in PC browser | ✅ | |

## Break-and-fix scenarios
| # | Symptom | Root cause | Write-up |
|---|---|---|---|
| 1 | Staff Internet half-works, then "could not find host" | DHCP pool hands out the wrong gateway, hidden by proxy ARP | [break-fix/01-wrong-dhcp-gateway.md](break-fix/01-wrong-dhcp-gateway.md) |
| 2 | Sales can't reach the Internet, Staff can | `ip nat inside` missing on Gi0/0 | [break-fix/02-missing-nat-inside.md](break-fix/02-missing-nat-inside.md) |
| 3 | "The website is down!" (it isn't) | DNS service stopped: name resolution fails, IP works | [break-fix/03-dns-down.md](break-fix/03-dns-down.md) |

## What I learned
- **VLSM:** allocate largest first so blocks stay aligned. A broadcast address (like .3 in a /30) can't be assigned to an interface, and IOS rejects it with "Bad mask".
- **Serial links:** the DCE end of the cable provides the clock (`clock rate`). Check which end you have with `show controllers`.
- **Interface states:** *administratively down* = I shut it; *down* = it's on but there's no signal from the other side. A routing change never turns a red link green, because that's a layer 1/2 problem.
- **Reading the routing table:** every up interface adds one C and one L route. `S*` is the default route, the "gateway of last resort".
- **One-way routing:** the ping reached the web server, but the reply to a private address was dropped by the ISP. Routers forward by the destination IP in the packet, not by "who they know".
- **DHCP:** exclusions protect static addresses, and a wrong `default-router` in a pool silently breaks a whole LAN.
- **NAT/PAT:** NAT rewrites the *source* address from private to public. PAT shares one public IP using port numbers (inside local → inside global).
- **Proxy ARP can hide a wrong gateway.** Two IPs with one MAC in `arp -a` gives it away, so I keep proxy ARP off on LAN interfaces.
- **Same error, different causes:** "could not find host" can be a wrong gateway or a DNS outage. Pinging by IP separates them.
- **TTL tells you the hop count:** 128 − 2 routers = 126.
- **Documentation must match the config:** the next engineer trusts the diagram.

## CCNA exam mapping
| Topic | CCNA 200-301 domain |
|---|---|
| IPv4 subnetting / VLSM, private addressing | 1.0 Network Fundamentals |
| Static and default routes, reading the routing table | 3.0 IP Connectivity |
| DHCP server, DNS, NAT/PAT | 4.0 IP Services |
| Device passwords, `service password-encryption`, `enable secret` | 5.0 Security Fundamentals |

## Tools
Cisco Packet Tracer 9.0 · Cisco IOS 15.1 (2911) · 2960 switches

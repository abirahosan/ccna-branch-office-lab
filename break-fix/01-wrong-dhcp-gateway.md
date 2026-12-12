# Break-and-fix 1: wrong DHCP gateway, hidden by proxy ARP

**Break it:** on R1, `ip dhcp pool staff` → `default-router 192.168.10.1` (the Sales gateway), then renew the lease on PC1.

## Symptom (what the user sees)
A Staff user reports: "I have network, but the Internet is unreliable."
- **With proxy ARP on (IOS default):** it *almost* works. The first ping times out, then replies arrive, so the fault is easy to miss.
- **With proxy ARP off:** `Ping request could not find host www.lab.com`. It looks like a DNS failure, but DNS-SRV is fine.

## Commands I used to diagnose + what they showed
**PC1 `ipconfig /all`:** the IP and mask are correct for Staff, but the gateway isn't in PC1's subnet (192.168.10.64/27 = .65 to .94).
```
IPv4 Address....................: 192.168.10.75
Subnet Mask.....................: 255.255.255.224
Default Gateway.................: 192.168.10.1      <-- wrong, belongs to Sales
DHCP Servers....................: 192.168.10.65
```
**PC1 pings:** the local gateway works (same subnet, no gateway needed), and the Internet works only thanks to proxy ARP.
```
C:\>ping 192.168.10.65   -> 4/4 replies
C:\>ping www.lab.com     -> Request timed out, then 3 replies (25% loss)
```
**PC1 `arp -a`:** two IPs share one MAC, so the router was answering for .1 on the Staff LAN.
```
192.168.10.1          0009.7c21.7702        dynamic
192.168.10.65         0009.7c21.7702        dynamic
```
**R1 `show interfaces g0/1 | include address`:** that MAC is R1's Gi0/1.
```
Hardware is CN Gigabit Ethernet, address is 0009.7c21.7702
Internet address is 192.168.10.65/27
```
**R1 `show run | section dhcp`:** the source of the wrong value.
```
ip dhcp pool staff
 network 192.168.10.64 255.255.255.224
 default-router 192.168.10.1
 dns-server 192.168.10.98
```
**Proxy ARP off (`no ip proxy-arp` on Gi0/1) + `arp -d` on PC1:** the hidden fault becomes visible.
```
C:\>ping www.lab.com
Ping request could not find host www.lab.com.
```
DNS-SRV (192.168.10.98) is in another subnet, so even the DNS query needs a working gateway.

## Root cause
The Staff DHCP pool handed out `default-router 192.168.10.1`, an address in the Sales subnet. R1's default proxy ARP answered ARP requests for .1 on Gi0/1 with its own MAC, which masked the misconfiguration.

## Fix
```
ip dhcp pool staff
 no default-router 192.168.10.1
 default-router 192.168.10.65
interface range g0/0 - 2
 no ip proxy-arp
copy run start
```
Then renew the lease on PC1 (Static → DHCP).

## Verification after fix
```
C:\>ping www.lab.com
Pinging 203.0.113.2 with 32 bytes of data:
Reply from 203.0.113.2: bytes=32 time=1ms TTL=126
Reply from 203.0.113.2: bytes=32 time=46ms TTL=126
Reply from 203.0.113.2: bytes=32 time=43ms TTL=126
Reply from 203.0.113.2: bytes=32 time=1ms TTL=126
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

## Lesson / CCNA link
- The gateway is only used for traffic to *other* subnets. A local ping can succeed with a wrong gateway.
- A wrong gateway often shows up as "DNS is broken" when the DNS server is in another subnet. Test by name **and** by IP.
- Proxy ARP lets a router answer ARP for addresses on its other interfaces, so it can hide mistakes. I keep it **off** on the LAN interfaces so faults fail loudly and the router doesn't answer for addresses that aren't on that LAN.
- Troubleshooting order: check the client (`ipconfig /all`, `arp -a`), then the server (`show run | section dhcp`), then renew the lease after the fix.
- CCNA: 4.0 IP Services (DHCP), 1.0 Fundamentals (ARP, default gateway).

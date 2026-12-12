# Break-and-fix 2: Sales can't reach the Internet, Staff can

**Break it:** on R1, `interface g0/0` → `no ip nat inside`.

## Symptom (what the user sees)
Helpdesk ticket: "Sales users have no Internet. Staff users are fine."
- PC0 (Sales): the name still resolves (DNS is internal), but `ping www.lab.com` gives 100% loss.
- PC1 (Staff): Internet works normally.

## Commands I used to diagnose + what they showed
**PC0 ping:** the name resolves to 203.0.113.2, but nothing comes back.
```
C:\>ping www.lab.com
Pinging 203.0.113.2 with 32 bytes of data:
Request timed out. (x4)
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss)
```
**PC0 tracert:** R1 answers, ISP never does.
```
  1   3 ms      17 ms     0 ms      192.168.10.1
  2   *         *         *         Request timed out.
  3   *         *         *         Request timed out.
  ...
```
Hop 2 times out not because the packet died at R1, but because R1 forwarded it **untranslated**. ISP received it, and its "TTL expired" reply was addressed to 192.168.10.11, a private address that ISP has no route to, so the reply was dropped. Same one-way pattern as before NAT was configured.

**R1 `show run | include nat`:** only two `ip nat inside` lines for three LANs.
```
 ip nat inside
 ip nat inside
 ip nat outside
ip nat inside source list 1 interface Serial0/0/0 overload
```
`include` hides the interface names. `show ip nat statistics` (Inside interfaces list) or `show run | section interface` shows which interface is missing: **Gi0/0 (Sales)**.

**R1 `show ip nat translations`:** a TCP entry for 192.168.10.11 was still there from an earlier browser session (TCP translations last 24 h). It was **stale** and didn't prove PC0 worked. Use `clear ip nat translation *` before testing.

## Root cause
Gi0/0 (Sales LAN) was missing `ip nat inside`. NAT only translates traffic that enters an *inside* interface and leaves an *outside* one, so Sales traffic left R1 with its private source address.

## Fix
```
interface g0/0
 ip nat inside
copy run start
```

## Verification after fix
```
C:\>ping www.lab.com            (PC0)
Reply from 203.0.113.2: bytes=32 time=1ms TTL=126
Reply from 203.0.113.2: bytes=32 time=46ms TTL=126
Reply from 203.0.113.2: bytes=32 time=30ms TTL=126
Reply from 203.0.113.2: bytes=32 time=38ms TTL=126
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)

r1#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 198.51.100.2:75   192.168.10.11:75   203.0.113.2:75     203.0.113.2:75
icmp 198.51.100.2:76   192.168.10.11:76   203.0.113.2:76     203.0.113.2:76
icmp 198.51.100.2:77   192.168.10.11:77   203.0.113.2:77     203.0.113.2:77
icmp 198.51.100.2:78   192.168.10.11:78   203.0.113.2:78     203.0.113.2:78
```
New ICMP translations for PC0 (192.168.10.11) prove Sales traffic is being translated again.

## Lesson / CCNA link
- When one LAN fails and another works through the same router, compare the per-interface config. The shared parts (ACL, NAT rule, default route) are probably fine.
- `| include` filters lose context. Use `show ip nat statistics` or `| section` to see which interface a line belongs to.
- A tracert that stops after the first hop doesn't always mean the packet died there. It can mean the *replies* have no way back.
- Clear old translations before testing, or a stale entry can fool you.
- CCNA: 4.0 IP Services (NAT inside/outside, `show ip nat translations`).

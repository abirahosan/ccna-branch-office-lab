# Break-and-fix 3: "The website is down!" (it isn't)

**Break it:** on DNS-SRV, Services → DNS → **Off**.

## Symptom (what the user sees)
Ticket: "Nobody can open www.lab.com. The web server must be down!"
- Browser `http://www.lab.com` → **Host Name Unresolved**
- `ping www.lab.com` → `Ping request could not find host www.lab.com.`

## Commands I used to diagnose + what they showed
| Test (from PC0) | Result | What it proves |
|---|---|---|
| `ping 203.0.113.2` | ✅ 4/4, TTL 126 | routing, NAT and the web server are fine |
| browser `http://203.0.113.2` | ✅ page loads | the website is **not** down |
| `ping 192.168.10.98` | ✅ 4/4, TTL 127 | the DNS **server** is reachable (one router hop, a different subnet) |
| `nslookup www.lab.com` | ❌ timed out | the DNS **service** isn't answering |
| browser `http://www.lab.com` | ❌ Host Name Unresolved | only names fail |

```
C:\>nslookup www.lab.com
Server: [192.168.10.98]
Address:  192.168.10.98
DNS request timed out.
	timeout was 15000 milli seconds.
DNS request timed out.
	timeout was 15000 milli seconds.
DNS request timed out.
	timeout was 15000 milli seconds.

C:\>ping 192.168.10.98
Reply from 192.168.10.98: bytes=32 time<1ms TTL=127   (x4, 0% loss)

C:\>ping 203.0.113.2
Reply from 203.0.113.2: bytes=32 time=27ms TTL=126     (x4, 0% loss)
```

## Root cause
The DNS service on DNS-SRV was turned off. The host and the network path were fine. The failure is at the application layer (layer 7).

## Fix
DNS-SRV → Services → DNS → **On** (the A record `www.lab.com → 203.0.113.2` was still there).

## Verification after fix
```
C:\>nslookup www.lab.com
Server: [192.168.10.98]
Address:  192.168.10.98
Non-authoritative answer:
Name:   www.lab.com
Address:   203.0.113.2
```
Browser `http://www.lab.com` loads the Cisco Packet Tracer page.

## Lesson / CCNA link
- "The website is down" is a user's guess, not a diagnosis. Test bottom-up: IP reachability first, then the service.
- **Same error, two causes:** "could not find host" appeared in scenario 1 (wrong gateway) too. The test that separates them is **ping by IP**:
  - wrong gateway → `ping 192.168.10.98` and `ping 203.0.113.2` **fail** (network problem)
  - DNS service down → both **succeed** (service problem)
- TTL tells you hops: 127 = one router away, so DNS-SRV is in another subnet, not the same LAN.
- CCNA: 4.0 IP Services (DNS), troubleshooting methodology (bottom-up, divide and conquer).

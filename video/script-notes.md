# Video 1 notes: "Building a branch office network from scratch"

For Video Studio. Source: Project 1. Type: project walkthrough. Target: 8–12 min.

## Hook (0:00–0:30)
"A new office opens. One cable from the ISP, one private /24, and 60 people who want Wi-Fi by Monday. Let's build it from an empty Packet Tracer canvas, and break it on purpose."

## 1. The requirements (0:30–1:30)
- Show the requirements table: Sales 60, Staff 28, Servers 12, a /30 reserved for HQ.
- Show the topology screenshot.

## 2. VLSM on paper (1:30–3:30)
- Why largest first: alignment, using the /26 boundaries (.0, .64, .128, .192).
- Quick formula: hosts = 2^h − 2; mask last octet = 256 − block size.
- The trap: the 140 leftover addresses are not one subnet (.116/30, .120/29, .128/25).

## 3. Build and cable (3:30–4:30)
- Why a 2911 and not a 2811 (count the ports!). The HWIC-2T needs the power off.
- DCE vs DTE: the clock icon. In the real world the provider side gives the clock.

## 4. Routing, and the ping that fails (4:30–6:30)
- R1: interfaces + default route. ISP: no route to 192.168.x.x.
- Demo: the ping fails. Walk the packet: the reply is addressed to a private IP, so the ISP drops it.
- Letter analogy: "Room 11" has no street address.

## 5. DHCP and DNS (6:30–8:00)
- Exclusions for gateways and printers. PC0 gets .11, which proves the exclusion works.
- My real mistake: Staff pool with gateway .1 instead of .65. Show the symptom.
- nslookup works even before NAT, because DNS is inside.

## 6. NAT/PAT (8:00–9:30)
- 3 questions: inside, outside, who gets translated (ACL + wildcard).
- `show ip nat translations`: inside local vs inside global, the port number = the "overload".
- Ping works, the browser loads www.lab.com. TTL 126 = 2 routers.

## 7. Break it (9:30–11:00)
- Quick montage of the 3 break-and-fix scenarios (symptom → command → cause).

## Outro (11:00–11:30)
- What I learned (3 bullets). CCNA domains covered. Next video: VLANs (Project 2).

## B-roll / screenshots to capture
- Empty canvas → finished topology (time-lapse)
- Red links turning green after `no shutdown`
- The failed ping in the PDU list, then the successful one
- The NAT translation table
- Simulation mode: the packet header showing the source IP before and after R1

## English practice phrases
- "The reply is dropped because the ISP has no route back to a private address."
- "NAT rewrites the source address from private to public."
- "Administratively down means I shut it; down means there's no signal."

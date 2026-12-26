# Day 8 Challenge Lab: Configuring IPv4 Addresses

Follow-up to Jeremy's IT Lab Day 8 (IPv4 Addressing Part 2). Build it in Cisco Packet Tracer.

## Topology

```
 PC1 ──┐                                              ┌── PC3
       │                                              │
 10.10.10.0/24                                  172.16.20.0/24
       │                                              │
 PC2 ──┴── SW1 ──── R1 ────── 192.168.100.0/30 ────── R2 ──── SW2 ──┴── PC4
                 G0/0  G0/1                     G0/1  G0/0
```

Detailed view:

```
        PC1                                                        PC3
         |F0                                                        |F0
         |                                                          |
      F0/1|                                                      F0/1|
        [SW1]                                                     [SW2]
      F0/2|                                                      F0/2|
         |                                                          |
         |F0                                                        |F0
        PC2                                                        PC4

      SW1 F0/24 ── G0/0 [R1] G0/1 ═══ /30 link ═══ G0/1 [R2] G0/0 ── F0/24 SW2
```

| Device | Connected to |
|---|---|
| PC1 | SW1 F0/1 |
| PC2 | SW1 F0/2 |
| SW1 | R1 G0/0 (via F0/24) |
| R1 | R2 G0/1 |
| R2 | SW2 F0/24 (via G0/0) |
| PC3 | SW2 F0/1 |
| PC4 | SW2 F0/2 |

## Addressing Plan

| Network | Address | Class |
|---|---|---|
| LAN A (R1-SW1) | 10.10.10.0/24 | A |
| LAN B (R2-SW2) | 172.16.20.0/24 | B |
| Link R1-R2 | 192.168.100.0/30 | C |

## Tasks

1. On paper, identify the class, default mask, network address, broadcast address and usable host range for each network.
2. Give each router LAN interface the first usable address in its network (this is the default gateway).
3. Give R1 the first usable address on the R1-R2 link and R2 the second.
4. Assign PC1-PC4 static IPs with the correct mask and gateway.
5. Run `no shutdown` on every interface and add a `description` to each.
6. Verify with `show ip interface brief`, `show interfaces` and `show running-config`.
7. Ping: PC1 to PC2, PC1 to its gateway, R1 to R2.

## Challenge Questions

- [ ] Why can PC1 not ping PC3? (Hint: no routes to remote networks yet; static routing is Day 11.)
- [ ] Which addresses in the /30 are network and broadcast, and how many hosts does a /30 allow?
- [ ] Put PC2 outside 10.10.10.0/24 with the same mask. What happens and why?
- [ ] Give PC1 the wrong mask (255.255.0.0). What breaks?
- [ ] Give two devices the same IP. What does Packet Tracer show?

## Bonus

- [ ] Re-address LAN A as 10.10.10.0/25 and work out the new usable range and broadcast.
- [ ] Add a third router interface with a new, non-overlapping network.

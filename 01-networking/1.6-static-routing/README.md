# Lab 1.6: Static routing

**Date:** 2026-12-31 | **Time spent:** 1 h | **Tools:** Cisco Packet Tracer
**Skills:** IPv4 static routing, floating static routes, default routes, longest prefix match, administrative distance, Cisco IOS CLI, troubleshooting

## Goal

Connect three routers with network, default, host and floating static routes, and prove which route the router picks and what happens when a link fails.

## Topology

```
              PC1
               |
               R1 ---------------- R3 --- SW1 --- PC3, Server
                 \                /
                  \              /
                   ----- R2 -----
                          |
                         PC2        (R2 Loopback0 = simulated internet)
```

| Router | G0/0 (LAN, /24) | G0/1 (/30) | G0/2 (/30) |
| --- | --- | --- | --- |
| R1 | 192.168.1.1 | 10.0.12.1 to R2 | 10.0.13.1 to R3 |
| R2 | 192.168.2.1 | 10.0.12.2 to R1 | 10.0.23.1 to R3 |
| R3 | 192.168.3.1 | 10.0.13.2 to R1 | 10.0.23.2 to R2 |

R2 also has Loopback0, 203.0.113.1/24, standing in for the internet (203.0.113.0/24 is reserved for documentation, not a real public address).

| Host | Address | Gateway |
| --- | --- | --- |
| PC1 | 192.168.1.10 | 192.168.1.1 |
| PC2 | 192.168.2.10 | 192.168.2.1 |
| PC3 | 192.168.3.10 | 192.168.3.1 |
| Server | 192.168.3.100 | 192.168.3.1 |

## Build steps

1. Addressed all router ports and hosts, and confirmed R1 could ping both neighbors.
2. Added network routes on every router so each LAN can reach the other two. On R1:
   ```
   ip route 192.168.2.0 255.255.255.0 10.0.12.2
   ip route 192.168.3.0 255.255.255.0 10.0.13.2
   ```
3. Added floating static routes (administrative distance 5) through R2 as a backup for the R1-R3 link:
   ```
   R1(config)# ip route 192.168.3.0 255.255.255.0 10.0.12.2 5
   R3(config)# ip route 192.168.1.0 255.255.255.0 10.0.23.1 5
   ```
4. Added a host route on R1 that sends only the server's traffic through R2:
   ```
   ip route 192.168.3.100 255.255.255.255 10.0.12.2
   ```
5. Added default routes on R1 and R3 toward R2:
   ```
   R1(config)# ip route 0.0.0.0 0.0.0.0 10.0.12.2
   R3(config)# ip route 0.0.0.0 0.0.0.0 10.0.23.1
   ```
6. `copy running-config startup-config` on all three routers.

## Verification

| Test | Result |
| --- | --- |
| PC1 to PC3 before any routes | `Destination host unreachable` from R1 (192.168.1.1) |
| PC1 to PC2, PC3 and the server after network routes | Replies from all three |
| `show ip route` on R1 with all links up | `192.168.3.0/24 [1/0] via 10.0.13.2`; the backup shows only in `show running-config` |
| R1 G0/2 shut down | Route changed to `[5/0] via 10.0.12.2`. PC1 to PC3 replied 7 of 7. `tracert` went R1, R2, R3 |
| R1 G0/2 restored during a continuous ping | 1 of 21 pings lost. Route returned to `[1/0]` |
| `tracert` from PC1 to the server | R1, R2, R3 (host route, /32) |
| `tracert` from PC1 to PC3 | R1, R3 (network route, /24) |
| Default route on R1 and R3 | `S* 0.0.0.0/0` present. PC1 and PC3 both reached 203.0.113.1 |

The TTL in PC3's replies fell from 126 to 125 during the failure because the reply crossed one more router. I started that ping after the shutdown, so I did not measure loss at the moment the link failed.

## Break and fix

**Fault:** removed R2's route to 192.168.1.0/24. **Symptom:** PC1 to PC2 gave `Request timed out`, while PC1 to PC3 still worked. **Cause:** `show ip route` on R2 had no route to PC1's network, so PC2's replies were dropped at R2. PC3 was not affected because that traffic goes directly between R1 and R3. **Fix:** added the route back, and PC1 reached PC2 again.

**Problems during the build:**
- Used a host address with a /24 mask in `ip route` and got `%Inconsistent address and mask`. The network address must match the mask.
- Used a router's own address as the next hop and got `%Invalid next hop address (it's this router)`. The next hop is the neighbor's address on the shared link.
- Set R3's default route to 10.0.12.2, an address R3 had no route to. IOS accepted it with no error, but it never appeared in `show ip route`. Changing it to 10.0.23.1 fixed it.
- PC1 could not ping its gateway because it had no IP address yet. `ipconfig` showed 0.0.0.0.

## What I learned

A ping needs a working route in both directions. `Destination host unreachable` from a router points to a missing route on that router, while `Request timed out` can mean the reply had no way back.

Routers choose the longest matching prefix first. Administrative distance only decides between routes to the same network, which is why a backup with a distance of 5 stays hidden until the main route is gone. A route that is accepted without an error is not proof that it works, so I check `show ip route`.

## Files

- `configs/` trimmed configs for R1, R2 and R3 (no passwords were set in this lab)

# Lab 1.3: Inter-VLAN routing

**Date:** 2026-12-20 | **Time spent:** 1 h | **Tools:** Cisco Packet Tracer
**Skills:** Inter-VLAN routing, router-on-a-stick, 802.1Q subinterfaces, Layer 3 switching, SVIs, Cisco IOS CLI, troubleshooting

## Goal

Let PCs in three different VLANs reach each other, first with one router on a trunk (router-on-a-stick), then with a Layer 3 switch routing between VLAN interfaces (SVIs).

## Topology

Built on the Lab 1.2 network: two 2960 switches, six PCs, VLANs 10, 20 and 30, and an 802.1Q trunk between SW1 and SW2 on G0/1.

```
Part A:  R1 (2911) G0/0 ==trunk== G0/2 SW1 ==trunk== SW2
Part B:  MLS1 (3560) G0/1 ==trunk== G0/2 SW1 ==trunk== SW2
```

| VLAN | Name | Subnet | Gateway | Hosts |
| --- | --- | --- | --- | --- |
| 10 | sales | 192.168.10.0/24 | 192.168.10.1 | PC1 .11, PC4 .14 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 | PC2 .21, PC5 .24 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 | PC3 .31, PC6 .34 |

The gateway address is the same in both parts, so the PCs did not change when the router was swapped for the Layer 3 switch.

## Build steps

### Part A: router-on-a-stick

1. Added a default gateway (`.1` of its subnet) to each PC.
2. Cabled R1 G0/0 to SW1 G0/2 and made G0/2 a trunk: `switchport mode trunk`, `switchport nonegotiate`, allowed VLANs 10, 20, 30.
3. On R1: `hostname R1`, then `no shutdown` on G0/0 (router ports start shut down).
4. One subinterface per VLAN on R1, for example:
   ```
   interface g0/0.10
    encapsulation dot1Q 10
    ip address 192.168.10.1 255.255.255.0
   ```
   and the same for .20 and .30.
5. `copy running-config startup-config` on R1 and SW1.

### Part B: Layer 3 switch with SVIs

1. Saved a copy of the file, removed the R1 cable, and cabled a 3560 (MLS1) G0/1 to SW1 G0/2.
2. Trunk on MLS1 G0/1: `switchport trunk encapsulation dot1q` first (the 3560 supports two tagging methods and rejects `switchport mode trunk` until one is chosen), then `switchport mode trunk`, `switchport nonegotiate`, allowed VLANs 10, 20, 30.
3. Created VLANs 10, 20 and 30 on MLS1 and turned on routing with `ip routing`.
4. One SVI per VLAN, for example:
   ```
   interface vlan 10
    ip address 192.168.10.1 255.255.255.0
   ```
   and the same for 20 and 30.
5. `copy running-config startup-config` on MLS1.

## Verification

| Test | Result |
| --- | --- |
| R1 `show ip interface brief` | G0/0 up/up; G0/0.10, .20, .30 up/up with 192.168.10.1, 20.1, 30.1 |
| R1 `show ip route` | 3 connected (C) and 3 local (L) routes, one pair per VLAN |
| SW1 `show interfaces trunk` | G0/1 and G0/2 trunking, 802.1q, allowed and forwarding 10,20,30 |
| SW1 `show interfaces g0/2 switchport` | Operational mode trunk, Negotiation of Trunking: Off |
| PC1 to PC5 (VLAN 10 to 20, across both switches) via R1 | Replies, TTL 127 (one router hop) |
| PC1 `tracert` to PC6 via R1 | 2 hops: 192.168.10.1, then 192.168.30.34 |
| MLS1 `show ip interface brief` | Vlan10, 20, 30 up/up with their .1 gateways; G0/1 up/up |
| MLS1 `show ip route` | 3 connected routes. No L routes: this 3560 runs IOS 12.2, and L routes appear from IOS 15 |
| PC1 `tracert` to PC6 via MLS1 | 2 hops: 192.168.10.1, then 192.168.30.34 |
| `copy running-config startup-config` | `[OK]` on R1, SW1 and MLS1 |

## Break and fix

**Planned fault 1, routing turned off:** `no ip routing` on MLS1. **Symptom:** PC1 could still ping its gateway 192.168.10.1, but pings to PC6 timed out. **Diagnosis:** `show ip route` no longer showed a routing table, only "Default gateway is not set" and an ICMP redirect cache, the output of an end device. The SVIs still answered for their own addresses, but nothing forwarded traffic between VLANs. **Fix:** `ip routing`.

**Planned fault 2, VLAN 30 SVI shut down:** `shutdown` on interface vlan 30. **Symptom:** PC1 to PC6 returned "Destination host unreachable" from 192.168.10.1. **Diagnosis:** the console logged `Interface Vlan30, changed state to administratively down`. With the SVI down, MLS1 lost its connected route to 192.168.30.0/24, so it answered that it had no route. `show ip interface brief` is the fastest check: it shows the SVI as administratively down. **Fix:** `no shutdown`; PC1 to PC6 replied again.

**Mistakes during the build:**
- Tried `switchport access vlan add 20` on the router-facing port. An access port holds one VLAN; adding VLANs to a list is `switchport trunk allowed vlan add`.
- Typed `no shutdown`, `hostname` and `no ip routing` at the wrong prompt. Interface commands need `(config-if)#` and global commands need `(config)#`.
- Pinged the gateway before the subinterfaces existed. `show ip interface brief` showed no IP addresses on R1.
- On MLS1, typed the gateway IP under `vlan 20` instead of `interface vlan 20`. `vlan 20` creates the VLAN; `interface vlan 20` creates the SVI that holds the gateway address. PC1 to PC6 then returned "Destination host unreachable" from 192.168.10.1, because MLS1 had no route to VLAN 30.
- Connecting MLS1 before configuring its trunk logged `%SPANTREE-2-RECV_PVID_ERR` and blocked the port, the same one-sided-trunk fault as Lab 1.2.

## What I learned

A router can be the gateway for several VLANs over one cable by splitting its port into subinterfaces. Each subinterface reads one VLAN's 802.1Q tag, so the switch port facing the router must be a trunk. A Layer 3 switch does the same job internally with SVIs, but only after `ip routing` is turned on.

The error message points to where the problem is. "Destination host unreachable" from the gateway means the gateway is running but has no route. "Request timed out" means nothing answered at all. A PC sending to another subnet only needs its gateway's MAC address; the router then uses ARP to find the destination host, which is why the first ping across VLANs can lose one reply. The TTL in a reply shows how many routers the packet crossed: a Windows host starts at 128, so 127 means one hop.

## Files

- `configs/` cleaned configs for R1, SW1 (changes since Lab 1.2) and MLS1 (no passwords were set in this lab)

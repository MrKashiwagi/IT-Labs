# Lab 1.2: VLANs and 802.1Q trunking

**Date:** 2026-12-17 | **Time spent:** 1.5 h | **Tools:** Cisco Packet Tracer
**Skills:** VLANs, access ports, 802.1Q trunking, DTP, Cisco IOS CLI, troubleshooting

## Goal

Split six PCs into three VLANs across two switches, carry all three over one 802.1Q trunk, and prove that PCs in the same VLAN can reach each other across switches while different VLANs stay separated.

## Topology

```
PC1 (VLAN 10) Fa0/1 \                          / Fa0/1 PC4 (VLAN 10)
PC2 (VLAN 20) Fa0/2 -- SW1 G0/1 ==trunk== G0/1 SW2 -- Fa0/2 PC5 (VLAN 20)
PC3 (VLAN 30) Fa0/3 /                          \ Fa0/3 PC6 (VLAN 30)
```

Both switches are Cisco 2960-24TT. No router: routing between VLANs is Lab 1.3.

| VLAN | Name | Subnet | SW1 host | SW2 host |
| --- | --- | --- | --- | --- |
| 10 | sales | 192.168.10.0/24 | PC1 .11 | PC4 .14 |
| 20 | HR | 192.168.20.0/24 | PC2 .21 | PC5 .24 |
| 30 | IT | 192.168.30.0/24 | PC3 .31 | PC6 .34 |

## Build steps

1. Static IP and /24 mask on each PC (Desktop > IP Configuration), no default gateway.
2. Baseline before VLANs: PC1 to PC4 (same subnet, everything in VLAN 1) succeeded; PC1 to PC2 failed (different subnet, no gateway).
3. Create VLANs on both switches: `vlan 10` / `name sales`, `vlan 20` / `name HR`, `vlan 30` / `name IT`.
4. Access ports on both switches: `interface range fa0/1 - 3`, `switchport mode access`, then `switchport access vlan 10|20|30` per port.
5. With the switch-to-switch link still an access port in VLAN 1, PC1 to PC4 failed: VLAN 10 had no path between the switches.
6. Trunk on G0/1 on both switches: `switchport mode trunk`, `switchport nonegotiate` (DTP off).
7. Limit the trunk to the VLANs in use on both ends: `switchport trunk allowed vlan 10`, then `switchport trunk allowed vlan add 20` and `add 30`.
8. `copy running-config startup-config` on both.

## Verification

| Test | Result |
| --- | --- |
| `show vlan brief` (both) | Fa0/1 in VLAN 10 sales, Fa0/2 in 20 HR, Fa0/3 in 30 IT |
| `show interfaces trunk` (both) | G0/1 mode on, 802.1q, trunking, native VLAN 1, allowed and forwarding 10,20,30 |
| `show interfaces g0/1 switchport` (both) | Administrative and operational mode trunk, Negotiation of Trunking: Off |
| PC1 to PC4, PC2 to PC5, PC3 to PC6 | 4/4 replies each, across the trunk |
| PC1 to PC2 | 0/4: different VLAN and subnet, no router |
| `copy running-config startup-config` | `[OK]` on both |

## Break and fix

**Fault 1, PC ports set as trunks:** I first set Fa0/1-3 to `switchport mode trunk` instead of access. **Symptom:** Fa0/1-3 vanished from `show vlan brief` and VLANs 10/20/30 showed no ports. **Diagnosis:** `show interfaces trunk` listed Fa0/1-3 as trunks with native VLAN 1, so the PCs' untagged traffic was still in VLAN 1 and `switchport access vlan` was ignored. **Fix:** `switchport mode access` on those ports.

**Fault 2, trunk on one end only:** after setting G0/1 to trunk on SW2 only, SW1 logged `%SPANTREE-2-RECV_PVID_ERR` and `%SPANTREE-2-BLOCK_PVID_LOCAL` (tagged BPDUs arriving on a non-trunk port, link blocked). A few seconds later SW1 formed the trunk by itself: `show interfaces trunk` showed mode `auto` and encapsulation `n-802.1q`, meaning DTP negotiated it. **Fix:** set the trunk explicitly on SW1 and turned DTP off on both ends with `switchport nonegotiate`, since a negotiable port lets a device pretend to be a switch and reach every VLAN (VLAN hopping).

**Fault 3, allowed-VLAN list overwritten (planned break):** `switchport trunk allowed vlan 10,20` on SW1 cut off VLAN 30, and PC3 to PC6 failed. `show interfaces trunk` showed "Vlans allowed on trunk: 10,20". My first fix, `switchport trunk allowed vlan 30`, replaced the list with only 30 instead of adding it. **Fix:** `switchport trunk allowed vlan add 10` and `add 20` (Packet Tracer accepts one VLAN per `add`; real IOS accepts `add 10,20`), then matched SW2 to 10,20,30. After re-adding VLANs, spanning tree took about 30 seconds before `show interfaces trunk` listed them as forwarding.

## What I learned

A PC compares the destination address with its own address and subnet mask. If the destination is on a different network, the PC sends the packet to its default gateway instead of using ARP to reach it directly. With no gateway set, the packet is dropped before it ever reaches the switch, which is why PCs in different VLANs and subnets cannot talk without a router.

An access port belongs to one VLAN and sends frames untagged, so a switch-to-switch link set as an access port in VLAN 1 cannot carry VLAN 10 traffic. A trunk adds an 802.1Q tag to each frame that names its VLAN, which lets one link carry many VLANs. Both ends of a trunk must agree, and it is safer to set the trunk mode by hand and turn off DTP than to let the switches negotiate it.

## Files

- `configs/` cleaned switch configs (no passwords were set in this lab)

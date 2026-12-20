# Lab 1.4: Rapid PVST+

**Date:** 2026-12-20 | **Time spent:** 1 h | **Tools:** Cisco Packet Tracer
**Skills:** Spanning Tree Protocol, Rapid PVST+, root bridge election, PortFast, BPDU Guard, Cisco IOS CLI, troubleshooting

## Goal

Build a switching loop on purpose, then prove that spanning tree blocks it. Choose the root bridge yourself instead of leaving it to chance, protect PC ports with PortFast and BPDU Guard, and show that the backup path takes over when a link fails.

## Topology

Built on the Lab 1.2 network (SW1, SW2, six PCs, VLANs 10, 20 and 30). A third 2960 (SW3) closes a triangle of trunks between the three switches.

```
          SW1 (root)
     G0/1 /       \ G0/2
         /         \
   G0/1 /           \ G0/1
     SW2 ----------- SW3
        G0/2     G0/2  (blocked: Alternate)
```

| Link | Ports | Mode |
| --- | --- | --- |
| SW1 to SW2 | G0/1 to G0/1 | 802.1Q trunk, nonegotiate, allowed 10,20,30 |
| SW1 to SW3 | G0/2 to G0/1 | 802.1Q trunk, nonegotiate, allowed 10,20,30 |
| SW2 to SW3 | G0/2 to G0/2 | 802.1Q trunk, nonegotiate, allowed 10,20,30 |

| VLAN | Name | Subnet | Hosts |
| --- | --- | --- | --- |
| 10 | sales | 192.168.10.0/24 | PC1 .11, PC4 .14, PC7 .17 (SW3 Fa0/1) |
| 20 | HR | 192.168.20.0/24 | PC2 .21, PC5 .24 |
| 30 | IT | 192.168.30.0/24 | PC3 .31, PC6 .34 |

## Build steps

1. Added SW3, created VLANs 10, 20 and 30, put Fa0/1 (PC7) in VLAN 10, and made G0/1 and G0/2 trunks. Made G0/2 a trunk on SW1 and SW2.
2. Before changing anything, recorded the default spanning tree with `show spanning-tree vlan 10` on all three switches.
3. Turned on Rapid PVST+ on every switch:
   ```
   spanning-tree mode rapid-pvst
   ```
4. Chose the root bridge and its backup for all three VLANs:
   ```
   SW1(config)# spanning-tree vlan 10,20,30 root primary
   SW2(config)# spanning-tree vlan 10,20,30 root secondary
   ```
5. Turned on PortFast and BPDU Guard on every PC port (Fa0/1-3 on SW1 and SW2, Fa0/1 on SW3):
   ```
   interface range fa0/1 - 3
    spanning-tree portfast
    spanning-tree bpduguard enable
   ```
6. `copy running-config startup-config` on all three switches.

## Verification

| Test | Result |
| --- | --- |
| `show interfaces trunk` on SW1, SW2, SW3 | G0/1 and G0/2 trunking on each, 802.1q, allowed 10,20,30 |
| Default STP, before any changes | Protocol `ieee` (classic PVST+). All priorities 32778, so SW2 won root with the lowest MAC address. SW1 G0/2 was Alternate/BLK |
| After step 3 and 4, `show spanning-tree vlan 10` | Protocol `rstp`. SW1 root, priority 24586 (24576 + VLAN 10). SW2 priority 28682. All SW1 ports Designated/FWD |
| Root ports | SW2 G0/1 and SW3 G0/1, the direct links to SW1, cost 4 each |
| Blocked port | SW3 G0/2 Alternate/BLK. On the SW2-SW3 link SW2 has the lower bridge ID, so SW2 G0/2 is Designated |
| `show spanning-tree interface fa0/1 detail` | "The port is in the portfast mode" on SW1, SW2 and SW3 |

## Break and fix

**Test 1, link failure:** ran `ping -t` from PC7 (SW3) to PC1 (SW1), then `shutdown` on SW1 G0/2. **Result:** SW3 G0/2 changed from Alternate/BLK to Root/FWD at cost 8 (SW3 to SW2 to SW1), and PC7 lost no pings. With `no shutdown`, SW3 moved back to G0/1 as root port and G0/2 returned to Alternate/BLK. One ping timed out during the switch back.

**Test 2, rogue switch on a PC port:** replaced PC3 on SW1 Fa0/3 with a spare 2960. **Result:** SW1 logged `%SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port FastEthernet0/3 with BPDU Guard enabled` and `%PM-4-ERR_DISABLE`. `show interfaces fa0/3 status` showed `err-disabled`. **Fix:** removed the switch, reconnected PC3, then `shutdown` and `no shutdown` on Fa0/3. The port came back up.

**Problems during the build:**
- After turning on Rapid PVST+ and root primary on SW1 only, SW1 claimed to be root but still showed G0/2 as Alternate/BLK, which a root bridge should never do. SW2 and SW3 were still running classic PVST+, and SW3 was reaching the root the long way (cost 8). Turning on Rapid PVST+ everywhere and bouncing SW1 G0/2 (`shutdown`, `no shutdown`) made it re-converge correctly.
- Typed `hostname` and `shutdown` at the `#` prompt. IOS treated `shutdown` as a device name and tried a DNS lookup ("Translating 'shutdown'...domain server"). Configuration commands need `(config)#` or `(config-if)#`; `no ip domain-lookup` stops the lookup delay.
- Attaching the rogue switch also logged `%CDP-4-NATIVE_VLAN_MISMATCH`, because its port was in VLAN 1 while SW1 Fa0/3 is in VLAN 30.

## What I learned

Spanning tree stops loops by electing one root bridge and blocking one port on every redundant path. The lowest bridge ID wins root: priority first, then MAC address. With the default priority on every switch, the oldest or lowest MAC wins by chance, so the root should be set on purpose with `root primary` and `root secondary`. On every link the side with the cheaper path to the root forwards; on a tie, the switch with the lower bridge ID forwards and the other side blocks. A root bridge never blocks its own ports.

Rapid PVST+ keeps a backup (Alternate) port ready, so it switches paths almost instantly instead of the 30-50 seconds classic STP takes. PortFast lets PC ports skip the waiting states; it must never go on switch-to-switch links, because a port that forwards at once can create a loop before spanning tree blocks it. BPDU Guard protects PortFast ports by shutting one down (err-disabled) the moment a switch is plugged into it, and the port stays down until someone recovers it by hand.

## Files

- `configs/` spanning tree lines for SW1, SW2 and SW3 (no passwords were set in this lab)

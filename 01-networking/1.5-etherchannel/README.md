# Lab 1.5: EtherChannel with LACP

**Date:** 2026-12-31 | **Time spent:** 1 h | **Tools:** Cisco Packet Tracer
**Skills:** EtherChannel, LACP, link redundancy, 802.1Q trunking, Spanning Tree Protocol, Cisco IOS CLI, troubleshooting

## Goal

Bundle two cables between two switches into one logical link with LACP, and prove that traffic keeps flowing when either cable goes down.

## Topology

Built on the Lab 1.2 network (SW1, SW2, six PCs, VLANs 10, 20 and 30), with a second cable added between the switches.

```
 PC1-PC3 --- SW1 ===== G0/1 + G0/2 = Po1 (LACP) ===== SW2 --- PC4-PC6
            passive                                 active
```

| Link | Ports | Mode |
| --- | --- | --- |
| SW1 to SW2, cable 1 | G0/1 to G0/1 | Member of Po1 |
| SW1 to SW2, cable 2 | G0/2 to G0/2 | Member of Po1 |
| Port-channel 1 | Both cables | 802.1Q trunk, allowed 10,20,30 |

| VLAN | Name | Subnet | Hosts |
| --- | --- | --- | --- |
| 10 | sales | 192.168.10.0/24 | PC1 .11, PC4 .14 |
| 20 | HR | 192.168.20.0/24 | PC2 .21, PC5 .24 |
| 30 | IT | 192.168.30.0/24 | PC3 .31, PC6 .34 |

## Build steps

1. Connected SW1 G0/2 to SW2 G0/2 and made both ends match the existing G0/1 trunk:
   ```
   interface g0/2
    switchport mode trunk
    switchport trunk allowed vlan 10,20,30
    switchport nonegotiate
   ```
2. Before bundling, recorded what spanning tree did with two separate cables.
3. Bundled both ports with LACP, passive on SW1 and active on SW2:
   ```
   SW1(config)# interface range g0/1-2
   SW1(config-if-range)# channel-group 1 mode passive

   SW2(config)# interface range g0/1-2
   SW2(config-if-range)# channel-group 1 mode active
   ```
4. `copy running-config startup-config` on both switches.

## Verification

| Test | Result |
| --- | --- |
| Before bundling, `show spanning-tree vlan 10` | SW2 root. SW1 G0/2 was Alternate/BLK, so the second cable sat idle |
| Before bundling, `show interfaces trunk` on SW1 | G0/2 trunking, but "none" under VLANs in spanning tree forwarding state |
| After bundling, `show etherchannel summary` | `Po1(SU)`, LACP, `Gig0/1(P) Gig0/2(P)` on both switches |
| After bundling, `show interfaces trunk` | Po1 is the only trunk, VLANs 10,20,30 forwarding |
| After bundling, `show spanning-tree vlan 10` | Po1 is Root/FWD on SW1 at cost 3 (a single cable was cost 4). No blocked port |

**Failover test**, `ping -t` from PC1 to PC4 while shutting SW1 ports one at a time:

| Event | Pings lost |
| --- | --- |
| Shut G0/1 | 0 of 41 |
| Shut G0/2 | 0 |
| `no shutdown` on G0/2 | 5, then traffic recovered (61 sent in total) |

The drop came when the cable rejoined, not when it failed. A likely cause is classic spanning tree recalculating (about 30 seconds); I did not confirm this.

## Break and fix

**Test 1, both sides passive:** changed SW2 to `passive`, so neither side should start LACP. **Result:** the bundle stayed up in Packet Tracer, even after `shutdown` and `no shutdown` on both SW1 ports. On real switches passive with passive does not form a bundle, so this is a simulator limit.

**Test 2, protocol mismatch:** set SW2 to `desirable` (PAgP) while SW1 stayed on LACP. **Symptom:** `show etherchannel summary` showed `Po1(SD)` with `Gig0/1(I) Gig0/2(I)`: bundle down, ports stand-alone. Both switches claimed to be the VLAN 10 root, and a ping from PC1 to PC4 lost 3 of 4. The link lights stayed green. SW2 had logged `PAGP currently not enabled on the remote port`. **Fix:** on SW2, `no channel-group 1`, then `channel-group 1 mode active`. The bundle returned to `Po1(SU)` and the ping passed 4 of 4.

**Problems during the build:**
- Typed `interface g0/1-2` and got `Invalid input detected`. Configuring several ports at once needs `interface range`.
- While only SW1's end of the new cable was a trunk, SW2 logged `%SPANTREE-2-RECV_PVID_ERR` and blocked G0/2. Making both ends trunks fixed it.
- Stopped the first G0/2 failover test while pings were still timing out, so it could not show recovery. Repeated it and waited for replies to return.

## What I learned

Two separate cables between the same switches do not double the capacity, because spanning tree blocks one to prevent a loop. EtherChannel makes them one logical link, so both can be used and spanning tree has nothing to block. If one cable fails, the bundle stays up on the other.

Both sides must use the same protocol. For LACP, at least one side must be `active`; for PAgP, at least one side must be `desirable`. Green link lights do not prove the bundle works, so check `show etherchannel summary` for `SU` on the bundle and `P` on every port.

## Files

- `configs/` EtherChannel lines for SW1 and SW2 (no passwords were set in this lab)

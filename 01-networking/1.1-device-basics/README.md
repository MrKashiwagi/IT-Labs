# Lab 1.1: Device basics and secure access (SSH)

**Date:** 2026-12-14 | **Time spent:** 2 h | **Tools:** Cisco Packet Tracer
**Skills:** Cisco IOS CLI, SSH, device hardening, local authentication, troubleshooting

## Goal

Configure a Cisco router and switch so they can be managed only over SSH with local user accounts, with locked console lines, a login banner and a configuration that survives a reload.

## Topology

![Topology](topology.png)

```
R1 (2911) G0/0 ---- G0/1 SW1 (2960-24TT) Fa0/1 ---- Fa0 PC1
```

IP plan: one subnet, 192.168.1.0/24

| Device | Interface | Address | Gateway |
| --- | --- | --- | --- |
| R1 | G0/0 | 192.168.1.1/24 | n/a |
| SW1 | VLAN 1 (SVI) | 192.168.1.2/24 | 192.168.1.1 |
| PC1 | Fa0 | 192.168.1.10/24 | 192.168.1.1 |

## Build steps

Passwords are shown as `<removed>`.

1. Base settings on both devices: `hostname`, `no ip domain-lookup`, `enable secret <removed>`, `service password-encryption`.
2. Console line: `line console 0`, `password <removed>`, `login`, `logging synchronous`, `exec-timeout 5 0`.
3. R1 G0/0: `ip address 192.168.1.1 255.255.255.0`, `no shutdown` (router ports ship admin down).
4. SW1 management: `interface vlan 1`, `ip address 192.168.1.2 255.255.255.0`, `no shutdown`, then `ip default-gateway 192.168.1.1`.
5. SSH: `ip domain-name lab.local`, `crypto key generate rsa` (2048-bit), `ip ssh version 2`, `username admin secret <removed>`.
6. VTY lines (R1 `0 4`, SW1 `0 15`): `login local`, `transport input ssh`, `exec-timeout 5 0`.
7. `banner motd # Authorized access only. Activity is monitored. #`
8. `copy running-config startup-config` on both.

## Verification

| Test | Result |
| --- | --- |
| `show ip interface brief` on R1 | G0/0 192.168.1.1 up/up |
| `ping 192.168.1.1` from SW1 | 4/5 (first packet lost to ARP, as expected) |
| `show ip ssh` on R1 and SW1 | SSH Enabled - version 2.0 |
| `ssh -l admin 192.168.1.1` and `.2` from PC1 | Banner shown, password prompt, login OK |
| `telnet 192.168.1.2` | Connection opened, then closed by SW1: Telnet refused |
| `copy running-config startup-config` | `[OK]` on both |
| `reload` R1, then `show ip interface brief` | G0/0 back up with 192.168.1.1, Method NVRAM; banner and console login shown at boot |
| `ssh -l admin 192.168.1.1` after reload | Banner, login OK |

## Break and fix

**Symptom:** SSH from PC1 to both devices closed at once with "Connection closed by foreign host" and no password prompt.

**Diagnosis:** `show ip ssh` showed "SSH Disabled" and asked for RSA keys. `show running-config | include hostname|domain|username` showed no `ip domain-name` and no local user, so the RSA key had never been generated. A second issue: `show running-config` failed at first because I was in user EXEC (`R1>`), not privileged EXEC (`R1#`).

**Fix:** set `ip domain-name`, generated a 2048-bit RSA key, enabled SSH version 2 and created the local user. `show ip ssh` then showed version 2.0 and SSH logins worked.

A wrong password after the reload gave `% Login invalid`, which confirmed SSH itself was working and `login local` checks the local user's password.

Smaller issues found on the way: `exec-timeout` rejected in global config (it is a line sub-command), and a banner stored twice because text typed after the opening delimiter is part of the banner.

## What I learned

`enable secret` is hashed and always overrides `enable password`, which is stored in plain text, and `service password-encryption` (type 7) only hides passwords from casual view. SSH needs a hostname, a domain name, an RSA key and a local user before it works, and `transport input ssh` is what blocks Telnet. Many "invalid input" errors are really wrong-mode errors, so I check the prompt first.

## Files

- `configs/` cleaned device configs (passwords, hashes and keys removed)

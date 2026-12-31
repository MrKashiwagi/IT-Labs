# Lab 2.1: Proxmox VE host and Pi-hole DNS

**Date:** 2026-12-13 | **Time spent:** 2.5 h | **Tools:** Proxmox VE 9.3, Pi-hole v6, Debian 13 LXC, Rufus
**Skills:** Virtualization, Linux administration, SSH hardening, MFA, DNS, NTP, troubleshooting

## Goal

Turn a spare mini PC into a hardened Proxmox VE hypervisor and run a network-wide DNS filter (Pi-hole) on it in an unprivileged container.

## Topology

```
Home router (gateway, DHCP, DNS) 192.0.2.1
        |
   Home LAN 192.0.2.0/24
        |
   pve-host  Spare mini PC
   192.0.2.10  Proxmox VE 9.3, bridge vmbr0
        |
        +-- CT 100 pihole  192.0.2.11  unprivileged LXC, Debian 13, 1 core / 512 MB / 8 GB
                upstream: Quad9 filtered (DNSSEC)

Test clients (PC, phone): DNS set manually to 192.0.2.11
```

IP plan: 192.0.2.0/24 home LAN, flat (no VLANs yet). .1 router, .10 pve-host management, .11 Pi-hole.

Addresses, hostnames and usernames on this page are examples (192.0.2.0/24 is reserved for documentation), not the real values.

## Build steps

### Host install

1. Downloaded the Proxmox VE 9.3 ISO and verified its SHA256 checksum against the published value before writing it.
2. Wrote the boot USB with Rufus in DD mode.
3. Installed Proxmox VE as `pve-host` with a static management IP of 192.0.2.10/24, gateway and DNS 192.0.2.1.
4. Disabled the enterprise repository, added the no-subscription repositories and fully upgraded the host (`apt update && apt full-upgrade`).
5. Confirmed hardware virtualization is exposed to the OS: `grep -c -E 'vmx|svm' /proc/cpuinfo` returned a non-zero count.

### Access hardening

6. Created a non-root admin, `labadmin@pve`, and gave it the Administrator role at `/`.
7. Enabled TOTP two-factor authentication on `labadmin@pve` and `root@pam`, and stored the recovery keys offline.
8. Set up ed25519 key authentication for SSH, then added a drop-in file instead of editing the main config:

   ```
   # /etc/ssh/sshd_config.d/10-hardening.conf
   PermitRootLogin prohibit-password
   PasswordAuthentication no
   ```

9. Checked the host key fingerprint on the console before trusting it from the client.

### Firmware hardening

10. Disabled out-of-band remote management in the firmware.
11. Set a BIOS administrator password.

### Pi-hole

12. Created unprivileged LXC CT 100 (`pihole`) from the Debian 13 template: 1 core, 512 MB RAM, 8 GB disk, static IP 192.0.2.11/24.
13. Installed Pi-hole v6 in the container.
14. Set the upstream resolver to Quad9 filtered with DNSSEC, and added the StevenBlack hosts list (about 90,000 domains).
15. Pointed test clients (PC and phone) at 192.0.2.11 manually and turned off the browser's secure DNS (DNS over HTTPS) so queries reach Pi-hole.

## Verification

| Test | Result | What it proved |
| --- | --- | --- |
| `sha256sum` on the ISO | Matched the published hash | Install media was not corrupted or tampered with |
| `grep -c -E 'vmx\|svm' /proc/cpuinfo` | Non-zero count | Hardware virtualization is enabled in firmware, so KVM VMs can run |
| `sshd -T \| grep -E 'permitrootlogin\|passwordauthentication'` | `prohibit-password`, `no` | The drop-in file is the effective config |
| SSH login with password only | Refused | Password logins are actually blocked, not just configured off |
| Web UI login as `labadmin@pve` | Prompted for TOTP | 2FA is enforced on the admin account |
| `chronyc tracking` on pve-host | Leap status: Normal | Host clock is synced (containers share the host clock) |
| `nslookup doubleclick.net 192.0.2.11` | `0.0.0.0` and `::` | Pi-hole blocks listed ad domains |
| `nslookup` of a normal domain via 192.0.2.11 | Real address returned | Pi-hole forwards allowed queries upstream |
| Pi-hole query log | Client queries visible | Test clients are really using Pi-hole |

## Break and fix

These were real faults hit during the build, not introduced ones.

1. **Pi-hole NTP warning.** Symptom: Pi-hole reported "insufficient permissions" for NTP. Cause: an unprivileged container cannot set the system clock, which is owned by the host kernel. Fix: disabled Pi-hole's clock sync (`ntp.sync.active = false`) and let the host's chrony keep time; verified with `chronyc tracking` (Leap status Normal).
2. **`pihole restartdns` not found.** Cause: the command was removed in Pi-hole v6. Fix: `systemctl restart pihole-FTL`.
3. **Ads still showing on the PC.** Symptom: nothing appeared in the Pi-hole query log from the PC. How I found it: `ipconfig /all` showed the router (192.0.2.1) as DNS server, handed out by DHCP; the browser was also using secure DNS, which bypasses local DNS. Fix: set the PC and phone DNS to 192.0.2.11 manually and disabled browser secure DNS. I left the router's DHCP DNS option unchanged on purpose: with only one Pi-hole, a container outage would take down DNS for the whole house.

## What I learned

Hardening is only done when it is tested: `sshd -T` and a failed password login proved the SSH change, where the config file alone did not. Unprivileged containers trade some abilities (like setting the clock) for isolation, so the host has to provide those services. A DNS filter only works if clients actually use it, and DHCP options and DNS over HTTPS are both ways around it.

CCNA 200-301 topics: 4.3 DHCP and DNS, 4.2 NTP, 4.8 SSH for remote access, 5.3 device access control, 5.4 password policy elements (MFA).

## Not done yet

- VM templates and snapshot roll-back (rest of roadmap Lab 2.1).
- Second DNS resolver, then hand out Pi-hole through router DHCP.
- Network segmentation (Lab 2.2): a VM-only lab can use an OPNsense VM with vmbr0 as WAN and a new bridge with no physical port as LAN. A second NIC or VLAN-capable switch is only needed to put physical devices on the lab network.

## Files

- No configs committed. The only custom config is the SSH drop-in shown above.

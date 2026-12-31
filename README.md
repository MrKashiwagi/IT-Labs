# IT Labs

Hands-on IT labs in networking, systems, security and AI, built and documented in a home lab.

## Lab phases

| Phase | Focus | Folder |
| --- | --- | --- |
| 1 | CCNA networking: VLANs, routing, OSPF, ACLs, wireless, network services | [01-networking](01-networking/) |
| 2 | Infrastructure: Proxmox VE, OPNsense firewall, Active Directory, Linux servers, backups | [02-infrastructure](02-infrastructure/) |
| 3 | Security operations and GRC: hardening, vulnerability scanning, SIEM, IDS, risk management | [03-security-grc](03-security-grc/) |
| 4 | AI and automation: Python, Ansible, local AI models, MCP, AI security | [04-automation-ai](04-automation-ai/) |
| Capstones | Multi-lab projects with scope, schedule, risks and results | [capstones](capstones/) |

## Lab index

| Lab | Skills | Status |
| --- | --- | --- |
| [1.1 Device basics and secure access](01-networking/1.1-device-basics/) | Cisco IOS CLI, SSH | Done |
| [1.2 VLANs and trunking](01-networking/1.2-vlans-trunking/) | VLANs, 802.1Q | Done |
| [1.3 Inter-VLAN routing](01-networking/1.3-inter-vlan-routing/) | Router-on-a-stick, Layer 3 switching | Done |
| [1.4 Rapid PVST+](01-networking/1.4-rapid-pvst/) | Spanning tree, PortFast, BPDU Guard | Done |
| [1.5 EtherChannel](01-networking/1.5-etherchannel/) | LACP, link redundancy | Done |
| [1.6 Static routing](01-networking/1.6-static-routing/) | Static, default and floating routes | Done |
| [2.1 Proxmox VE host and Pi-hole](02-infrastructure/2.1-proxmox-pihole/) | Proxmox VE, LXC, SSH hardening, DNS | In progress |

<!-- When a lab is done, link its folder, for example [1.1 Device basics](01-networking/1.1-device-basics/), and change Status to Done. -->

## How each lab is documented

Every lab includes a goal, a topology diagram, build steps, verification, a break-and-fix exercise and lessons learned, using [this template](templates/lab-template.md). Passwords, keys and public IP addresses are removed before anything is committed.

I build, test and troubleshoot every lab myself. I use Claude as a study coach and to help draft the write-ups.

## Contact

[LinkedIn](https://www.linkedin.com/in/muhammad-i-chaudhry/)

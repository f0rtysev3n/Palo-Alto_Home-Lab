# Palo Alto Firewall Home Lab (PA-VM) — EVE-NG / VMware

Hands-on Palo Alto Networks firewall lab built in **EVE-NG** running on **VMware Workstation**, covering core NGFW administration: interfaces, zones, security policies, NAT, IPsec site-to-site VPN, GlobalProtect remote access VPN, and High Availability (active/passive).

> **Timeline:** Oct 2025 – Mar 2026 · Self-directed

---

## Lab Topology

```
                        ┌────────────────────┐
                        │  Internet (Cloud)  │
                        └─────────┬──────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │      PA-VM Firewall       │
                    │   (HA Pair: FW-A / FW-B)  │
                    │  Active/Passive failover  │
                    └───┬───────────────────┬───┘
                 Trust  │                   │  DMZ
              ┌─────────┴────────┐   ┌──────┴───────┐
              │   LAN Segment    │   │  DMZ Segment │
              │ (Clients/Server) │   │ (Web Server) │
              └──────────────────┘   └──────────────┘

   Site-to-Site: PA-VM (Site A) ⇄ IPsec Tunnel ⇄ PA-VM (Site B)
   Remote Access: GlobalProtect Portal + Gateway → VPN clients
```

*(Replace with an exported topology screenshot from EVE-NG.)*

## Environment

| Component | Details |
|---|---|
| Hypervisor | VMware Workstation |
| Network emulator | EVE-NG Community Edition |
| Firewall | Palo Alto PA-VM (PAN-OS) |
| Clients | Windows / Linux VMs for testing |

## What I Built

### 1. Interfaces, Zones & Security Policies
- Configured Layer 3 interfaces, virtual router, and security zones (Trust / Untrust / DMZ)
- Created zone-based security policies with least-privilege rule design
- Verified traffic matching with policy test and session browser, tuned rule order and logging

### 2. NAT
- Source NAT (dynamic IP and port) for LAN-to-Internet traffic
- Destination NAT for publishing internal services
- Validated translations via session table and traffic logs

### 3. IPsec Site-to-Site VPN
- Built an IPsec tunnel between two PA-VM firewalls (IKE gateways, IPsec crypto profiles, tunnel interfaces, proxy IDs)
- Configured static routes over tunnel interfaces and security policies for inter-site traffic
- Tested tunnel establishment, and troubleshot Phase 1 / Phase 2 negotiation using system logs

### 4. GlobalProtect Remote Access VPN
- Deployed GlobalProtect portal and gateway with SSL/TLS service profiles and local authentication
- Configured client tunnel settings, split-tunnel routes, and security policies for VPN users
- Tested end-to-end connection from a client VM

### 5. High Availability (Active/Passive)
- Configured an HA pair (HA1 control link, HA2 data link, device priority, preemption)
- Synchronized configuration between peers and validated session state
- Tested failover by suspending the active peer and verifying traffic continuity

## Key Skills Demonstrated

`PAN-OS` · `Security Policies` · `NAT` · `Security Zones` · `IPsec Site-to-Site VPN` · `GlobalProtect` · `SSL/TLS` · `High Availability` · `EVE-NG` · `VMware` · `Troubleshooting & Log Analysis`

## Screenshots

*(Add screenshots here: policy rulebase, NAT rules, IPsec tunnel status, GlobalProtect portal config, HA dashboard.)*

## Next Steps

- [ ] Add **Panorama** for centralized management of both PA-VMs
- [ ] Configure **security profiles** (Antivirus, Anti-Spyware, Vulnerability Protection, URL Filtering)
- [ ] Practice **packet capture on-firewall** and flow basic troubleshooting
- [ ] PCNSA / PCNSE exam preparation

---

**Author:** Kashaf Ali · [LinkedIn](https://www.linkedin.com/in/47kashaf) · [GitHub](https://github.com/f0rtysev3n) · [Portfolio](https://f0rtysev3n.github.io/portfolio)

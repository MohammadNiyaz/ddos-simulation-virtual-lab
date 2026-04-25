# ddos-simulation-virtual-lab
# DDoS Attack Simulation & Mitigation — Virtual Lab

**Prepared by:** Mohammad Niyaz Shaikh  
**Internship:** NewtonAI Technology  
**Date:** September 2025

---

## Overview

This project explores the creation of a controlled virtual lab to simulate
Distributed Denial-of-Service (DDoS) attacks for educational and ethical purposes.
Three Ubuntu virtual machines are provisioned to demonstrate HTTP flood attack vectors
using LOIC, monitor impact via htop, iftop, and tcpdump, and implement iptables
rate-limiting as a defense mechanism.

---

## Objectives

- Build an isolated multi-VM lab to safely simulate DDoS attacks
- Launch an HTTP flood against a local Apache2 web server using LOIC
- Monitor CPU, RAM, and network impact during the attack
- Implement iptables-based rate limiting and verify mitigation effectiveness
- Compare pre-attack, during-attack, and post-mitigation metrics

---

## Lab Architecture

| VM Role | OS | IP Address | Purpose |
|---|---|---|---|
| Attacker VM | Ubuntu | 192.168.1.10 | Run LOIC to generate flood traffic |
| Victim VM | Ubuntu | 192.168.1.20 | Run Apache2 web server (target) |
| Monitor VM | Ubuntu | 192.168.1.30 | Run iftop and tcpdump to observe traffic |

All VMs are isolated on the same VMware Host-Only network with no internet access.

---

## Tools Used

| Tool | Purpose |
|---|---|
| LOIC (Low Orbit Ion Cannon) | HTTP flood attack simulation (Attacker VM) |
| Apache2 | Web server running on Victim VM |
| htop | CPU and RAM monitoring on Victim VM |
| iftop | Live bandwidth monitoring on Monitor VM |
| tcpdump | Packet-level traffic capture |
| iptables | Firewall-based rate limiting (mitigation) |
| VMware Workstation | Virtual machine management |

---

## Setup Steps

### 1. Install Required Tools
```bash
# Victim VM
sudo apt install apache2 htop

# Monitor VM
sudo apt install iftop tcpdump

# Attacker VM
sudo apt install mono-complete
# Download LOIC from: https://github.com/NewEraCracker/LOIC
mono LOIC.exe
```

### 2. Assign Static IPs (Ubuntu Netplan)
```bash
sudo nano /etc/netplan/01-netcfg.yaml
sudo netplan apply
ip addr  # verify
```

### 3. Start Web Server on Victim
```bash
sudo systemctl start apache2
# Verify from Monitor VM:
curl http://192.168.1.20
```

---

## Attack Methodology

**LOIC Configuration on Attacker VM:**
- Target IP: `192.168.1.20`
- Method: HTTP
- Threads: 10
- Sockets/Thread: 50
- Speed: Fast

Monitoring was started **before** the attack to capture baseline readings, then during the attack, then again after applying mitigation.

---

## Mitigation — iptables Rate Limiting

Applied on Victim VM to limit incoming HTTP connections:
```bash
sudo iptables -A INPUT -p tcp --dport 80 -m limit --limit 20/s --limit-burst 100 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 80 -j DROP
sudo iptables -L  # verify rules
```

This limits new connections to port 80 to 20 per second; all excess connections are dropped.

---

## Results Summary

| Phase | CPU Usage | RAM Usage | Packets/sec | Web Service |
|---|---|---|---|---|
| Baseline (no attack) | ~2% | ~20% | ~10 | Responsive |
| During Attack (no defense) | ~98% | ~85% | ~5,000 | Unresponsive |
| With iptables Mitigation | ~35% | ~40% | ~100 | Stable |

**Key observations:**
- LOIC-generated HTTP flood caused extreme resource exhaustion and service disruption
- iptables rate limiting reduced incoming attack packets, stabilized CPU/RAM, and kept the web service available
- tcpdump and iftop clearly showed the bandwidth spike during attack and its reduction post-mitigation

---

## Key Learnings

- Volumetric HTTP flood attacks can overwhelm a web server very quickly without defenses
- Network-level filtering (iptables) is an effective first line of defense against flood attacks
- Monitoring tools (htop, iftop, tcpdump) are essential to prove both attack impact and mitigation effectiveness
- Real-world DDoS defense requires CDN-level filtering, load balancing, and cloud-based scrubbing centers

---

## Disclaimer

> This project was performed strictly within a controlled, isolated virtual lab environment for
> educational purposes only. No unauthorized networks, users, or public systems were targeted.
> All experiments were conducted on self-owned virtual machines with no internet exposure.

---

## References

- [LOIC GitHub Repository](https://github.com/NewEraCracker/LOIC)
- [Ubuntu Netplan Documentation](https://netplan.io/)
- [iptables Man Page](https://linux.die.net/man/8/iptables)

# Project Sentinel: Enterprise Virtualization Lab Deployment

**Status:** Operational  
**Hypervisor:** Proxmox VE 9.1  
**Hardware:** Intel Core i7-920 (1st Gen), 8GB RAM, 500GB HDD  

## Overview
Project Sentinel is an on-premises virtualization lab designed to simulate an enterprise environment on legacy bare-metal hardware. The primary goal was to build a secure, sandboxed infrastructure supporting Active Directory, centralized monitoring, and automated incident response, all running on a Proxmox VE 9.1 base.

This documentation serves as an engineering log of the deployment, covering hardware constraints, workaround configurations, and the final software stack.

## 📚 Table of Contents

1. [Hardware & BIOS Hardening](docs/01-hardware-and-bios.md)
2. [Installation & Troubleshooting](docs/02-installation-and-troubleshooting.md)
3. [Networking & Resource Allocation](docs/03-networking-and-resources.md)
4. [Identity (Active Directory) Setup](docs/04-active-directory-setup.md)
5. [Monitoring & Logging](docs/05-monitoring-and-logging.md)
6. [Automation Engine (n8n)](docs/06-automation-n8n.md)
7. [Security & Performance Optimization](docs/07-security-and-optimization.md)

| Component | Specification | Notes |
| :--- | :--- | :--- |
| **CPU** | Intel Core i7-920 (2.66 GHz) | 4 Cores / 8 Threads. VT-x & VT-d enabled. |
| **RAM** | 8 GB DDR3 1333 MHz | Heavy reliance on KSM and Memory Ballooning. |
| **Storage** | 500 GB SATA III HDD | Single disk. I/O scheduler tuned to `noop`. |
| **NIC** | Realtek RTL8111 | Required driver patching (`r8168-dkms`). |
| **GPU** | NVIDIA GeForce GT 740 | Reserved for potential passthrough. |

**BIOS Settings:**
- Enabled **VT-x** and **VT-d**.
- Disabled **Fast Boot** and **Secure Boot** (to allow unsigned Debian/Proxmox kernels).
- Enabled **CSM/Legacy Boot** for initial compatibility, though we migrated to GPT partitioning.

## 2. Implementation Challenges & Fixes

### 2.1 Boot Failure (MBR vs GPT)
**Symptom:** Fresh install failed to boot; dropped to GRUB rescue.  
**Root Cause:** Installer defaulted to MBR on legacy BIOS, but the partition table was inconsistent.  
**Fix:** Booted into rescue mode, wiped the disk, and forced a GPT label:
```bash
parted /dev/sda mklabel gpt
```
Re-running the installer worked correctly.

### 2.2 Network Instability (Realtek NIC)
**Symptom:** Link flapping every ~30 seconds; SSH sessions dropping.  
**Root Cause:** Default kernel module `r8169` is unstable with older RTL8111 chips.  
**Fix:** Blacklisted the default driver and installed the non-free firmware.
```bash
echo "blacklist r8169" >> /etc/modprobe.d/blacklist-realtek.conf
apt update && apt install firmware-realtek
```

### 2.3 APT Repository "401 Unauthorized"
**Symptom:** `apt update` failed.  
**Fix:** Disabled the Enterprise repository and enabled the `no-subscription` repository in `/etc/apt/sources.list.d/`.

## 3. Infrastructure & Services

### 3.1 Network Architecture
- **Bridge:** `vmbr0` (Management & VM Traffic).
- **Subnet:** `192.168.1.0/24`.
- **Firewall:** Host-level `iptables` implemented on the Ubuntu management node. Inbound restricted to SSH (22), GUI (8006), and Prometheus (9090).

### 3.2 Resource Budgeting
With only 8GB RAM, memory management was critical. We used **Kernel Samepage Merging (KSM)** to deduplicate memory pages across Windows VMs.

| Node | OS | RAM | Function | 
| :--- | :--- | :--- | :--- |
| **Hypervisor** | Proxmox VE 9.1 | 1.0 GB | Host OS + ZFS overhead. |
| **DC-01** | Windows Server 2022 | 2.5 GB | Active Directory, DNS, GPO. |
| **MON-01** | Ubuntu 23.10 | 2.0 GB | Prometheus, Grafana, n8n (Docker). |
| **WIN-10** | Windows 10 Pro | 1.5 GB | Client simulation endpoint. |

### 3.3 Identity & Control (Active Directory)
- **Domain:** `corp.local`
- **GPOs Enforced:**
    - Password Complexity (12+ chars).
    - Account Lockout (30 mins after 5 failures).
    - **USB Block:** "All Removable Storage classes: Deny all access".
    - **Drive Mapping:** Auto-mount `\\fileserver\share` to `Z:`.

## 4. Observability & Automation

### 4.1 Monitoring Stack (Prometheus + Grafana)
Running on `MON-01` via Docker.
- **Node Exporter:** Metrics for Ubuntu & Proxmox host.
- **Windows Exporter:** Metrics for AD and Client VMs (Service status, CPU, Disk I/O).
- **Grafana:** Custom dashboard visualizing CPU usage and I/O wait (crucial for monitoring the HDD bottleneck).

### 4.2 Centralized Logging (rsyslog)
All nodes forward logs to `MON-01`.
- **Linux:** Forwarded via `*. * @192.168.1.250:514`.
- **Windows:** Used **RSyslog Windows Agent** to forward Event Logs to the central syslog server.

### 4.3 Automated Remediation (n8n)
We deployed an **n8n** workflow ("Flex") to handle alerts.
1. **Trigger:** Prometheus Alertmanager sends a webhook to n8n.
2. **Logic:** n8n parses the JSON payload.
    - **Low Severity:** Trigger SSH node to restart the failing service (e.g., `systemctl restart apache2`).
    - **High Severity:** Send formatted alert to a private **Discord** channel.

## 5. Security Posture
- **Access:** Proxmox GUI accessible only via HTTPS (self-signed cert).
- **SSH:** Root login disabled (`PermitRootLogin no`). Key-based authentication only.
- **Updates:** Unattended upgrades enabled for security patches (including `intel-microcode` for CPU vulnerabilities).
- **Physical:** BIOS password set; boot from USB/CD disabled.

## 6. Performance Tuning
To mitigate the IOPS limitation of the single spinning HDD:
- **I/O Scheduler:** Switched to `noop` (or `deadline`) on the host and Linux guests to reduce kernel scheduling overhead.
```bash
echo noop > /sys/block/sda/queue/scheduler
```
- **Transparent Hugepages (THP):** Enabled to improve memory efficiency.

---
*Documentation generated from Project Sentinel deployment logs. Created by Amrit Deb Arpo.*
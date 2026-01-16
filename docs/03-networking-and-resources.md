# Network Configuration & Resource Allocation

## 1. Networking Setup
We configured a single Linux bridge (`vmbr0`) bound to the physical NIC (`enp3s0`). This bridge handles both management traffic and VM communication.

### `/etc/network/interfaces` configuration:
```text
auto enp3s0
iface enp3s0 inet manual

auto vmbr0
iface vmbr0 inet static
    address 192.168.1.250/24
    gateway 192.168.1.1
    bridge-ports enp3s0
```

## 2. Host Firewall (iptables)
A basic firewall was implemented on the management node to restrict inbound traffic to essential services only.

**Ruleset (`/etc/iptables.rules`):**
```bash
iptables -P INPUT DROP
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -j ACCEPT   # SSH
iptables -A INPUT -p tcp --dport 8006 -j ACCEPT # Proxmox GUI
iptables -A INPUT -p tcp --dport 9090 -j ACCEPT # Prometheus
iptables -A INPUT -p icmp -j ACCEPT             # Allow Ping
```

## 3. Resource Budgeting (8GB RAM Limit)
Operating with only 8GB of RAM required strict allocation. We leveraged **Kernel Samepage Merging (KSM)** to deduplicate memory pages between the Windows guests.

| VM/Service | RAM Allocated | Purpose |
| :--- | :--- | :--- |
| **Proxmox Host** | 1.0 GB | Hypervisor & Host Services |
| **Windows Server 2022** | 2.5 GB | Active Directory & DNS |
| **Ubuntu 23.10** | 2.0 GB | Monitoring (Prometheus/Grafana) |
| **Windows 10 Pro** | 1.5 GB | Client Workstation |
| **Overhead/Balloon** | ~1.0 GB | Dynamic Buffer |

### Engineer's Note: Memory Ballooning
Ensure the **Ballooning Device** is enabled in Proxmox VM settings. This allows the host to reclaim unused RAM from guests when the total usage exceeds the physical 8GB threshold.

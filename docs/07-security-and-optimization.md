# Security Posture & Performance Optimization

## 1. Security Hardening
This lab was treated as a production environment from day one.

### Access Control
- **Two-Factor Authentication (2FA):** Enabled on the Proxmox web interface using TOTP (Time-based One-Time Password).
- **SSH Restrictions:**
  - `PermitRootLogin no` set in `/etc/ssh/sshd_config`.
  - Only SSH key-based authentication is allowed; password auth is disabled.
- **Fail2Ban:** Installed on the Ubuntu management server to monitor failed login attempts and ban suspicious IPs.

### Network Isolation
The management interface is only accessible via HTTPS on port 8006. We used **nmap** scans from outside the lab network to verify that no management ports were exposed to the public internet.

## 2. Performance Optimization
Given the hardware limitations (1st Gen i7 and a single HDD), several tweaks were necessary to maintain responsiveness.

### I/O Scheduler Tuning
The default Linux I/O scheduler is not optimized for virtualization on a single mechanical disk. We switched to the `noop` scheduler to reduce CPU overhead and latency.
```bash
# Set scheduler to noop for the system disk
echo noop > /sys/block/sda/queue/scheduler
```
On guests, we used `deadline` or `noop` to prevent "I/O storms" when multiple VMs boot simultaneously.

### Memory Optimization
- **Transparent Hugepages (THP):** Enabled to improve memory page management.
- **KSM (Kernel Samepage Merging):** Active by default in Proxmox. This allowed us to run multiple Windows VMs that shared ~20-30% of their memory pages, effectively "stretching" our 8GB RAM.

## 3. Engineering Decisions
- **GPT over MBR:** We prioritized GPT for its robustness and support for larger disks, even on legacy BIOS.
- **No-Subscription Repo:** We chose stability over the enterprise repo to ensure we could always pull security updates without a license key.
- **Automation over Manual Fixes:** The use of n8n allows the lab to be "self-healing," which is a core enterprise requirement we wanted to simulate.

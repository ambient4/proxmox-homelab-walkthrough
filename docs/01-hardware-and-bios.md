# Hardware Selection & BIOS Hardening

## Hardware Audit
For this deployment, we utilized legacy enterprise-grade consumer hardware. While dated, the i7-920 provides sufficient threads for a small virtualization lab, provided memory is managed carefully.

| Component | Specification |
| :--- | :--- |
| **CPU** | Intel Core i7-920 (1st Gen, 2.66 GHz quad-core) |
| **Memory** | 8 GB DDR3 1333 MHz |
| **GPU** | NVIDIA GeForce GT 740 |
| **Storage** | 500 GB SATA III HDD |
| **Network** | Realtek RTL8111 Gigabit Ethernet (onboard) |

## BIOS Hardening & Configuration
Before installing Proxmox, the following BIOS settings were adjusted to ensure stability and support for hardware-assisted virtualization.

### 1. Virtualization Support
- **Intel VT-x:** Enabled (Required for KVM virtual machines).
- **Intel VT-d:** Enabled (Required for PCIe passthrough/Direct I/O).
- **Note:** In legacy BIOS, these are often found under "Advanced CPU Configuration".

### 2. Boot & Security
- **Fast Boot / Boot Booster:** Disabled. This ensures all hardware (especially NICs and RAID controllers) initializes fully before the OS loads.
- **Secure Boot:** Disabled. Since we are using a Debian-based installer and potentially unsigned kernels/drivers, Secure Boot can prevent the system from loading the bootloader.
- **OS Type:** Set to "Other OS" to prevent vendor-specific boot blocks.

### 3. Power Management
- **ACPI:** Enabled.
- **Restore on AC Power Loss:** Set to "Last State" to ensure the lab recovers automatically after a power outage.

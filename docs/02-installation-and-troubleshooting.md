# Installation & Troubleshooting

## Proxmox VE 9.1 Installation
The installation was performed via a USB flash drive in **BIOS/Legacy mode**. 

### 1. GRUB Bootloader Failure
**Symptom:** After a successful installation, the system rebooted to a blank screen or a `grub rescue>` prompt.
**Root Cause:** The installer defaulted to MBR partitioning on legacy BIOS, but residual GPT data or mismatched partition tables prevented the bootloader from locating the root partition.

**Solution:**
We entered the rescue shell from the installer and forced a clean GPT partition table:
```bash
# Enter fdisk (interactive)
fdisk /dev/sda
# g -> create a new empty GPT partition table
# w -> write changes and exit
```
Alternatively, using `parted`:
```bash
parted /dev/sda mklabel gpt
```

### 2. Realtek NIC "Flapping"
**Symptom:** Network connectivity dropped every ~30 seconds. System logs (`dmesg`) showed repeated Realtek PHY resets.
**Investigation:**
Checking the loaded module:
```bash
lspci -nnk | grep -A3 Realtek
```
The kernel was using the generic `r8169` driver, which is notoriously unstable with the RTL8111 chipset.

**Fix:**
Blacklist the unstable driver and install the dedicated `r8168` firmware:
```bash
# Blacklist the default driver
echo "blacklist r8169" >> /etc/modprobe.d/blacklist-realtek.conf

# Install the correct firmware
apt update
apt install firmware-realtek
# Or alternatively
apt install r8168-dkms

update-initramfs -u
reboot
```

### 3. APT Repository "401 Unauthorized"
**Symptom:** `apt update` fails because the system tries to reach the Proxmox Enterprise repository without a valid subscription.
**Fix:**
Switch to the `no-subscription` repository:
```bash
# Disable enterprise repo
sed -i 's/^/#/' /etc/apt/sources.list.d/pve-enterprise.list

# Add no-subscription repo
echo "deb http://download.proxmox.com/debian/pve bullseye pve-no-subscription" > /etc/apt/sources.list.d/pve-no-subscription.list

apt update
```

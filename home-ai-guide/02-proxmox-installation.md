---
---
# 02 — Proxmox Installation

[← Hardware Assembly](01-hardware-assembly.md) | [Next: External Storage →](03-external-storage.md)

---

{% include guide-toc.html toc=site.data.guide-toc %}

## Why Proxmox

Proxmox VE is a bare-metal hypervisor based on Debian. It runs Home Assistant OS as a proper VM (better than HA Supervised), passes the 780M iGPU through to the Ollama VM via VFIO (Phase 1) or the RTX 3090 (Phase 2), and manages Docker LXCs for homelab services — all from a single web UI.

---

## 2.1 Create a Bootable Proxmox USB

On another machine:

1. Download Proxmox VE ISO from `proxmox.com/downloads` (current version: **9.2-1**)
2. Flash to USB drive using Balena Etcher or `dd`:

```bash
# macOS/Linux — replace /dev/sdX with your USB device
dd if=proxmox-ve_9.2-1.iso of=/dev/sdX bs=1M status=progress
```

---

## 2.2 Install Proxmox

1. Boot the UM890 Pro from the USB drive (tap `F7` or `F11` for boot menu on POST)
2. Select **Install Proxmox VE (Graphical)**
3. Accept the EULA
4. **Target disk:** Select the WD Black SN770 1TB
5. **Location and timezone:** Set your timezone
6. **Password:** Set a strong root password — this is your hypervisor admin account
7. **Network configuration:**
   - Select the primary 2.5 GbE NIC (typically `enp2s0` or similar)
   - Set a static IP on your LAN (e.g., `192.168.1.10/24`)
   - Set your router as the gateway
   - Set a DNS server (your router IP, or `1.1.1.1`)
   - Set a hostname: e.g., `proxmox.home.arpa`
8. Review summary and click **Install**
9. Remove USB when prompted, system reboots

---

## 2.3 First Login

From any browser on your network:

```
https://192.168.1.10:8006
```

Accept the self-signed certificate warning. Login as `root` with the password you set.

### Create a separate SSH admin account

Use the Proxmox web UI's **Node → Shell** for this one-time setup. Keep the root account for recovery, but use a named account for routine SSH access. This is a local Linux account; it does not automatically grant Proxmox web-UI permissions.

Install SSH and sudo if needed, then create the account:

```bash
apt update
apt install -y openssh-server sudo
adduser homelab-admin
```

Add the **public** key from your client (the line from your `.pub` file; never copy the private key) to the account:

```bash
install -d -m 0700 -o homelab-admin -g homelab-admin /home/homelab-admin/.ssh
nano /home/homelab-admin/.ssh/authorized_keys
chown homelab-admin:homelab-admin /home/homelab-admin/.ssh/authorized_keys
chmod 0600 /home/homelab-admin/.ssh/authorized_keys
```

In the editor, paste the complete single-line public key and save. Grant passwordless sudo using a validated sudoers drop-in:

```bash
visudo -f /etc/sudoers.d/90-homelab-admin
```

Enter this one line, save, then validate the file:

```text
homelab-admin ALL=(ALL:ALL) NOPASSWD:ALL
```

```bash
chmod 0440 /etc/sudoers.d/90-homelab-admin
visudo -cf /etc/sudoers.d/90-homelab-admin
systemctl enable --now ssh
```

From another machine, verify `ssh homelab-admin@<proxmox-ip>` works and then run `sudo -n id -u` (expected output: `0`). `NOPASSWD:ALL` is full root-equivalent access; protect the SSH private key accordingly. If this account also needs Proxmox web-UI access, create a matching `homelab-admin@pam` principal and grant only the needed Proxmox role separately.

---

## 2.4 Remove Enterprise Repository (No Subscription)

Proxmox defaults to an enterprise repo that requires a paid subscription. Switch to the free repo:

In the Proxmox web UI: **<NodeName> → Shell**

```bash
# Disable enterprise repo
echo "Enabled: false" >> /etc/apt/sources.list.d/ceph.sources
echo "Enabled: false" >> /etc/apt/sources.list.d/pve-enterprise.sources

sed -i '/Enabled/c\Enabled: false' /etc/apt/sources.list.d/ceph.sources

# Add no-subscription repo
cat << EOF > /etc/apt/sources.list.d/ceph-no-subscription.sources
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF

# Update
apt update && apt full-upgrade -y
```

Reboot after upgrade:

```bash
reboot
```

---

## 2.5 Configure IOMMU for GPU Passthrough

This enables PCIe device passthrough to VMs — required for GPU passthrough to the Ollama VM.

> **Prerequisite:** IOMMU must be enabled in the BIOS before these steps have any effect. This was covered in [Hardware Assembly §Phase 2](01-hardware-assembly.md#phase-2-bios-configuration). If you skipped that section, go back and enable it now — the VM will hard-freeze on passthrough device start without it.

### Edit GRUB

```bash
vim /etc/default/grub
```

Find the line:
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet"
```

Change to:
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet iommu=pt"
```

> **AMD CPUs:** `amd_iommu=on` is no longer needed — IOMMU is enabled by default on current AMD CPUs and kernels. `iommu=pt` (passthrough mode) still needs to be set explicitly to reduce overhead for PCI passthrough workloads. On Intel systems, use `quiet intel_iommu=on iommu=pt` instead.

Save and update GRUB:

```bash
update-grub
```

### Load VFIO Modules

```bash
echo "vfio" >> /etc/modules-load.d/vfio.conf
echo "vfio_iommu_type1" >> /etc/modules-load.d/vfio.conf
echo "vfio_pci" >> /etc/modules-load.d/vfio.conf
```

### Bind iGPU to VFIO (Phase 1)

This reserves the 780M iGPU exclusively for the Ollama VM via passthrough. First, identify your iGPU's PCI IDs:

```bash
lspci -nn | grep -i amd
```

Look for the entry with "Hawk Point" or "Radeon 780M" or "VGA compatible controller" — note the IDs in brackets. Standard IDs are `1002:1900` (video) and `1002:1640` (audio), but confirm yours match.

Create the targeted VFIO binding:

```bash
vim /etc/modprobe.d/vfio.conf
```

```
options vfio-pci ids=1002:1900,1002:1640
```

> Use the IDs from `lspci -nn`. This binds only the iGPU to VFIO. In Phase 2, you will replace these IDs with the RTX 3090's IDs — see [eGPU Setup](11-egpu-setup.md).

### Update initramfs and Reboot

```bash
update-initramfs -u -k all
reboot
```

---

## 2.6 Verify IOMMU

After reboot, in the Proxmox shell:

```bash
dmesg | grep -e DMAR -e IOMMU
```

Look for any of these — any one is sufficient:
- `AMD-Vi: IOMMU performance counters supported`
- `Detected AMD IOMMU #0`
- `AMD-Vi: AMD IOMMUv2 loaded and initialized`

The exact message varies by kernel version. On recent kernels with UM890 Pro firmware 02.22.0058 you will see the first two, not the third. All confirm IOMMU is active.

Check IOMMU groups:

```bash
for d in /sys/kernel/iommu_groups/*/devices/*; do
  n=${d#*/iommu_groups/*}; n=${n%%/*}
  printf 'IOMMU Group %s ' "$n"
  lspci -nns "${d##*/}"
done | grep -E "AMD|NVIDIA" | sort -V
```

Note the PCI IDs for the 780M iGPU (format: `xxxx:xxxx`). Confirm they match what you put in `vfio.conf`.

---

## 2.7 Configure Storage

In the Proxmox web UI:

**Datacenter → Storage → local-lvm**

By default Proxmox splits the disk into `local` (ISOs, backups) and `local-lvm` (VM disks). The defaults are fine for a single-disk setup.

To add external USB SSDs later, see [External Storage](03-external-storage.md).

---

## 2.8 Disable Suspend/Sleep

Since this runs 24/7 for Home Assistant:

```bash
systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

---

## 2.9 (Optional) Configure a Second NIC for IoT VLAN

If you want network isolation for IoT devices (recommended for Home Assistant security):

- Assign the second 2.5 GbE port to a separate Linux bridge in Proxmox
- Proxmox web UI: **Node → Network → Create → Linux Bridge**
- Name it `vmbr1`, assign to the second NIC
- Attach the HA VM to `vmbr1` for IoT traffic and `vmbr0` for management

This is optional — skip if your router handles VLAN segmentation.

---

## Quick Reference

| Item | Value |
|---|---|
| Proxmox web UI | `https://<your-ip>:8006` |
| Web UI login | `root` + password you set |
| SSH login | `homelab-admin` + its configured public key |
| Shell access | Web UI → Node → Shell |

---

[← Hardware Assembly](01-hardware-assembly.md) | [Next: External Storage →](03-external-storage.md)

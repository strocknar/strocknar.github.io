---
---
# 08 — Home Assistant VM

[← Samba](07-samba.md) | [Next: Ollama + Open WebUI →](09-ollama-open-webui.md)

---

{% include guide-toc.html toc=site.data.guide-toc %}

## Why HA OS in a VM (Not Supervised)

Running Home Assistant OS in a Proxmox VM is the **officially supported** path recommended by the Home Assistant team. You get:

- Full Supervisor (add-on store, automated backups, OTA updates)
- Clean isolation from other services
- Snapshot/rollback via Proxmox if an update breaks something
- Better than HA Supervised on bare Debian

---

## 8.1 Install via Official Script

The Home Assistant team maintains an official Proxmox installation script. In the Proxmox shell:

```bash
bash -c "$(wget -qLO - https://github.com/community-scripts/ProxmoxVE/raw/main/vm/haos-vm.sh)"
```

> If this script returns a 404, check `https://github.com/community-scripts/ProxmoxVE` for the current script path — filenames occasionally change between releases.

This script is maintained by the community and is the standard method used by thousands of homelab users. It creates the VM with correct settings automatically.

Follow the prompts:
- **VM ID:** Accept default (e.g., `100`)
- **Machine type:** `q35` (required for PCIe passthrough compatibility)
- **HA OS version:** Select latest stable
- **RAM:** `4096` MB (4GB)
- **CPU cores:** `2`
- **Disk size:** `32GB`
- **Bridge:** `vmbr0` (or `vmbr1` if you set up IoT VLAN)

The script downloads the HA OS image, creates the VM, and starts it.

> **Set CPU type to `host` after creation.** The default Proxmox CPU type (`kvm64`) omits modern instruction sets (SSE4.2, AVX2) that voice add-ons like Piper and Whisper depend on. Before starting the VM for the first time:
> 1. HA VM → **Hardware** → **Processors**
> 2. Set **Type** to **`host`** (or `x86-64-v2-AES` if you need live migration)
> 3. Then proceed with first boot
>
> Without this, Piper will crash on startup with a NumPy `RuntimeError: X86_V2 not supported` error.

---

## 8.2 First Boot

In Proxmox web UI, select the HA VM → **Console**.

Wait 3–5 minutes for first boot. HA OS will show its IP address on the console. From a browser:

```
http://<haos-ip>:8123
```

Complete the Home Assistant onboarding wizard:
- Create your admin account
- Set your home location
- Skip device discovery for now

> Need to shutdown and set CPU from 'kvm' to 'host' so that Piper works later

---

## 8.3 Configure Static IP for HA VM

In HA web UI: **Settings → System → Network**

Set a static IP on the same subnet as Proxmox (e.g., `192.168.1.11`). Restart HA when prompted.

Update your router's DHCP reservations to lock this IP to the HA VM's MAC address for consistency.

---

## 8.4 Pass Through USB Devices (Zigbee/Z-Wave Dongles)

If you use a Zigbee coordinator (e.g., Sonoff Zigbee 3.0 USB) or Z-Wave stick, pass it through from Proxmox to the HA VM:

In Proxmox web UI: **HA VM → Hardware → Add → USB Device**

Select **Use USB Vendor/Device ID** and choose your dongle from the list. This ensures the same dongle is always passed through even if the USB port changes.

> Use Vendor/Device ID — not port — so it survives reboots regardless of which physical USB port the dongle lands on.

---

## 8.5 Install Essential Add-ons

In HA web UI: **Settings → Apps → Install App**. Install **Terminal & SSH** (the official add-on); do not install both SSH add-ons for the same purpose.

Install and start these add-ons:

| Add-on | Purpose |
|---|---|
| **Mosquitto Broker** | MQTT broker for device communication |
| **File Editor** | Edit HA config files from the web UI |
| **Terminal & SSH** | Web terminal and optional network SSH access |

### Enable network SSH to HAOS

The add-on's terminal is not a normal Linux account on the HAOS host. Configure SSH in the add-on itself using the [official Terminal & SSH instructions](https://github.com/home-assistant/apps/tree/master/ssh):

1. Open **Terminal & SSH → Configuration**.
2. Add your client's **public** key to `authorized_keys` (quote the full key line if the YAML editor requires it). Leave `password` empty to use key authentication.
3. Open the add-on's **Network** settings and assign a TCP port for `22/tcp` (for example, `22` if it is available on the LAN).
4. Save, start or restart the add-on, then test from a trusted LAN/Tailscale device with `ssh -p <configured-port> root@<haos-ip>`.

This gives a shell inside the add-on container with access to Home Assistant tools and `/config`; it does not create a general-purpose HAOS user or grant ordinary host root access. There is no HAOS `sudoers` setup, so `sudo NOPASSWD` does not apply. Do not expose this SSH port to the public internet.

---

## 8.6 Configure HA Backups to Proxmox Storage

HA OS backups can be stored on the Proxmox host via a network share or Samba add-on.

**Simple approach:** Install the **Samba share** add-on in HA, mount the share on Proxmox, and copy backups there. A full setup is out of scope here — the important thing is that HA has automated backup enabled.

**Settings → System → Backups → Automatic backups: On**

Set frequency to weekly and retain 3 copies.

---

## 8.7 Proxmox VM Snapshot (Before Major Updates)

Before updating HA OS or major integrations:

In Proxmox web UI: **HA VM → Snapshots → Take Snapshot**

Name it `pre-update-YYYY-MM-DD`. If the update breaks something, restore the snapshot in under 30 seconds.

---

## 8.8 Reverse Proxy Configuration

If you plan to access HA through Nginx Proxy Manager with a custom domain (section 3.8), these settings must be in `configuration.yaml` or HA will return `400 Bad Request` through the proxy.

Open `configuration.yaml` using the **File Editor** add-on (**Settings → Apps → File Editor → Open Web UI**):

```yaml
homeassistant:
  external_url: "https://ha.yourdomain.com"
  internal_url: "http://<ha-vm-ip>:8123"

http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 127.0.0.1
    - 172.16.0.0/12    # Docker bridge range — covers NPM container IP
    - 192.168.0.0/16   # Your LAN, if NPM is on a different host
  ip_ban_enabled: true
  login_attempts_threshold: 5
```

- `external_url` — used by webhooks, automations, and the Companion mobile app to generate URLs. Without it, any automation or integration that self-references will produce a broken bare IP link.
- `internal_url` — tells the Companion app to connect directly to HA on your LAN instead of going through NPM, which is faster and works even if NPM is down.
- `trusted_proxies` — HA rejects proxied requests unless the forwarding proxy's IP is explicitly listed here. `172.16.0.0/12` covers the default Docker bridge network.

Restart HA after saving.

---

## RAM Allocation Note

4GB is sufficient for Home Assistant with 20–50 devices. If you add many integrations or run heavy automations, increase to 6GB:

Proxmox web UI: **HA VM → Hardware → Memory → Edit → 6144 MB**

Shut down the VM first, make the change, restart.

---

[← Samba](07-samba.md) | [Next: Ollama + Open WebUI →](09-ollama-open-webui.md)

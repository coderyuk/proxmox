# Proxmox VE Homelab Setup Guide (Offline & Hostel-Ready)

A complete, step-by-step guide to installing and configuring **Proxmox VE 9.3** on your spare PC for cybersecurity labs and self-hosted services—designed to work offline at home and seamlessly in a hostel without network admin privileges.

---

## Hardware Profile & Resource Strategy

this is specific to my setup and you will have different for your setup

- **CPU:** Intel Pentium G4400 (2 Cores / 2 Threads @ 3.30 GHz, VT-x & VT-d enabled)
- **RAM:** 8 GB DDR4-2133 (2 of 4 slots open for future upgrades)
- **Storage:** 256 GB SSD (OS, containers, VMs) _(1 TB HDD disconnected for now)_
- **BIOS:** UEFI Mode, Secure Boot Off, Virtualization Enabled

### Resource Guidelines

- **Use `ext4` (LVM-Thin), NOT ZFS:** ZFS caching will consume half of your 8 GB RAM.
- **LXC-First Approach:** Run always-on services (FileBrowser, Pi-hole, Tailscale) in lightweight LXC containers (~100–300 MB RAM each).
- **On-Demand VMs:** Spin up heavier lab VMs (OPNsense, OWASP Juice Shop, vulnerable CTF boxes) only when actively practicing, and stop them when done.

---

## Phase 1: Hardware & Network Prep

> **WARNING:** Installing Proxmox will completely wipe the 256 GB SSD (removing Windows 8.1). Back up any important files first.

1. **Disconnect the 1 TB HDD:** Power off the PC, unplug it, and disconnect the SATA cable from the 1 TB HDD so you cannot accidentally format it.
2. **Connect Peripherals:** Plug in a monitor and keyboard (only needed for the initial install) and an **Ethernet cable**.
3. **Choose Your Network Strategy (See Hostel Section Below):**
   - **Recommended (Works at Home & Hostel):** Direct Ethernet cable from your laptop (`10.42.0.10/24`).
   - **Home Router LAN:** Plug into your home router and pick a free static IP (e.g., `192.168.1.50/24`).

---

## Phase 2: Download & Flash Proxmox VE 9.3

1. Download the **Proxmox VE 9.3 ISO Installer** (`proxmox-ve_9.3-1.iso`) from [proxmox.com/en/downloads](https://www.proxmox.com/en/downloads).
2. Flash it to an 8 GB+ USB drive:
   - **Linux:** Identify your USB device with `lsblk` (e.g., `/dev/sdb`, _not_ `/dev/sdb1`) and run:

![](images/lsblkresult.png)
first change folder and check if the folder has the Installation file
`bash
     cd ~/Downloads && ls -lh proxmox*.sso
     sudo dd if=proxmox-ve_9.3-1.iso of=/dev/sdb bs=1M conv=fdatasync status=progress
     `

- **Windows:** Use **Ventoy** or **Rufus**. If using Rufus, select **Write in DD Image mode** when prompted.

---

## Phase 3: BIOS Tweak & Proxmox Installation

1. **Optional BIOS Setting (MSI Board):** Tap `Del` at boot → **Settings → Advanced → Power Management Setup** → set **Restore after AC Power Loss** to **Power On**. Save and exit.
2. **Boot USB:** Tap `F11` at startup to open the MSI Boot Menu and select your UEFI USB drive.
3. **Installer Steps:**
   - Select **Install Proxmox VE (Graphical)** and accept the EULA.
   - **Target Harddisk:** Select the **256 GB SSD**. Click **Options** and confirm filesystem is **ext4**.
   - **Location & Time Zone:** Country `India`, Time zone `Asia/Kolkata`, Keyboard `U.S. English`.
   - **Password & Email:** Set a strong `root` password and enter an email address.
   - **Management Network Configuration:**
     - _Management Interface:_ Select the active Ethernet port.
     - _Hostname (FQDN):_ `pve.home.arpa`
     - _IP Address (CIDR):_ `10.42.0.10/24` _(if using Direct Ethernet to laptop)_ or `192.168.1.50/24` _(if using home router)_.
     - _Gateway:_ `10.42.0.1` _(Direct Ethernet)_ or your router IP (e.g., `192.168.1.1`).
     - _DNS Server:_ `1.1.1.1` (or your gateway IP).
   - Click **Install**. Remove the USB drive when the PC reboots.

_Verification:_ The screen will display `https://<your-ip>:8006/`. You can now unplug the monitor and keyboard and run the server headless.

---

## Phase 4: First Login & Free Updates Setup

1. From your laptop browser, open `https://<your-proxmox-ip>:8006` and accept the self-signed certificate warning.
2. Log in with:
   - **User name:** `root`
   - **Password:** Your installer password
   - **Realm:** `Linux PAM standard authentication`
   - Dismiss the _"No valid subscription"_ popup.
3. **Switch to Free (No-Subscription) Repositories** _(requires temporary internet)_:
   - Left sidebar → Click your node (`pve`) → **Updates** → **Repositories**.
   - Disable `pve-enterprise` and the enterprise `ceph` repository.
   - Click **Add** → select **No-Subscription** → click **Add**.
   - Go to **Updates** → **Refresh** → **Upgrade**.
   - _(CLI Tip: Always update Proxmox with `apt update && apt full-upgrade`, never plain `apt upgrade`.)_
4. Reboot if a kernel update was installed (`Node → Reboot`).

---

## Phase 5: First Container, Snapshots & Isolated Lab Network

### 1. Create Your First LXC Container

1. Left sidebar → `local` → **CT Templates** → **Templates** → download **debian-13-standard** (or upload it manually if offline).
2. Click **Create CT** (top right):
   - **General:** Hostname `test-lab`, **Unprivileged container** checked, set root password.
   - **Template:** Select the Debian template.
   - **Disks:** `local-lvm`, `8` GiB.
   - **CPU:** `1` core | **Memory:** `512` MiB (Swap `512` MiB).
   - **Network:** Bridge `vmbr0`, IPv4 `DHCP` (or static IP on your subnet).
   - **Confirm:** Check **Start after created** → **Finish**.
3. Open **Console** on the container and test connectivity.
4. **Test Snapshots:** Go to **Snapshots** → **Take Snapshot** (`clean-base`). Create a dummy file inside the container, then click **Rollback** to verify instant recovery.

### 2. Create an Isolated Virtual Switch (`vmbr1`) for Security Labs

This creates an internal virtual switch disconnected from your physical network so vulnerable machines and network attacks stay safely isolated:

1. Click your node (`pve`) → **System** → **Network** → **Create** → **Linux Bridge**.
2. **Name:** `vmbr1`
3. Leave **IPv4/CIDR**, **Gateway**, and **Bridge ports** blank.
4. Check **VLAN aware** (enables 802.1Q VLAN labs).
5. Click **Create**, then click **Apply Configuration**.

---

## Working Offline & Running in a Hostel

Proxmox requires a static IP, so you should **never** plug it directly into an unstable, shared hostel network. Keep it on your own private mini-network instead.

### Working Offline at Home (No Internet)

- **Works 100% offline:** Installing Proxmox, using the Web UI over local LAN, configuring VLANs/bridges, and running already-downloaded VMs/containers.
- **Getting templates/updates without home internet:**
  - Download LXC templates/ISOs on your laptop using mobile data and upload them via `local → CT Templates → Upload`.
  - Or temporarily tether your phone to the Proxmox PC via USB, or share your laptop's internet over Ethernet (Option A below).

### Hostel Option A: Direct Ethernet to Laptop (Free — Recommended)

Works identically at home and in your hostel with zero router needed and full 1 Gbps local speed.

1. Connect an Ethernet cable directly between your **laptop** and the **Proxmox PC**.
2. On your laptop (Linux), open **NetworkManager** (`nm-connection-editor`) → edit Wired Ethernet → **IPv4 Settings** → set Method to **Shared to other computers**.
   - Your laptop automatically takes `10.42.0.1/24` and shares whatever Wi-Fi or 5G hotspot it is connected to via NAT.
3. Use `10.42.0.10/24` (Gateway `10.42.0.1`) on Proxmox.
4. Even when hostel Wi-Fi drops, your local lab stays 100% reachable and invisible to campus IT.

### Hostel Option B: Personal Mini-Router (~₹1,200–₹2,000)

Best if you want the server running in the corner and accessible wirelessly from both your laptop and phone.

1. Set a basic router (e.g., TP-Link WR840N / Mercusys / GL.iNet) to **WISP / Wireless Client** mode (or connect its WAN port to a hostel Ethernet jack).
2. Create your own permanent private LAN (e.g., `192.168.50.0/24`) and assign Proxmox `192.168.50.10`.
3. Connect your laptop and phone to your mini-router's Wi-Fi. Your internal lab IP never changes even if hostel internet drops.

### Changing Proxmox's IP Later (If Moving Networks)

If you ever switch subnets, you do not need to reinstall Proxmox. Simply edit two files on the Proxmox host:

1. `/etc/network/interfaces` — update `address` and `gateway` under `vmbr0`.
2. `/etc/hosts` — update the IP next to `pve.home.arpa`.
3. Run `systemctl restart networking` (or reboot).

---

## Ideas to Deploy Next on Proxmox

- **Networking Lab:** OPNsense/pfSense or VyOS VM on `vmbr1` to practice VLANs, OSPF, NAT, and firewall rules.
- **Isolated Pentest Range:** Debian + Docker VM running **OWASP Juice Shop** and **DVWA** for legal `ffuf` and Burp Suite practice.
- **Always-On LXCs:** **Pi-hole** (local DNS/ad-blocking), **FileBrowser** (cloud storage once you reconnect the 1 TB HDD), and **Tailscale** (remote access).
- **Blue-Team Detection:** **Suricata** IDS container to monitor and alert on your own scans.


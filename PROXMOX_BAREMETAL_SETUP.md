# Proxmox VE Bare-Metal Server Setup (Step-by-Step)

Last updated: 2026-03-19

This guide is a practical runbook for installing and preparing a single Proxmox VE node on dedicated hardware.

## 1. Plan the Deployment

1. Confirm your use case:
- Home lab / testing
- Production workloads

2. Decide filesystem before install:
- `ext4` or `xfs` with LVM: simple and common
- `ZFS`: snapshots + software RAID, needs more RAM

3. Record your baseline settings:
- Hostname (example: `pve01.example.com`)
- Static management IP/CIDR
- Gateway
- DNS servers
- Timezone

## 2. Validate Hardware and Firmware

1. Use 64-bit server hardware and supported virtualization CPU extensions:
- Intel VT-x/VT-d or AMD-V/AMD-Vi enabled in BIOS/UEFI

Notes:
- Intel VT-x/AMD-V is required for KVM virtualization.
- VT-d/AMD-Vi is specifically needed for PCI(e) passthrough.

2. Recommended:
- ECC RAM for production
- Separate disks for OS/VM storage when possible
- UPS for power protection

3. In BIOS/UEFI:
- Enable virtualization extensions
- Set correct boot mode (UEFI typically preferred)
- Enable boot from USB
- If using older installer media, disable Secure Boot as required by that installer version

## 3. Download Proxmox VE ISO and Create Bootable USB

1. Download official Proxmox VE ISO from Proxmox Downloads.
2. Verify checksum/signature from official source.
3. Write ISO to USB using your preferred tool.

Linux example:

```bash
sudo dd if=proxmox-ve.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

Replace `/dev/sdX` with the correct USB device (not a partition).

## 4. Install Proxmox VE on Bare Metal

1. Boot server from USB.
2. In installer menu, choose one:
- `Install Proxmox VE (Graphical)` (default)
- `Install Proxmox VE (Terminal UI)` if GPU/driver compatibility issues occur

3. Accept EULA.
4. Select target disk(s).

Important:
- Installation wipes selected disk(s).
- Do not place ZFS on top of hardware RAID.

5. Open `Options` and set:
- Filesystem (`ext4`, `xfs`, `ZFS`, etc.)
- Advanced LVM or ZFS parameters only if needed

6. Set location, timezone, keyboard.
7. Set strong `root` password and admin email.
8. Configure management network:
- Select active NIC
- Set static IP, netmask/CIDR, gateway, DNS
- Prefer static address for hypervisor management

9. Confirm summary and install.
10. Remove USB and reboot.

## 5. First Login and Basic Verification

1. Open web UI:

```text
https://<management-ip>:8006
```

2. Login with:
- Username: `root`
- Realm: `pam`

3. Verify node values:
- Hostname resolves correctly
- Timezone/time is correct
- Management IP/gateway are correct

4. Optional shell checks:

```bash
hostnamectl
ip a
ip route
pveversion -v
```

## 6. Configure Update Repositories Correctly

Proxmox requires valid Debian + Proxmox repositories for updates.

### Option A (recommended): Configure from Web UI

1. Node -> `Repositories`.
2. If no paid subscription, disable `pve-enterprise`.
3. Enable `pve-no-subscription` for non-production or lab use.
4. Ensure Debian base repositories are enabled.
5. Node -> `Updates` -> `Refresh`.

### Option B: Configure with CLI (deb822 style)

Set the correct suite for your installed major version:
- Proxmox VE 9: `trixie`
- Proxmox VE 8: `bookworm`

Disable enterprise (if unused):

```bash
sudo editor /etc/apt/sources.list.d/pve-enterprise.sources
```

In the `pve-enterprise` stanza, ensure this line exists:

```text
Enabled: no
```

Create/adjust no-subscription source:

```bash
sudo tee /etc/apt/sources.list.d/proxmox.sources >/dev/null <<'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
```

If you are on Proxmox VE 8, replace `Suites: trixie` with `Suites: bookworm`.

Then update:

```bash
sudo apt update
sudo apt full-upgrade -y
```

Note:
- `pve-no-subscription` is intended for testing/non-production.
- Production systems should use enterprise repo with a valid subscription.

## 7. Configure Network Bridge for VMs

Default install usually creates Linux bridge `vmbr0` mapped to your management NIC.

1. Check bridge in Node -> `System` -> `Network`.
2. Ensure `vmbr0` has your management IP and correct bridge ports.
3. Apply changes carefully to avoid locking yourself out.

CLI quick check:

```bash
cat /etc/network/interfaces
```

## 8. Configure Storage for VM Disks and Backups

1. Datacenter -> `Storage`:
- Verify local storage (`local`)
- Verify VM disk storage (`local-lvm` or ZFS pool)

2. Add additional storage if needed:
- NVMe/SATA local storage
- NFS
- SMB/CIFS
- iSCSI
- Ceph (for clustered designs)

3. Keep backups separate from primary VM disk storage when possible.

## 9. Harden and Prepare for Production

1. Apply all updates:

```bash
sudo apt update && sudo apt full-upgrade -y
```

2. Configure firewall:
- Datacenter firewall policy
- Node firewall policy
- Allow only required ports (at least SSH and 8006 from trusted networks)

3. Configure time sync (NTP) and DNS reliability.
4. Configure email notifications for alerts.
5. Create non-root admin users, preferably assign permissions via groups, and follow least privilege roles.
6. Restrict SSH:
- Key-based auth
- Disable password auth where possible
- Limit source IPs

## 10. Create a Baseline Backup Strategy

1. Add backup target storage (NFS/SMB/Proxmox Backup Server recommended).
2. Create scheduled backup jobs based on your RPO/RTO (for example daily or more frequent).
3. Test restore of at least one VM/container.

## 11. Validate Host Health

Run:

```bash
pveversion -v
pvesm status
df -h
free -h
systemctl --failed
```

Check:
- No failed services
- Sufficient free storage and RAM
- Repository and updates healthy

## 12. Create Your First VM Safely

1. Upload ISO to storage (`local` -> ISO Images).
2. Create VM with:
- `q35` machine type (when suitable)
- VirtIO SCSI controller
- VirtIO network adapter
- Guest agent enabled

3. Install guest OS.
4. Install `qemu-guest-agent` in guest and enable it.
5. Snapshot/backup after baseline configuration.

## Common Pitfalls to Avoid

- Installing Proxmox on disks containing needed data (installer wipes disks)
- Running ZFS on top of hardware RAID
- Using DHCP for hypervisor management IP in production
- Skipping update repository configuration post-install
- Not testing backups/restores

## Optional: Troubleshooting Installer Boot Issues

If installer graphics fail on unusual hardware:
1. Use `Install Proxmox VE (Terminal UI)`.
2. Add `nomodeset` kernel parameter from installer boot menu.

## Troubleshooting Common Post-Install Issues

### 1. Web UI Connection Timed Out (Subnet Mismatch)
**Problem:** The browser shows "ERR_CONNECTION_TIMED_OUT" when trying to reach `https://<ip>:8006`.
**Cause:** Your Proxmox server IP was set to a different subnet (e.g., `192.168.100.x`) than your router/management computer (e.g., `192.168.10.x`).
**Solution:**
1. Log in to the physical server console using the connected keyboard and monitor.
2. Edit the network interfaces file:
   ```bash
   nano /etc/network/interfaces
   ```
3. Change the `address` and `gateway` lines under `vmbr0` to match your actual network subnet. Save and exit (Ctrl+X, Y, Enter).
4. Update the hosts file to reflect the new IP:
   ```bash
   nano /etc/hosts
   ```
5. Reboot the server for changes to take effect: `reboot`

### 2. Forgotten Root Password
**Problem:** You are locked out of the web UI and physical console because the `root` password is lost immediately after install.
**Solution:**
1. Reboot the physical server.
2. At the blue Proxmox GRUB boot menu, use the arrow keys to stop the countdown timer.
3. Highlight the primary `Proxmox VE GNU/Linux` entry and press the **`e`** key to edit.
4. Scroll down to the line starting with `linux`. Go to the very end of this line, add a space, and append: `init=/bin/bash`
5. Press **Ctrl + X** to boot into the emergency shell.
6. At the `root@(none):/#` prompt, remount the locked filesystem as read/write:
   ```bash
   mount -o remount,rw /
   ```
7. Reset the password:
   ```bash
   passwd
   ```
   *(Keystrokes will be invisible for security while typing. Press Enter, confirm, and press Enter again).* 
8. Reboot the system to normal operations:
   ```bash
   exec /sbin/init
   ```

## Official References Used

- Proxmox VE Get Started page
- Proxmox VE Documentation Index (current release)
- Proxmox VE Installation wiki page
- Proxmox VE Package Repositories wiki page

These pages are the canonical sources for any release-specific changes.

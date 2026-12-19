---
title: "UTM Shared Folder Not Working: Restore the Missing Windows 11 ARM Drive"
description: "Diagnose why UTM's shared folder never appears in Windows 11 ARM, check the SPICE guest tools and virtiofs state, and restore the drive safely."
seo_title: "UTM Shared Folder Not Working: Fix the Missing Windows 11 ARM Drive"
seo_description: "Diagnose why UTM's shared folder never appears in Windows 11 ARM, check the SPICE guest tools and virtiofs state, and restore the drive safely."
keywords:
  - "utm shared folder not working"
date: "2026-11-14T19:53:00+08:00"
publishDate: "2026-11-14T19:53:00+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

**UTM shared folder not working** almost always means one of two things: the SPICE WebDAV service inside Windows is not running, or the folder was never attached to the VM in UTM's settings. The drive letter is not missing because Windows is broken; it is missing because nothing is presenting it to Windows yet.

This guide walks through the checks in order, from the UTM configuration outward to the guest services, so you can confirm which layer is failing before changing anything.

## Quick triage: match the symptom to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| No drive letter in File Explorer at all | Shared directory not enabled in UTM, or SPICE WebDAV service stopped | UTM Settings > Sharing, then `sc query spice-webdavd` in Windows |
| Drive appears but is empty or shows 0 bytes | Host path moved, renamed, or macOS permission denied | Confirm the folder still exists at the exact path and is readable by your user |
| Drive appears, then disappears after reboot | Service set to Manual start, or guest tools not installed | `sc qc spice-webdavd` and check Start Type |
| Explorer hangs when opening the drive | Large directory tree, or host folder on an external/network volume | Test with a small local folder first |
| Works in one VM, fails in another | Per-VM sharing config, not a host-wide fault | Compare each VM's Sharing tab |

## Confirm the UTM side before touching Windows

Open UTM, select the Windows 11 ARM VM, and click Edit. Go to the Sharing section. A shared directory must be listed there with a host path and a name. If the list is empty, Windows has nothing to mount and no amount of guest-side work will help.

Check three things in that panel:

1. The host path exists. Use Finder or Terminal to confirm it.
2. The path is a local APFS volume, not an iCloud Drive folder or a network share that may be unmounted.
3. The share name contains no spaces or unusual characters. Rename it to something plain like `shared` if it does.

You can also inspect the VM's configuration file directly. UTM stores bundles under `~/Library/Containers/com.utmapp.UTM/Data/Documents/`. Each VM is a `.utm` bundle containing `config.plist`. Read the sharing entries with:

```bash
cd ~/Library/Containers/com.utmapp.UTM/Data/Documents/
plutil -p "Windows11.utm/config.plist" | grep -A6 -i "SharedDirectory"
```

If that returns nothing, the share is not configured. Add it in the GUI, save, and fully shut down the VM (not suspend) before starting it again.

## Check the guest services inside Windows 11 ARM

UTM presents shared folders through SPICE WebDAV. That requires the SPICE guest tools to be installed in Windows and the WebDAV service to be running. Open an elevated PowerShell inside the VM and check:

```powershell
Get-Service spice-webdavd | Format-List Name, Status, StartType
Get-Process spice* -ErrorAction SilentlyContinue
```

If the service is missing entirely, the guest tools are not installed. Mount the UTM guest tools ISO from the VM's drive menu, run the installer, and reboot. If the service exists but is Stopped, start it and set it to Automatic:

```powershell
Set-Service spice-webdavd -StartupType Automatic
Start-Service spice-webdavd
```

Then check whether Windows sees the WebDAV endpoint. SPICE exposes it on a local port, and the drive is mapped to a UNC-style path. Test reachability:

```powershell
Test-NetConnection -ComputerName localhost -Port 9840
net use
```

If the port is closed, the service is not actually listening, and the drive will never appear regardless of what UTM shows.

## Rule out the network layer first

SPICE WebDAV traffic stays on the virtual NIC. If the adapter inside Windows is missing or has no address, the shared folder will fail even when the service is running. This is the same failure mode covered in [UTM Network Not Working: Fix the Missing Adapter in Windows 11 ARM](/guides/utm-windows-11-arm-mac-utm-network-not-working-1794645967-5/). Confirm `ipconfig` returns a valid address before continuing.

If the VM also refuses to shut down cleanly or takes minutes to stop, the guest is likely in a bad state and services may not start correctly at boot. That pattern is described in [UTM Windows 11 ARM Slow or Won't Shut Down: A Controlled Diagnosis](/guides/utm-windows-11-arm-mac-utm-virtual-machine-slow-1794645983-7/).

## Safe repair sequence

Work in this order and stop as soon as the drive appears.

1. Shut down the VM completely. Suspended VMs do not re-read sharing configuration reliably.
2. In UTM Edit > Sharing, remove the broken entry and re-add the folder with a simple name.
3. Start the VM and confirm the SPICE WebDAV service is Running and Automatic.
4. If the drive still does not appear, reinstall the guest tools ISO and reboot.
5. As a last resort, remove the existing mapping and let Windows recreate it:

```powershell
net use * /delete /y
```

Do not delete or reformat the virtual disk to fix a sharing problem. The share is a host-side mount, not a partition.

## Verification pass condition

You are done when all of these are true at the same time:

- `Get-Service spice-webdavd` reports Running with StartType Automatic.
- File Explorer shows the shared drive under This PC with a drive letter.
- A test file created on the macOS side appears inside the VM within a few seconds, and a file created in Windows appears on the host.
- The drive survives one full shutdown and restart of the VM.

If the drive appears but files do not sync, the problem is host permissions, not the service. Check that the macOS folder is readable by your user account and not inside a protected location like Desktop or Documents without Full Disk Access granted to UTM.

## Backup and rollback

Before changing sharing settings, take a UTM snapshot so you can return to a known-good state. If snapshots themselves are misbehaving, see [UTM Snapshots Not Restoring: Fix a Slow or Unbootable Windows 11 ARM VM](/guides/utm-windows-11-arm-mac-utm-snapshots-not-restoring-1794660814-1/).

To roll back a sharing change without a snapshot, shut down the VM, reopen Edit > Sharing, restore the previous path, and start again. Keep a copy of `config.plist` before editing it by hand:

```bash
cp "Windows11.utm/config.plist" "Windows11.utm/config.plist.bak"
```

If the VM will not boot after a configuration change, restore the backup file and start the VM again.

## When the environment is more complex

If you are running multiple VMs, external volumes, or a managed Mac with restricted permissions, the failure may sit outside UTM entirely. The [diagnostic kit](/diagnostic-kit/) collects the host and guest state needed to isolate that. For hands-on help with a stubborn setup, you can [book a consultation](/#consult).

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## FAQ

### Why does my shared folder show up but stay empty in Windows 11 ARM?

An empty drive usually means the host path is valid but macOS is denying read access. Grant UTM Full Disk Access in System Settings > Privacy & Security, then restart the VM. Also confirm the folder is not inside iCloud Drive, which can evict files and confuse the WebDAV mount.

### Do I need to reinstall Windows to fix a missing shared folder?

No. The shared folder is a host-side mount presented through SPICE. Reinstalling the guest tools and restarting the WebDAV service resolves most cases. Reinstalling Windows is unnecessary and risks data loss.

### Why does the shared drive disappear after every reboot?

The SPICE WebDAV service is likely set to Manual start. Set it to Automatic with `Set-Service spice-webdavd -StartupType Automatic` and confirm it survives a full shutdown and restart.

### Can I use a folder on an external drive as a shared folder?

Yes, but the external volume must be mounted before the VM starts. If it is unmounted or renamed, the drive will appear empty or fail to mount. Use a stable local path and avoid network shares for reliability.

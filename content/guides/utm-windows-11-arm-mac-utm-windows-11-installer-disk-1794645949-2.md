---
title: "UTM Windows 11 Installer Disk Loop: Fix the Reboot Cycle"
description: "Diagnose why the UTM Windows 11 installer disk keeps rebooting into setup, then repair boot order, ISO attachment, and disk layout with a rollback plan."
seo_title: "UTM Windows 11 Installer Disk: Stop the Setup Reboot Loop"
seo_description: "Diagnose why the UTM Windows 11 installer disk keeps rebooting into setup, then repair boot order, ISO attachment, and disk layout with a rollback plan."
keywords:
  - "utm windows 11 installer disk"
date: "2026-11-14T19:53:00+08:00"
publishDate: "2026-11-14T19:53:00+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

The VM restarts, shows the Windows logo, and lands back on the same setup screen — usually because the installer disk is still first in the boot order, or because the ISO and the virtio disk were attached in a way that makes UEFI keep re-entering setup. The fix is almost always configuration, not a corrupted Windows image.

This guide treats the **utm windows 11 installer disk** as the single object under investigation: what it is attached as, where it sits in the boot sequence, and what the guest sees after the first reboot. Work through the checks in order; each one eliminates a class of cause rather than guessing.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Setup restarts at "Installing Windows" or right after the first reboot | ISO still mounted and booted ahead of the target disk | UTM boot order and whether the ISO is attached as a removable drive |
| "Press any key to boot from CD or DVD" appears every cycle | Installer media is first in the boot list | Remove or demote the ISO entry after the file-copy phase |
| Setup reports no disk, or the disk list is empty | virtio storage driver not loaded, or disk attached to the wrong bus | Disk interface in UTM settings; virtio-win ISO availability |
| Loop starts only after you added a second drive or shared folder | Boot entry order changed when the new device was added | Compare the boot list before and after the change |
| Same screen repeats with no progress bar movement | Installer is re-reading the ISO, not the installed system | Detach ISO, then boot the virtio disk alone |

## Reproduce the loop deliberately

Before changing anything, confirm the loop is deterministic. A loop that only happens once is often a normal first reboot; a loop that repeats three times is a configuration fault.

1. Open UTM, select the VM, and choose **Edit** to inspect the configuration.
2. Note the drive list: which entry is the ISO, which is the virtio disk, and which bus each uses.
3. Start the VM and watch the first reboot. Note the exact screen where it returns.
4. Shut the VM down from the UTM toolbar rather than closing the window.

UTM stores each VM as a `.utm` bundle. The configuration file you want is inside it:

```bash
# List the bundle contents
ls -la ~/Library/Containers/com.utmapp.UTM/Data/Documents/

# Inspect the VM config for drive and boot entries
plutil -p ~/Documents/MyVM.utm/config.plist | grep -A4 -i "drive\|boot"
```

If you prefer the GUI, the same information is under **Edit → Drives** and **Edit → System → Boot Order**. The plist is useful because it shows the order the firmware actually uses, which the GUI sometimes renders ambiguously when several drives share a bus.

For console-level evidence, open the VM's serial console from the UTM toolbar and watch for repeated `BdsDxe: starting Boot` lines. Repeated boot attempts against the same device confirm the firmware is cycling through the installer media rather than the installed disk.

## Repair the installer disk configuration

Make one change at a time and re-test. Changing three settings at once makes the result unreadable.

**Step 1 — Detach the ISO after the file-copy phase.** The installer needs the ISO only until it stages files and reboots. If the ISO remains attached and bootable, UEFI will happily boot it again. Remove the ISO from **Edit → Drives**, or move it below the virtio disk in the boot order.

**Step 2 — Confirm the target disk is on the virtio bus.** Windows 11 ARM needs the virtio storage driver during setup. If the disk is attached as USB or IDE, setup may not see it, and a partially configured install can leave the firmware with no valid boot target. Check the drive's interface in **Edit → Drives** and confirm the virtio-win ISO is attached as a second removable drive if you are loading drivers manually.

**Step 3 — Fix the boot order explicitly.** In **Edit → System → Boot Order**, place the virtio disk first and the ISO last. If the firmware ignores the order, remove the ISO entirely for the post-install boot.

**Step 4 — Verify the disk layout.** A disk with a leftover EFI partition from a previous attempt can confuse setup. Boot the installer once, open the disk selection screen, delete all partitions on the target disk, and let setup create them fresh. This is destructive; see the rollback section before you do it.

If setup still cannot see the disk after these steps, the problem is driver-side rather than boot-order-side. The companion guide on [the installer failing to find the virtual disk](/guides/utm-windows-11-arm-mac/) covers the driver-loading sequence in detail.

## Verification pass condition

Treat the repair as complete only when all of the following hold in one uninterrupted run:

- The VM boots past the Windows logo into the desktop or OOBE without returning to setup.
- The serial console shows a single boot attempt against the virtio disk, not a repeating sequence.
- **Edit → Drives** shows the ISO detached, or attached but not first in the boot order.
- A clean shutdown and restart from the UTM toolbar lands on the desktop again.

If the loop persists after a clean shutdown and restart, the install itself is incomplete rather than the boot order being wrong. The guide on [breaking the restart cycle before setup completes](/guides/utm-windows-11-arm-mac-utm-windows-11-install-loop-1794660818-2/) walks through the remaining installer-stage causes.

## Backup and rollback

Before deleting partitions or reattaching drives, take a snapshot so you can return to a known state.

1. With the VM shut down, choose **Snapshot** from the UTM toolbar and name it `pre-installer-fix`.
2. Export the `.utm` bundle to a second location as a cold backup.
3. Make your configuration change and run the verification pass.
4. If the VM fails to boot or the loop worsens, restore the snapshot and re-export the bundle.

Snapshots are not a substitute for the cold copy; if a snapshot fails to restore, the guide on [snapshots not restoring](/guides/utm-windows-11-arm-mac-utm-snapshots-not-restoring-1794660814-1/) explains how to recover a slow or unbootable VM.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## FAQ

### Why does Windows 11 setup keep restarting at the same screen in UTM?

Because the firmware is booting the installer media again instead of the disk it just wrote. Detach the ISO or move it below the virtio disk in the boot order, then boot the VM with only the target disk attached.

### Should the ISO stay attached after the first reboot?

No. Once setup has staged files and rebooted, the ISO has done its job. Leaving it attached and bootable is the most common reason the installer disk loop repeats.

### Does the virtio disk need to be first in the boot order?

Yes, for the post-install boot. Put the virtio disk first and the ISO last, or remove the ISO entirely. If the firmware still prefers the ISO, the boot entry order in the plist is the place to confirm it.

### Can a leftover EFI partition cause the loop?

It can. A stale EFI partition from an earlier attempt may point at an incomplete install. Deleting all partitions on the target disk and letting setup recreate them resolves it, but take a snapshot first.

## When to escalate

If you have detached the ISO, corrected the boot order, confirmed the virtio driver, and recreated the disk layout, and the VM still cycles, the environment likely has a firmware or host-side issue that is not visible in the UTM GUI. Run the checks in the [diagnostic kit](/diagnostic-kit/) to capture the boot sequence and configuration in one place. If you would rather have the configuration reviewed directly, you can [book a short session](/#consult) and bring the exported `.utm` bundle and the serial console log.

For related failures that appear after the loop is broken, see the guides on [missing ARM drivers](/guides/utm-windows-11-arm-mac-utm-windows-arm-drivers-missing-1794645975-6/) and [network adapters not appearing](/guides/utm-windows-11-arm-mac-utm-network-not-working-1794645967-5/).

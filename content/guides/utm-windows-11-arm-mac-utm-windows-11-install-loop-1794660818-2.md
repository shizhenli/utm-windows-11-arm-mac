---
title: "UTM Windows 11 Install Loop: Break the Restart Cycle Before Setup Completes"
description: "Diagnose and break a UTM Windows 11 install loop: identify the boot source, repair the disk or ISO, and verify setup reaches the desktop."
seo_title: "UTM Windows 11 Install Loop: Stop Setup Restarting Again"
seo_description: "Diagnose and break a UTM Windows 11 install loop: identify the boot source, repair the disk or ISO, and verify setup reaches the desktop."
keywords:
  - "utm windows 11 install loop"
date: "2026-11-15T19:12:17+08:00"
publishDate: "2026-11-15T19:12:17+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

A **utm windows 11 install loop** shows up as the same pattern every time: Setup finishes copying files, the VM restarts, and you land back on the Windows logo or the "Press any key to boot from CD or DVD" prompt instead of the out-of-box experience. In most cases the VM is booting the installer ISO again because the boot order still prefers the CD/DVD drive, or because the virtual disk never received a valid EFI boot entry during the first pass.

## Quick triage: match the symptom to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Returns to "Press any key to boot from CD or DVD" after restart | ISO still first in boot order, or key press re-triggers installer | UTM VM Settings > Drives order; remove or demote the ISO |
| Windows logo spins, then back to installer language screen | Installer wrote files but no bootable EFI entry on the virtio disk | Disk format (GPT/UEFI) and whether Setup created the EFI partition |
| "No bootable device" or UEFI shell after restart | Disk not attached, wrong bus, or virtio driver missing during install | Drives list in UTM; check for virtio-blk vs. NVMe |
| Loop starts only after you attach a second disk or share | Boot order changed when the new device was added | Reorder drives so the system disk is first |
| Setup restarts immediately after "Getting devices ready" | Corrupt or truncated ISO, or ISO mounted as a read-write disk | ISO checksum and mount mode in UTM |

## Reproduce the loop and capture evidence

Before changing anything, confirm the loop is deterministic and note where it breaks. Start the VM from UTM, watch the first restart, and record whether the installer screen returns or the firmware shell appears.

1. Open UTM, select the Windows 11 VM, and choose **Edit** (or right-click > Edit).
2. Go to **Drives**. Note the order: the installer ISO should be listed, and the target disk should be the virtio or NVMe disk you created.
3. Open the VM's configuration file to confirm what UTM actually passes to QEMU. On macOS the bundle lives at `~/Library/Containers/com.utmapp.UTM/Data/Documents/<VM Name>.utm/` and the settings are in `config.plist`:

```bash
VM="$HOME/Library/Containers/com.utmapp.UTM/Data/Documents/Win11.utm"
plutil -p "$VM/config.plist" | grep -iE "drive|iso|boot|interface|image"
ls -lh "$VM/Data"
```

4. Check the ISO itself. A truncated download is a common cause of a loop that restarts right after file copy:

```bash
shasum -a 256 ~/Downloads/Win11_ARM64.iso
# Compare against the checksum published where you obtained the image
```

5. Watch the VM console during the restart. If you see the UEFI shell or "Press any key", the firmware is falling through to the next boot device, which means the system disk has no valid boot entry.

If the loop instead presents as the installer never seeing a disk at all, work through [UTM Windows 11 ARM Installer Cannot Find the Virtual Disk](/guides/utm-windows-11-arm-mac/) first, because a missing disk and a boot loop often share the same root cause.

## Safe repair steps

Make these changes one at a time and restart the VM between each so you can tell which one fixed it.

### 1. Detach or demote the installer ISO

In **Edit > Drives**, remove the ISO from the list once Setup has completed its first phase, or drag the system disk above it. UTM boots drives in list order; if the ISO is first, the VM will keep re-entering Setup. If you prefer to keep the ISO attached, clear it from the boot order rather than deleting the file.

### 2. Confirm the disk is GPT with an EFI partition

Boot the installer ISO once more, press **Shift+F10** at the language screen to open a command prompt, and check the layout:

```cmd
diskpart
list disk
select disk 0
list partition
```

You want a small EFI System Partition (typically 100–300 MB), a Microsoft Reserved partition, and the Windows partition. If the disk is MBR or has no EFI partition, clean it and let Setup recreate the layout:

```cmd
clean
convert gpt
exit
```

Then close the prompt and continue Setup, choosing the unallocated space.

### 3. Match the disk bus to the drivers you installed

If you loaded virtio drivers during Setup, the system disk must stay on the virtio bus. If you did not load drivers, use an NVMe or SATA disk instead. Mixing a virtio disk with a Setup run that had no virtio storage driver produces a disk that receives files but cannot boot, which looks exactly like a loop.

### 4. Rebuild the boot entry if the disk is intact

If the partitions look correct but the firmware still skips the disk, boot the ISO, open **Shift+F10**, and repair the boot configuration:

```cmd
bcdboot C:\Windows /s S: /f UEFI
```

Replace `S:` with the drive letter assigned to the EFI partition (check with `diskpart` > `list volume`). Then shut down the VM, detach the ISO, and start it again.

### 5. Rule out a corrupt ISO or a bad download

If the checksum does not match, re-download the image and recreate the VM rather than patching around it. A truncated ISO can pass the first copy phase and fail at the reboot, which is the classic signature of this loop.

## Verification pass condition

After the repair, the VM should complete one restart and land on the **"Let's get you set up" / region selection** screen without returning to the installer. That is the pass condition: one restart, then the out-of-box experience. If you see the installer language screen a second time, the boot order or EFI entry is still wrong and you should return to step 1.

Once Setup completes, confirm the disk is booting natively by shutting the VM down fully and starting it again with the ISO detached. A clean boot to the desktop with no installer prompt means the loop is broken.

## Backup and rollback

Before editing `config.plist` or cleaning a disk, take a snapshot in UTM (**VM > Take Snapshot**) or duplicate the `.utm` bundle:

```bash
cp -R "$HOME/Library/Containers/com.utmapp.UTM/Data/Documents/Win11.utm" \
      "$HOME/Desktop/Win11-backup.utm"
```

If a change makes the VM unbootable, restore the bundle or revert the snapshot. If snapshots themselves fail to restore, see [UTM Snapshots Not Restoring: Fix a Slow or Unbootable Windows 11 ARM VM](/guides/utm-windows-11-arm-mac-utm-snapshots-not-restoring-1794660814-1/) for the recovery path.

## FAQ

### Why does my UTM Windows 11 VM keep restarting at the same installer screen?

The VM is booting the ISO again because the CD/DVD drive is still first in the boot order, or the system disk has no valid EFI boot entry. Remove or demote the ISO in **Edit > Drives**, then confirm the disk is GPT with an EFI partition.

### How do I stop "Press any key to boot from CD or DVD" from reappearing?

Detach the ISO after the first Setup phase, or move the system disk above it in the Drives list. If you keep the ISO attached, do not press a key at the prompt; the firmware will fall through to the disk.

### Can a bad ISO cause an install loop?

Yes. A truncated or corrupt ISO can complete the file-copy phase and then fail at the reboot, sending you back to Setup. Verify the SHA-256 checksum and re-download if it does not match.

### Should I use virtio or NVMe for the Windows 11 ARM disk?

Use virtio only if you load the virtio storage driver during Setup. If you are not loading drivers, use NVMe or SATA. A virtio disk without drivers will receive files but will not boot, which looks like a loop.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

If the loop persists after these checks, the issue is usually a combination of boot order and driver mismatch rather than a single fault. For a structured diagnostic pass across disk, firmware, and driver configuration, use the [diagnostic kit](/diagnostic-kit/). If you need hands-on help with a complex environment, you can [book a consultation](/#consult).

Related guides: [UTM Windows 11 Installer Disk Boot Loop: Stop the Restart Cycle](/guides/utm-windows-11-arm-mac-utm-windows-11-installer-disk-1794645949-2/) and [UTM Windows 11 ARM Drivers Missing: Fix the x86 App Compatibility Error](/guides/utm-windows-11-arm-mac-utm-windows-arm-drivers-missing-1794645975-6/).

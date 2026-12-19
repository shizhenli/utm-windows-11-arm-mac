---
title: "UTM Windows 11 ARM No Disk Found: Fix the Missing Installer Disk"
description: "Diagnose why the UTM Windows 11 ARM installer reports no disk, then attach the virtio driver, correct the disk bus, and verify before you reinstall."
seo_title: "UTM Windows 11 ARM No Disk: Virtio Driver and Disk Fix"
seo_description: "Diagnose why the UTM Windows 11 ARM installer reports no disk, then attach the virtio driver, correct the disk bus, and verify before you reinstall."
keywords:
  - "utm windows 11 arm no disk"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

The Windows 11 ARM installer stops at the disk selection screen and reports that no drives were found, even though a virtual disk is attached to the VM. If you are hitting **utm windows 11 arm no disk** during setup, the most common root cause is a driver and bus mismatch: UTM is presenting a VirtIO disk that the stock installer has no driver for. The disk usually exists and is healthy; the installer simply cannot see it.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Setup says "We couldn't find any drives" with an empty list | Virtio disk controller with no virtio storage driver loaded | VM Settings > Drives: is the disk on VirtIO or NVMe? |
| Disk appears only after you click "Load driver" and browse | Driver ISO not attached, or attached but not mounted | Is the virtio-win ISO listed under Drives and set to CD/DVD? |
| Disk visible but capacity is 0 MB or the entry is greyed out | Disk image not created, sparse file truncated, or attached read-only | Check the .utm bundle size and the disk's read-only flag |
| Installer sees the disk, then fails at partitioning | Disk is raw/uninitialised or the previous install left a locked partition | Disk Management from the installer's repair console |
| Disk vanishes after the first reboot | Boot order or controller type changed between install and boot | Check boot order and confirm the controller did not change |

## Confirm what the VM is actually presenting

Before changing anything, establish the baseline. Open UTM, select the Windows 11 ARM VM, and open Settings. Under **Drives**, note two things for each entry: the interface type (VirtIO, NVMe, or USB) and the file it points to. A Windows 11 ARM install on Apple silicon normally uses VirtIO for both disk and network, which is fast but requires drivers the stock ISO does not include.

You can also inspect the VM bundle directly. UTM stores each VM as a `.utm` package in `~/Library/Containers/com.utmapp.UTM/Data/Documents/` (or wherever you saved it). The configuration lives in `config.plist` inside that bundle:

```bash
VM="$HOME/Library/Containers/com.utmapp.UTM/Data/Documents/Windows11.utm"
ls -lh "$VM/Data"                       # disk images and their real sizes
plutil -p "$VM/config.plist" | grep -iE 'drive|interface|image|readonly'
```

Read the output carefully. If `interface` reports `VirtIO` and the image path points to a `.qcow2` or `.raw` file that is a few kilobytes rather than tens of gigabytes, the disk was never properly allocated. If `readonly` is true, the installer will refuse to write to it.

If you want the full picture of the VM's state, the UTM log is the fastest source. Open the VM window, then use **View > Show Log** (or check Console.app filtered on `UTM`). Look for lines mentioning `virtio-blk` or `disk`. A message about a failed block device open usually means the image file is missing or locked by another process.

## Reproduce the failure in a controlled way

A clean reproduction tells you whether the problem is the driver or the disk itself.

1. Shut down the VM completely (not suspend).
2. In Settings > Drives, confirm the Windows 11 ARM ISO is attached as CD/DVD and the virtio-win ISO is attached as a second CD/DVD.
3. Start the VM and boot from the Windows ISO.
4. At the language screen, choose **Install now**, then **I don't have a product key** if prompted.
5. On the "Where do you want to install Windows?" screen, note whether the list is empty.
6. Click **Load driver**, then **Browse**, and navigate to the virtio CD.

The driver you need is under `amd64\w11` on the virtio-win ISO for x64 builds, and under `arm64\w11` for ARM64 builds. Windows 11 ARM on Apple silicon is ARM64, so pick `arm64\w11`. Select the `vioscsi` or `viostor` folder depending on whether the disk is SCSI or block, then load `vioscsi.inf` or `viostor.inf`. If the disk appears immediately after loading, the cause is confirmed: the installer lacked the storage driver.

If the disk still does not appear after loading the driver, the problem is the disk image itself. Check the bundle size again and confirm the image is not read-only.

## Safe repair steps

Work in this order and stop as soon as the disk appears.

1. **Back up the VM bundle first.** With the VM shut down, copy the entire `.utm` package to another location:

```bash
cp -R "$HOME/Library/Containers/com.utmapp.UTM/Data/Documents/Windows11.utm" \
      "$HOME/Desktop/Windows11-backup.utm"
```

2. **Attach the virtio-win ISO** if it is missing. Download it from the Fedora virtio-win project, then add it under Settings > Drives as a CD/DVD.
3. **Load the driver during setup** as described above, using the `arm64\w11` folder.
4. **If the disk is still invisible**, switch the disk interface from VirtIO to NVMe in Settings > Drives. NVMe is natively supported by the Windows 11 ARM installer and removes the driver dependency entirely. This is the simplest fix when you do not want to manage driver ISOs.
5. **If the disk is visible but uninitialised**, boot the installer, press Shift+F10 to open a command prompt, and run `diskpart`, then `list disk`, `select disk 0`, `clean`, `convert gpt`, `exit`. This wipes the disk, so only do it on a VM you are willing to reinstall.

### Verification pass condition

The repair is complete when the installer's disk list shows the virtual disk with the expected capacity (for example, 64 GB) and the **Next** button becomes active. Do not proceed to partitioning until you see that. If you see the disk but the capacity is wrong, stop and re-check the image file before continuing.

### Rollback

If the VM will not boot after your changes, shut it down, delete the modified `.utm` package, and restore the backup copy you made in step 1. Then reopen UTM and confirm the VM appears in the sidebar. If you changed the controller type, revert it to the original value in Settings > Drives before restoring, so the config matches the disk format.

## Related failures worth checking

A missing disk is often the first symptom of a broader configuration problem. If the installer restarts instead of advancing after you select the disk, see [UTM Windows 11 Installer Disk Boot Loop: Stop the Restart Cycle](/guides/utm-windows-11-arm-mac-utm-windows-11-installer-disk-1794645949-2/). If the install completes but apps refuse to run, the cause is usually a missing driver package, covered in [UTM Windows 11 ARM Drivers Missing: Fix the x86 App Compatibility Error](/guides/utm-windows-11-arm-mac-utm-windows-arm-drivers-missing-1794645975-6/). And if the disk is found but the VM cannot reach the network after setup, check [UTM Network Not Working: Fix the Missing Adapter in Windows 11 ARM](/guides/utm-windows-11-arm-mac-utm-network-not-working-1794645967-5/).

For environments with multiple VMs, shared storage, or custom images, the [diagnostic kit](/diagnostic-kit/) walks through the checks in a repeatable order. If you would rather have the configuration reviewed directly, you can [request a consultation](/#consult).

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## FAQ

### Why does UTM Windows 11 ARM show no disk when the disk is attached?

The installer cannot see a VirtIO disk without the virtio storage driver. Load `vioscsi.inf` or `viostor.inf` from the `arm64\w11` folder on the virtio-win ISO, or switch the disk interface to NVMe so no driver is needed.

### Do I need the virtio-win ISO for a Windows 11 ARM install?

Only if you keep the VirtIO disk controller. NVMe works with the stock installer and avoids the driver step. VirtIO is faster once drivers are installed, but it requires the ISO during setup.

### The disk appears but shows 0 MB. What does that mean?

The disk image file is empty, truncated, or attached read-only. Check the `.utm` bundle's `Data` folder for the image size, confirm the read-only flag is off in Settings > Drives, and recreate the disk if the file is only a few kilobytes.

### Can I fix this without reinstalling Windows?

Yes, if Windows is already installed and only the boot disk is missing. Attach the virtio-win ISO, boot from it or from the Windows recovery environment, and load the storage driver. If the disk was never visible during setup, a reinstall is usually faster than repairing a half-written image.

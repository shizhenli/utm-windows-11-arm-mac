---
title: "UTM Windows 11 ARM No Disk: Restore the Missing Virtual Disk in Setup"
description: "Windows 11 ARM setup can't see your UTM virtual disk? Follow these checks to restore disk detection before reinstalling."
seo_title: "UTM Windows 11 ARM No Disk: Restore the Missing Virtual Disk in Setup"
seo_description: "Windows 11 ARM setup can't see your UTM virtual disk? Follow these checks to restore disk detection before reinstalling."
keywords:
  - "utm windows 11 arm no disk"
date: 2026-11-29T09:10:05+08:00
publishDate: 2026-11-29T09:10:05+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You're in Windows 11 ARM setup on UTM, and the installer says it cannot find a virtual disk, leaving you stuck at disk selection.

## Check the VM's drive configuration
Shut down the VM. In UTM, open the VM settings and inspect the drive list. You need at least one VirtIO or NVMe drive attached and enabled. If the only entry is the installer ISO, add a new drive: choose VirtIO (or NVMe if your build expects it), set a size, and save. Then boot back into setup. If the drive now appears, the original entry was missing or disabled.

## Confirm the disk is visible to the installer
At the disk selection screen, press Shift+F10 to open Command Prompt. Run diskpart, then list disk. If your virtual drive appears with the expected size, the hardware layer is fine and the issue is likely a missing driver or partition table. If it does not appear, return to UTM settings and recheck the drive attachment.

## Verification test
After adding or re-enabling the drive, restart setup and reach the disk screen again. The drive should now be listed. Select it and continue; if setup proceeds to partitioning, the fix is confirmed.

## Rollback and recovery
If changes make things worse, remove the newly added drive in UTM settings and restore the previous configuration. Your existing data on other virtual disks is not erased by editing settings, but avoid formatting a disk until you are sure it is the correct target. For persistent **utm windows 11 arm no disk** errors after these checks,

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

[Ask for help](/#consult).

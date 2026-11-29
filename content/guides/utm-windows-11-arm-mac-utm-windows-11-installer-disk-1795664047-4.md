---
title: "UTM Windows 11 Installer Disk Not Visible: Fix the Missing Virtual Disk"
description: "Windows 11 ARM setup can't see the UTM virtual disk and stops at disk selection. Follow these checks to restore the expected installer disk view."
seo_title: "UTM Windows 11 Installer Disk Not Found: Fix Missing Virtual Disk"
seo_description: "Windows 11 ARM setup can't see the UTM virtual disk and stops at disk selection. Follow these checks to restore the expected installer disk view."
keywords:
  - "utm windows 11 installer disk"
date: 2026-11-29T11:10:09+08:00
publishDate: 2026-11-29T11:10:09+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You're installing Windows 11 ARM in UTM on your Apple Silicon Mac, and setup stops at the disk selection screen because no virtual disk appears.

## Check the VM's drive configuration

Shut down the VM completely. Open UTM, select the VM, and click Edit. Go to Drives. Confirm there is a VirtIO or NVMe drive listed for the Windows installation, not just the installer ISO. If the only entry is the ISO, add a new drive: choose VirtIO (or NVMe if your build requires it), set the size, and save. Interpretation: if the drive list shows only the installer image, Windows Setup has nothing to display, which matches your symptom.

## Verify the installer sees the controller

Boot the VM and press a key to enter setup. At the disk screen, click Load driver if the list is empty. Browse to the VirtIO driver folder on the installer media, select the matching ARM64 driver, and load it. If the disk appears after loading, the controller was present but the driver was missing. If it still does not appear, return to Edit and confirm the drive is attached to the same controller type you loaded.

## Verification test

After adding or correcting the drive, restart setup. The disk selection screen should now list a disk matching the size you configured. Select it and continue; if it appears, the fix is confirmed.

## Rollback and recovery

If changes make the VM unbootable, revert to your previous UTM configuration snapshot or remove the added drive and reattach the original ISO. Keep a copy of the VM bundle before editing.

For a controlled diagnosis of your **utm windows 11 installer disk** setup,

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

[Ask for help](/#consult).

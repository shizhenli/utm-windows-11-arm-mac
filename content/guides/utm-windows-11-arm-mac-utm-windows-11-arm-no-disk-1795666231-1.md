---
title: "UTM Windows 11 ARM No Disk: When Setup Can't See Your Virtual Drive"
description: "Windows 11 ARM setup can't see the UTM virtual disk? Follow these targeted checks to diagnose the missing disk before reinstalling."
seo_title: "UTM Windows 11 ARM No Disk: When Setup Can't See Your Virtual Drive"
seo_description: "Windows 11 ARM setup can't see the UTM virtual disk? Follow these targeted checks to diagnose the missing disk before reinstalling."
keywords:
  - "utm windows 11 arm no disk"
date: 2026-12-09T09:13:15+08:00
publishDate: 2026-12-09T09:13:15+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You're installing Windows 11 ARM in UTM on your Apple Silicon Mac, and setup stops at the disk selection screen because no virtual disk appears. This is a common **utm windows 11 arm no disk** symptom, and it usually points to a configuration mismatch rather than a broken installer.

## Check the VM's drive configuration

Open UTM, select your Windows VM, and click Edit. Go to Drives. Confirm there is a drive entry for the main disk (typically VirtIO or NVMe) and that it is not set to CD/DVD or removable. If the only drive listed is the installer ISO, setup has nothing to install to. Add a new drive, choose VirtIO, set a size (64 GB or more), and save. Then start the VM and return to the disk selection screen.

## Verify the installer sees the controller

At the disk selection step, press Shift+F10 to open Command Prompt. Run `diskpart`, then `list disk`. If your virtual disk appears here but not in the setup window, the controller driver is missing. Load the VirtIO storage driver from the mounted ISO when prompted. If `list disk` shows nothing, the drive was not attached correctly; repeat the check above.

## Verification test

After adjusting the drive, boot the installer again. The disk selection screen should now list your virtual disk with the size you set. Select it and continue. If it still does not appear, note the exact drive type and controller shown in UTM's Drives panel.

## Rollback note

If changes make the VM unbootable, revert to your previous UTM configuration snapshot or remove the added drive and reattach the original. Keep a copy of the working settings before editing.

Still stuck?

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

[Ask for help](/#consult) with your UTM drive settings and the `list disk` output.

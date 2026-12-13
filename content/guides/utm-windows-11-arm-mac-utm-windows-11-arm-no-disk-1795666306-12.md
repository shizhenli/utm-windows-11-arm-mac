---
title: "UTM Windows 11 ARM No Disk: Restore Disk Detection in Setup"
description: "Windows 11 ARM setup can't see your UTM virtual disk? Follow these checks to restore disk detection and complete the installer without reinstalling."
seo_title: "Fix UTM Windows 11 ARM No Disk: Installer Can't Find Virtual Disk"
seo_description: "Windows 11 ARM setup can't see your UTM virtual disk? Follow these checks to restore disk detection and complete the installer without reinstalling."
keywords:
  - "utm windows 11 arm no disk"
date: 2026-12-13T11:12:14+08:00
publishDate: 2026-12-13T11:12:14+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You're installing Windows 11 ARM in UTM on your Apple Silicon Mac, but setup stops at the disk selection screen and reports it cannot find a virtual disk. Before you reinstall or rebuild the VM, work through these checks to restore the expected outcome: the Windows installer cannot find a virtual disk because the disk is missing or misconfigured, not because Windows is broken.

## Check the VM's drive configuration

Shut down the VM completely, then open its settings in UTM. Under Drives, confirm a VirtIO or NVMe drive is present and attached. If the drive is missing, add a new disk and set its interface to VirtIO. If a drive exists but shows as empty, note its size and interface. A missing or detached drive is the most common cause of the **utm windows 11 arm no disk** symptom.

## Verify the installer sees the controller

Boot the Windows installer again and press Shift+F10 to open Command Prompt. Run diskpart, then list disk. If no disk appears, the controller is not being passed through. Return to UTM settings and confirm the drive interface matches what the installer expects. If a disk appears here but not in setup, load the VirtIO storage driver from the mounted ISO during setup.

## Verification test

After adjusting the drive, restart the installer and reach the disk selection screen. A correctly attached disk should now appear with its full size. If it does, proceed with installation.

## Rollback note

If changes make the VM unbootable, revert to your previous UTM configuration snapshot before retrying. Keep a copy of the working settings so you can restore them quickly.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

If the disk still does not appear, [ask for help](/#consult) with your UTM drive settings and diskpart output.

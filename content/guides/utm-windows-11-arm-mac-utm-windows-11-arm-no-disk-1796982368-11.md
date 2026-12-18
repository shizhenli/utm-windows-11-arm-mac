---
title: "UTM Windows 11 ARM No Disk: Make the Installer See the Virtual Drive"
description: "Windows 11 ARM setup can't see the UTM virtual disk? Diagnose the controller, ISO, and VM settings, then verify the installer detects the drive before reinstalling."
seo_title: "UTM Windows 11 ARM No Disk: Installer Can't Find Virtual Disk Fix"
seo_description: "Windows 11 ARM setup can't see the UTM virtual disk? Diagnose the controller, ISO, and VM settings, then verify the installer detects the drive before reinstalling."
keywords:
  - "utm windows 11 arm no disk"
date: 2026-12-18T09:13:06+08:00
publishDate: 2026-12-18T09:13:06+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You are installing Windows 11 ARM in UTM on your Apple Silicon Mac, and the setup screen stops at disk selection because no virtual disk appears.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## Check the virtual drive in UTM settings
Shut down the VM, open its settings, and inspect the Drives section. Confirm a VirtIO or NVMe drive is listed and enabled. If the list is empty, add a drive and set the size to at least 64 GB. A missing entry here means Windows has nothing to detect.

## Verify the controller and ISO
Make sure the Windows 11 ARM ISO is attached to a removable drive, not replacing the main disk. If the main drive uses VirtIO, Windows setup may lack the driver. Switch the drive interface to NVMe, save, and boot again. This is the most common cause of the **utm windows 11 arm no disk** symptom.

## Interpret what setup shows
At the disk screen, press Shift+F10 to open Command Prompt and run diskpart, then list disk. If no disk appears, the controller is wrong or the drive is absent. If a disk appears but cannot be selected, the partition table is damaged.

## Verification test
Return to setup and refresh the disk list. A correctly attached NVMe drive should appear as unallocated space. If it does, you can proceed with installation.

## Rollback note
Before changing the interface, note your original settings. If NVMe fails to boot, revert to VirtIO and attach the VirtIO driver during setup instead. If the disk still does not appear, [Ask for help](/#consult) before reinstalling.

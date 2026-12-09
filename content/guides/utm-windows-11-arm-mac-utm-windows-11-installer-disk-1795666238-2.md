---
title: "UTM Windows 11 Installer Disk Invisible: Fix the Missing Virtual Disk at Setup"
description: "Windows 11 setup can't see your UTM virtual disk? Follow these checks to diagnose and fix the missing disk at the installer's disk selection screen."
seo_title: "UTM Windows 11 Installer Disk Not Visible: Fix Missing Virtual Disk"
seo_description: "Windows 11 setup can't see your UTM virtual disk? Follow these checks to diagnose and fix the missing disk at the installer's disk selection screen."
keywords:
  - "utm windows 11 installer disk"
date: 2026-12-09T11:12:18+08:00
publishDate: 2026-12-09T11:12:18+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You are installing Windows 11 ARM in UTM on your Apple Silicon Mac, and the installer stops at the disk selection screen because it cannot see the virtual disk.

## Check the VM's drive configuration

Shut down the VM completely, then open its settings in UTM. Under Drives, confirm there is a drive assigned as the main disk (usually VirtIO or NVMe) and that it is not set to "None." If the drive is missing, add a new drive and set its size. Also verify the Windows ISO is attached to a separate CD/DVD drive, not replacing the main disk. Save the settings and start the VM again.

## Interpret what Setup shows

At the disk selection screen, click "Load driver" only if you suspect a VirtIO driver issue. For a standard UTM Windows 11 ARM setup, the disk should appear without extra drivers. If the list is empty, go back and recheck the drive order: the installer must see at least one unallocated disk. If you see the disk but it is marked as offline or unallocated, select it and choose "New" to create a partition.

## Verification test

After adjusting the drive settings, boot the installer again and reach the disk selection step. A working configuration lists the virtual disk with its full size. If it appears, proceed with installation. If it still does not, create a fresh VM with a new disk and attach the same ISO to confirm whether the original disk image is corrupted.

## Rollback note

If changes make things worse, revert the VM's drive settings to their previous state before deleting anything. Keep a copy of the VM bundle so you can restore it.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

For a controlled diagnosis of your **utm windows 11 installer disk** configuration, [ask for help](/#consult).

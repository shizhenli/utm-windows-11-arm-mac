---
title: "UTM Windows 11 Installer Disk Not Detected: A Controlled Diagnostic"
description: "Windows 11 setup can't see the UTM virtual disk? Follow these checks to diagnose the missing disk before reinstalling."
seo_title: "UTM Windows 11 Installer Disk Not Detected: A Controlled Diagnostic"
seo_description: "Windows 11 setup can't see the UTM virtual disk? Follow these checks to diagnose the missing disk before reinstalling."
keywords:
  - "utm windows 11 installer disk"
date: 2026-12-04T11:12:37+08:00
publishDate: 2026-12-04T11:12:37+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You're in the Windows 11 ARM installer on your Apple Silicon Mac, and setup stops at the disk selection screen because no virtual disk appears. Before reinstalling anything, run this controlled diagnosis.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## Check the VM's drive configuration

Shut down the VM completely, then open its settings in UTM. Under Drives, confirm a VirtIO or NVMe drive is attached and marked as the main disk. If the only entry is the installer ISO, setup has nothing to install onto. Add a new drive, set its interface to VirtIO, and save. Boot the installer again and watch the disk list. If the new drive now appears, the original configuration was the cause.

## Verify the installer sees the controller

If the drive exists but still doesn't show, the installer may lack the matching storage driver. In the VM settings, switch the drive interface between VirtIO and NVMe, then retry. A disk appearing after the switch confirms a driver mismatch rather than a missing disk.

## Confirm the disk is initialized

Open a command prompt from the installer with Shift+F10 and run diskpart, then list disk. If the virtual disk is listed but setup ignores it, it may be uninitialized or partitioned for another platform. Do not format blindly; note what diskpart reports first.

## Verification test

After any change, return to the disk selection screen and refresh. Success means the expected virtual disk appears with the correct size. If it still doesn't, the issue is in the **utm windows 11 installer disk** configuration, not Windows itself.

## Rollback note

If a change makes things worse, revert the drive interface to its previous setting before trying another fix. Keep a snapshot so you can recover quickly. For a guided review of your VM settings, [ask for help](/#consult).

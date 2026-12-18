---
title: "UTM Windows 11 Installer Disk Not Visible: A Controlled Diagnosis"
description: "Windows 11 setup can't see your UTM virtual disk? Follow these checks to diagnose the missing disk before reinstalling or changing the VM."
seo_title: "UTM Windows 11 Installer Disk Not Visible: Fix the Missing Virtual Disk"
seo_description: "Windows 11 setup can't see your UTM virtual disk? Follow these checks to diagnose the missing disk before reinstalling or changing the VM."
keywords:
  - "utm windows 11 installer disk"
date: 2026-12-18T11:12:19+08:00
publishDate: 2026-12-18T11:12:19+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You're installing Windows 11 ARM in UTM on your Apple Silicon Mac, and setup stops at the disk selection screen because no virtual disk appears.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## Check the VM's drive configuration

Shut down the VM completely, open UTM, and select the VM. Go to Settings > Drives. Confirm there is a VirtIO or NVMe drive listed for the Windows installation target, not just the installer ISO. If the only entry is the installer image, add a new drive and set its interface to VirtIO. Save, then start the VM again. If the drive appears in UTM but not in setup, the issue is inside the guest, not the VM settings.

## Load the missing storage driver

At the Windows setup disk screen, click Load driver and browse to the virtio-win CD if it is attached. Select the viostor or vioscsi driver for Windows 11 ARM, then rescan. If the disk appears after loading the driver, the **utm windows 11 installer disk** was present but needed the VirtIO storage driver. If setup still shows no disk, the virtual drive may be missing or misconfigured.

## Verification test

After adding the drive or loading the driver, return to the disk list and refresh. A correctly detected disk shows a size and unallocated space. If it remains empty, detach and reattach the drive in UTM settings, then retry once.

## Rollback note

If you changed the drive interface or added a new disk, revert those settings before retrying a different fix so you can isolate the cause. For hands-on diagnosis, [Ask for help](/#consult).

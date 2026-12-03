---
title: "UTM Windows 11 Install Loop: Stop the Setup Restart Cycle Before Diagnosis"
description: "Stuck in a UTM Windows 11 install loop? Learn how to break the setup restart cycle with targeted checks, a verification test, and a safe rollback."
seo_title: "UTM Windows 11 Install Loop: Stop the Setup Restart Cycle Before Diagnosis"
seo_description: "Stuck in a UTM Windows 11 install loop? Learn how to break the setup restart cycle with targeted checks, a verification test, and a safe rollback."
keywords:
  - "utm windows 11 install loop"
date: 2026-12-03T09:12:28+08:00
publishDate: 2026-12-03T09:12:28+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You are installing Windows 11 ARM in UTM on your Apple Silicon Mac, and Windows Setup keeps restarting at the same screen instead of finishing the installation.

## Check the boot order and ISO attachment
Open UTM, select your VM, and click Edit. Under Drives, confirm the Windows 11 ISO is attached to the virtual DVD drive. Then open the VM settings and verify the boot order lists the virtual hard disk before the DVD drive. If the ISO is still first, Setup will restart into the installer again. Remove the ISO from the drive list after the first reboot, or move the hard disk to the top. Result interpretation: if the hard disk is first and the ISO is detached, the loop should stop.

## Check the virtual disk size and format
In the same Drives panel, confirm the virtual hard disk is at least 64 GB and formatted as VHDX or QCOW2. A disk smaller than 64 GB can cause Setup to restart without an error. If the disk is too small, create a new larger disk and reattach it.

## Verification test
Start the VM and watch the first reboot. When Setup restarts, it should now boot from the virtual hard disk and continue to the region selection screen. If it returns to the language screen, the boot order is still wrong.

## Rollback and recovery
If the loop persists, shut down the VM, detach the ISO, and boot from the hard disk alone. If that fails, delete the VM but keep the disk image, then create a new VM and attach the existing disk. This preserves your progress while resetting the boot configuration. For a guided review of your VM settings,

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

[Ask for help](/#consult).

A persistent **utm windows 11 install loop** usually means the firmware is still pointing at the installer, so fix the boot order first.

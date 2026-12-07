---
title: "UTM Windows 11 Install Loop: Stop the Restart Cycle Before Setup Completes"
description: "Stuck in a UTM Windows 11 install loop? Learn how to diagnose the restart cycle, verify the fix, and recover your VM without reinstalling."
seo_title: "UTM Windows 11 Install Loop: Fix the Restart Cycle"
seo_description: "Stuck in a UTM Windows 11 install loop? Learn how to diagnose the restart cycle, verify the fix, and recover your VM without reinstalling."
keywords:
  - "utm windows 11 install loop"
date: 2026-12-07T09:12:58+08:00
publishDate: 2026-12-07T09:12:58+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You are installing Windows 11 ARM in UTM on your Apple Silicon Mac, and setup keeps restarting at the same screen instead of moving forward. This is a common **utm windows 11 install loop** caused by the VM booting from the installer ISO again after the first restart.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## Check the boot order and ISO attachment

Open UTM, select your VM, and click Edit. Go to the Drives tab. Confirm the Windows 11 ARM ISO is listed, but note whether it is set as the first boot device. After setup copies files and restarts, the VM should boot from the virtual hard disk, not the ISO. If the ISO remains first, setup reloads the installer and loops.

## Detach or reorder the installer

Shut down the VM completely. In the Drives tab, either remove the installer ISO or drag the virtual disk above it in the boot order. Save the change and start the VM. If setup resumes at the language screen instead of continuing, the ISO is still being prioritized.

## Verification test

Start the VM and watch the first restart. The expected result is that Windows continues with device setup or the out-of-box experience, not the installer language screen. If you see the installer again, stop and recheck the boot order before proceeding.

## Rollback and recovery

If the loop persists, revert to a UTM snapshot taken before the install attempt, or create a new VM and attach the ISO only for the first boot. Keep the virtual disk as the primary boot device afterward. For guided diagnosis, [ask for help](/#consult).

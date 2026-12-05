---
title: "UTM Windows 11 Installer Disk Restart Loop: Break the Cycle Before Setup Completes"
description: "Windows 11 ARM setup keeps restarting at the same screen in UTM? Learn how to check the installer disk, break the boot loop, and verify a clean install."
seo_title: "UTM Windows 11 Installer Disk Restart Loop: Fix the Boot Cycle"
seo_description: "Windows 11 ARM setup keeps restarting at the same screen in UTM? Learn how to check the installer disk, break the boot loop, and verify a clean install."
keywords:
  - "utm windows 11 installer disk"
date: 2026-12-05T09:12:30+08:00
publishDate: 2026-12-05T09:12:30+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You are installing Windows 11 ARM in UTM on your Apple Silicon Mac, and setup keeps restarting at the same screen instead of moving forward.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## Check the Installer Disk Attachment

Open UTM and select your Windows 11 VM, then click Edit. Go to Drives and confirm the installer ISO is still attached to the virtual DVD drive. If it is missing or detached, setup cannot read the next stage and may loop. Reattach the ISO, save, and start the VM again. If the ISO is attached but the loop persists, eject it after the first restart prompt only if your notes say setup already copied files; otherwise leave it attached.

## Inspect Boot Order and Firmware

In the same Edit window, open System or Advanced and verify the boot order starts with the DVD or installer device, not the virtual hard disk. A disk-first order can send the VM back into setup repeatedly. Also confirm the VM is using UEFI firmware and that Secure Boot is off unless your build requires it. Save changes and cold-boot the VM.

## Verification Test

Start the VM and watch the first restart. When setup restarts, it should show the Windows logo and then continue to the region or account screen. If it returns to the same installer language screen, the **utm windows 11 installer disk** is still being read first. Power off, detach the ISO, and boot from the virtual disk to test whether Windows continues.

## Rollback and Recovery

If the loop began after you changed drive settings, revert to your last known-good UTM configuration before retrying. Keep a VM snapshot so you can restore it without rebuilding. If these checks do not break the cycle, [ask for help](/#consult) with your UTM version and the exact restart screen.

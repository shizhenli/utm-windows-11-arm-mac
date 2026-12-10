---
title: "UTM Windows 11 Installer Disk: Break the Restart Loop Before Setup Begins"
description: "Windows 11 ARM setup keeps restarting at the same screen in UTM? Learn how to diagnose and break the installer boot loop with practical checks and a verification test."
seo_title: "UTM Windows 11 Installer Disk Boot Loop: Fix the Restart Cycle"
seo_description: "Windows 11 ARM setup keeps restarting at the same screen in UTM? Learn how to diagnose and break the installer boot loop with practical checks and a verification test."
keywords:
  - "utm windows 11 installer disk"
date: 2026-12-10T09:08:57+08:00
publishDate: 2026-12-10T09:08:57+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You are installing Windows 11 ARM in UTM on your Apple Silicon Mac, and the installer keeps restarting at the same screen instead of moving forward. This is a classic boot loop, and it usually points to a problem with the **utm windows 11 installer disk** or the virtual machine's boot order.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## Check the Installer Disk Attachment

Open UTM and select your Windows 11 VM, then go to Settings > Drives. Confirm the installer ISO is listed and that its interface is set to USB or CD/DVD, not just a generic disk. If the ISO is missing or attached as a hard drive, remove it and re-add it as a removable drive. Result interpretation: if the ISO is absent or misclassified, setup cannot read the installation files and will restart endlessly.

## Verify Boot Order and Firmware

In Settings > System, check that the boot order prioritizes the installer drive first, then the virtual hard disk. Also ensure the VM is using UEFI firmware, not BIOS. If the boot order is wrong, the VM may try to boot from an empty disk and loop back to setup.

## Disconnect the ISO After First Restart

A common cause is leaving the installer ISO attached after the first phase. When setup reboots, it re-enters the installer instead of continuing. Detach the ISO right after the first restart prompt, then let the VM boot from the virtual hard disk.

## Verification Test

Start the VM and watch the first reboot. If setup proceeds to the regional settings screen without returning to the initial installer screen, the loop is broken. If it still loops, recheck the drive attachment and boot order.

## Rollback Note

If changes make things worse, revert the VM to a snapshot taken before editing drives or boot order. For guided diagnosis, [ask for help](/#consult).

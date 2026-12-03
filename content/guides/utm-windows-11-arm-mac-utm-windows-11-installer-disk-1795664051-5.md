---
title: "UTM Windows 11 Installer Disk Boot Loop: Diagnose the Restart Cycle"
description: "Stop the Windows 11 ARM installer from restarting at the same screen in UTM. Check the installer disk, boot order, and virtual disk settings to complete setup."
seo_title: "UTM Windows 11 Installer Disk Boot Loop: Diagnose the Restart Cycle"
seo_description: "Stop the Windows 11 ARM installer from restarting at the same screen in UTM. Check the installer disk, boot order, and virtual disk settings to complete setup."
keywords:
  - "utm windows 11 installer disk"
date: 2026-11-30T09:11:59+08:00
publishDate: 2026-11-30T09:11:59+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You are installing Windows 11 ARM in UTM on an Apple Silicon Mac, and the installer keeps restarting at the same screen instead of continuing. This usually points to a problem with the installer disk or boot order, not a corrupted ISO.

## Check the installer disk attachment

Open your VM settings and confirm the Windows 11 ISO is attached to the virtual DVD drive, not the hard disk. In UTM, select the VM, click Edit, and inspect the Drives section. The ISO should appear as a removable drive. If it is listed as a fixed disk or missing, remove it and re-add it as a DVD image. A correctly attached installer disk shows the ISO name under the drive entry.

## Verify boot order and disk state

Go to the VM's boot order settings. The DVD drive must come before the main virtual hard disk. If the hard disk is first, the VM will try to boot from an empty or partially written disk and loop back to setup. Also check that the virtual hard disk is at least 64 GB and not marked read-only. A read-only disk prevents setup from writing files, causing the restart cycle.

## Run a verification test

Start the VM and watch the first setup screen. Press a key when prompted to boot from the DVD. If setup proceeds past the language screen and begins copying files, the installer disk is working. If it restarts immediately after the language screen, the ISO may be incomplete; re-download it from Microsoft and reattach it.

## Rollback and recovery

If changes make things worse, revert the VM to a snapshot taken before editing drives. If no snapshot exists, detach all drives, reattach the ISO as a DVD, and set boot order again. For persistent loops, [ask for help](/#consult) with your VM configuration details.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

A correctly attached **utm windows 11 installer disk** and the right boot order should stop the restart cycle and let setup finish.

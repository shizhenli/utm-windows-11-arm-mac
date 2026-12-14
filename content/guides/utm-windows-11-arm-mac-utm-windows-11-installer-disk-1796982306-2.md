---
title: "UTM Windows 11 Installer Disk Loop: Break the Restart Cycle Before It Repeats"
description: "Windows 11 ARM setup keeps restarting at the same screen in UTM? Check the installer disk, boot order, and firmware settings to break the loop and resume installation."
seo_title: "UTM Windows 11 Installer Disk Boot Loop: Fix Restart Cycle"
seo_description: "Windows 11 ARM setup keeps restarting at the same screen in UTM? Check the installer disk, boot order, and firmware settings to break the loop and resume installation."
keywords:
  - "utm windows 11 installer disk"
date: 2026-12-14T11:12:21+08:00
publishDate: 2026-12-14T11:12:21+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You are installing Windows 11 ARM in UTM on an Apple Silicon Mac, and setup restarts at the same screen instead of continuing.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## Confirm the installer disk is still attached

Open UTM and select your VM, then click Edit. Under Drives, verify the Windows 11 ARM ISO is listed and its interface matches what the VM expects (usually USB). If the ISO is missing or shows a warning, remove it, re-add it, and save. A missing or detached **utm windows 11 installer disk** is the most common reason setup loops back to the start.

## Check boot order and firmware

In the same Edit window, open System or QEMU settings. Confirm the boot order tries the installer first, then the virtual hard disk. If the hard disk is empty, setup should hand off to the ISO. Also confirm the VM is set to UEFI, not legacy BIOS, because Windows 11 ARM requires UEFI.

## Run the verification test

Start the VM and watch the first setup screen. Press a key when prompted to boot from the installer. If setup reaches the language screen and stays there without restarting, the loop is broken. If it restarts again, note the exact screen where it happens.

## Rollback and recovery

Before changing more settings, shut down the VM and duplicate it so you keep a working copy. If a change makes things worse, delete the new VM and restore the duplicate. If the loop persists after these checks, [Ask for help](/#consult) with the screen where setup restarts.

---
title: "UTM Windows 11 Installer Disk Not Visible: Fix the Missing Virtual Disk"
description: "Windows 11 ARM setup can't see the UTM virtual disk and stops at disk selection. Follow these checks to restore the expected installer disk view."
seo_title: "UTM Windows 11 Installer Disk Not Found: Fix Missing Virtual Disk"
seo_description: "Windows 11 ARM setup can't see the UTM virtual disk and stops at disk selection. Follow these checks to restore the expected installer disk view."
keywords:
  - "utm windows 11 installer disk"
date: 2026-11-29T11:10:09+08:00
lastmod: 2026-11-29T21:24:08+08:00
publishDate: 2026-11-29T11:10:09+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You're installing Windows 11 ARM in UTM on your Apple Silicon Mac, and setup stops at the disk selection screen because no virtual disk appears.

## Check the VM's drive configuration

Shut down the VM completely. Open UTM, select the VM, and click Edit. Go to Drives. Confirm there is a virtual hard disk listed for the Windows installation, not just the installer ISO. If the only entry is the ISO, add a new drive and choose the controller type appropriate for this VM and Windows ARM build; the exact option depends on the UTM VM type and the drivers available on your installer media. Do not change or detach an existing data disk just to make the list appear. Interpretation: if the drive list shows only the installer image, Windows Setup has nothing to display, which matches your symptom.

## Verify the installer sees the controller

Boot the VM and press a key to enter setup. At the disk screen, click Load driver if the list is empty. Browse to the ARM64 driver folder on the installer media (confirm the folder is actually mounted and visible), select the driver matching the controller you configured, and load it. If the disk appears after loading, the controller was present but the driver was missing. If it still does not appear, return to Edit and confirm the drive is attached to the same controller type you loaded; do not modify the existing virtual disk's contents.

## Verification test

After adding or correcting the drive, restart setup. The disk selection screen should list a disk matching the size you configured and the controller/driver you selected. Select it and continue; if it appears, the fix is confirmed.

## Rollback and recovery

If changes make the VM unbootable, restore the previous UTM configuration snapshot or remove only the newly added drive and reattach the original ISO. Keep a copy of the VM bundle before editing.

For a controlled diagnosis of your **utm windows 11 installer disk** setup, include the UTM VM type, controller type, ARM64 driver folder, and the exact disk-screen result in your request. [Ask for help](/#consult).

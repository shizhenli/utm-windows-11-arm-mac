---
title: "Windows 11 ARM Setup Can't See the UTM Virtual Disk: A Practical Fix"
description: "Windows 11 ARM setup cannot find the UTM virtual disk? Follow these checks to restore disk detection before reinstalling or rebuilding the VM."
seo_title: "UTM Windows 11 ARM No Disk: Fix Setup Not Seeing the Virtual Disk"
seo_description: "Windows 11 ARM setup cannot find the UTM virtual disk? Follow these checks to restore disk detection before reinstalling or rebuilding the VM."
keywords:
  - "utm windows 11 arm no disk"
date: 2026-12-04T09:12:45+08:00
publishDate: 2026-12-04T09:12:45+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You are installing Windows 11 ARM in UTM on an Apple Silicon Mac, and setup has stopped at the disk selection screen because no virtual disk is listed.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## Confirm the disk is attached and visible to UTM

Shut down the VM, open its settings, and inspect the drive configuration. The virtual disk should appear as a drive entry, not just an installer ISO. If the disk is missing from the list, add it again and save. If it is present, select it and confirm its interface matches what Windows setup expects. A disk attached as an unsupported or raw device may not appear in setup.

## Check the installer boot path

Boot the VM and watch the early UTM display. If setup starts from the ISO but never enumerates a disk, the problem is usually the drive attachment, not the Windows image. Reboot once and return to the disk screen to see whether the entry appears after a fresh device scan.

## Verification test

At the disk selection screen, use the refresh option and check whether the virtual drive now appears with its expected capacity. If it does, you can proceed with installation. If it still does not appear, stop before formatting anything and review the drive settings again.

## Rollback and recovery

If you changed the drive configuration and setup still fails, revert to the previous VM settings and keep the existing disk untouched. Do not delete or reformat the virtual disk while diagnosing this issue, because that removes your recovery path. For persistent **utm windows 11 arm no disk** failures, [ask for help](/#consult) before rebuilding the VM.

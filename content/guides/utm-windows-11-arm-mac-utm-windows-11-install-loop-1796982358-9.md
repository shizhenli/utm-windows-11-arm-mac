---
title: "UTM Windows 11 Install Loop: Stop the Setup Restart Cycle"
description: "Stuck in a UTM Windows 11 install loop where setup restarts at the same screen? Follow these checks to diagnose and break the cycle, with a recovery note."
seo_title: "Fix UTM Windows 11 Install Loop: Setup Restarts at Same Screen"
seo_description: "Stuck in a UTM Windows 11 install loop where setup restarts at the same screen? Follow these checks to diagnose and break the cycle, with a recovery note."
keywords:
  - "utm windows 11 install loop"
date: 2026-12-17T09:13:01+08:00
publishDate: 2026-12-17T09:13:01+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You are installing Windows 11 ARM in UTM on your Apple Silicon Mac, and the installer keeps restarting at the same screen instead of continuing. This is a known **utm windows 11 install loop** that often comes from the VM booting the installer ISO again after the first restart.

## Check the boot order after first restart

Shut down the VM completely, then open its settings. Go to the drives list and confirm the installer ISO is not first in the boot order. If the ISO is still attached and prioritized, UTM may boot it again, causing the loop. Move the virtual hard disk above the ISO, or detach the ISO after the first phase completes. Interpretation: if the ISO is first, that is your cause.

## Verify the virtual disk is writable

In UTM settings, check that the main virtual disk is present and not set to read-only. A read-only or missing disk can make setup restart without saving progress. If the disk is missing, re-add it and ensure it is the primary drive.

## Disable extra boot entries

Remove any secondary ISO or recovery image from the VM until installation finishes. Only the main disk and the installer should be present during setup.

## Verification test

Start the VM and watch the first restart. If setup proceeds to the region or account screen instead of returning to the language screen, the loop is broken. If it still restarts at the same point, note the exact screen and stop for a controlled diagnosis.

## Rollback and recovery

If changes make the VM unbootable, revert to a UTM snapshot taken before you edited boot order or detached the ISO. Reattach the original ISO only when you need to retry setup.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

For guided diagnosis of your specific VM configuration, [Ask for help](/#consult).

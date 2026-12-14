---
title: "UTM Windows 11 Installer Disk: When Setup Cannot See the Virtual Disk"
description: "Windows 11 ARM setup cannot see the UTM virtual disk? Diagnose the installer disk issue with checks, a verification test, and a recovery note."
seo_title: "UTM Windows 11 Installer Disk Not Found: Fix Disk Selection"
seo_description: "Windows 11 ARM setup cannot see the UTM virtual disk? Diagnose the installer disk issue with checks, a verification test, and a recovery note."
keywords:
  - "utm windows 11 installer disk"
date: 2026-12-14T09:13:06+08:00
publishDate: 2026-12-14T09:13:06+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

## Troubleshooting

You are in a Windows 11 ARM VM on an Apple Silicon Mac, and setup stops at disk selection because the installer cannot see the UTM virtual disk. Before changing anything, confirm what the installer is actually reporting. At the disk selection screen, note whether the list is empty or shows an unallocated device. An empty list points to a missing or misattached virtual drive; an unallocated device means the disk is visible but not initialized. Shut down the VM and open its settings. Under Drives, verify a virtual drive exists and is attached to the correct interface, typically VirtIO. If the drive is missing, add a new disk and attach it. If it exists but is not listed, detach and reattach it, then save. Also confirm the Windows 11 ARM ISO is attached as a CD/DVD drive, not as a hard disk. Boot the VM and return to disk selection. If the disk still does not appear, the installer may lack the VirtIO storage driver; load it from a mounted driver ISO during setup. For the **utm windows 11 installer disk** step, treat an empty list as an attachment problem and an unallocated entry as a partitioning problem. Verification test: after reattaching, the disk should appear as unallocated space you can select and format. If it appears, proceed; if not, stop and capture the VM settings before further changes. Rollback note: if you added or removed drives, revert to the previous configuration before retrying, so you do not lose an existing installation. If the disk remains invisible after these checks, [Ask for help](/#consult).

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

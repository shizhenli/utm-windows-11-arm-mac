---
title: "UTM Snapshots Not Restoring: When the VM Hangs or Slows Down"
description: "Troubleshoot UTM snapshots not restoring on Windows 11 ARM when the VM is slow or won't shut down. Step-by-step checks, verification, and recovery."
seo_title: "UTM Snapshots Not Restoring: Fix a Slow or Hung Windows 11 ARM VM"
seo_description: "Troubleshoot UTM snapshots not restoring on Windows 11 ARM when the VM is slow or won't shut down. Step-by-step checks, verification, and recovery."
keywords:
  - "utm snapshots not restoring"
date: 2026-12-12T11:18:30+08:00
publishDate: 2026-12-12T11:18:30+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You restored a snapshot on your Windows 11 ARM VM, and now it is crawling or will not shut down, leaving you stuck before you can diagnose anything.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## Confirm the VM is actually hung

Open UTM and select the VM. Check the CPU and memory graphs in the sidebar. If CPU sits near 100% with no disk activity, the guest is spinning. If the graphs are flat but the window is frozen, the VM process is stuck. Try the menu action to send a shutdown request. If nothing changes after two minutes, the guest is not responding to ACPI.

## Check the snapshot chain

In UTM, open the snapshots panel and look at the list. A restore that leaves the VM unbootable often means the active snapshot points to a parent disk that moved or was deleted. Confirm the VM's virtual disk still exists at the path shown in the VM settings. If the path is missing, the restore cannot complete. Also check free space on the Mac; a nearly full disk makes restores slow and can corrupt the chain.

## Force a clean stop, then test

Use the VM menu to force stop the machine, wait for the process to end, then start it again without restoring. If it boots, shut it down normally from Windows. That is your verification test: a clean boot and a clean shutdown mean the snapshot state is usable again. If it still hangs, delete the problematic snapshot and keep the last known-good one.

## Recovery note

Before deleting anything, duplicate the VM bundle in Finder so you keep a rollback copy. If **utm snapshots not restoring** keeps recurring, the disk image may be damaged and a fresh install from your ISO is safer. For guided diagnosis, [ask for help](/#consult).

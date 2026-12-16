---
title: "UTM Windows 11 ARM Slow or Won't Shut Down: Diagnose Before You Force Quit"
description: "Fix a slow or stuck Windows 11 ARM VM in UTM on Apple Silicon. Check disk, memory, and snapshot state, then verify with a clean shutdown and restore point."
seo_title: "UTM Windows 11 ARM Slow or Won't Shut Down: Fix the Hang"
seo_description: "Fix a slow or stuck Windows 11 ARM VM in UTM on Apple Silicon. Check disk, memory, and snapshot state, then verify with a clean shutdown and restore point."
keywords:
  - "utm virtual machine slow"
date: 2026-12-16T11:12:18+08:00
publishDate: 2026-12-16T11:12:18+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

Your Windows 11 ARM VM in UTM has become sluggish or is stuck at shutdown, and you want to diagnose it before forcing anything.

## Check the VM's current state first

Open UTM and look at the VM window. If it shows a black screen with a spinner, the guest is still running. If it shows a paused icon, the VM is suspended. A paused VM will feel slow when resumed and can hang on shutdown. Click the pause button to resume, then wait two minutes before judging speed.

Next, open the VM settings and confirm memory and CPU. On an 8 GB Mac, give the VM no more than 4 GB RAM and 4 CPU cores. Oversubscribing causes swap pressure and makes the **utm virtual machine slow** and unresponsive.

## Check disk and snapshot state

In UTM, open the VM's drive settings and confirm the virtual disk is not nearly full. In Windows, open Settings > System > Storage. If free space is under 10 percent, shut down cleanly and expand the disk image in UTM before restarting.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

If the VM became unbootable after a snapshot restore, do not restore again. Instead, create a new snapshot of the current state, then try booting with the previous snapshot. A failed restore often leaves a partial disk state; keeping the current snapshot preserves your recovery path.

## Verification test

Shut down Windows from the Start menu, not by closing the UTM window. A healthy VM powers off within 60 seconds. Then start it again and time the boot to the desktop. If it reaches the desktop in under two minutes and shuts down cleanly, the issue is resolved.

## Rollback note

If the VM still hangs, revert to the snapshot you created before testing. If you need a guided diagnosis, [Ask for help](/#consult).

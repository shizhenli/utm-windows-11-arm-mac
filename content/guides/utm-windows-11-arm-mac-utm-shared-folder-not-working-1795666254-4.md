---
title: "UTM Shared Folder Not Working: When Windows 11 ARM Shows No Drive or Network Path"
description: "Troubleshoot a UTM shared folder that is configured but never appears in Windows 11 ARM. Check the share path, SPICE tools, and network settings, then verify with a simple test."
seo_title: "UTM Shared Folder Not Working: Fix Missing Drive in Windows 11 ARM"
seo_description: "Troubleshoot a UTM shared folder that is configured but never appears in Windows 11 ARM. Check the share path, SPICE tools, and network settings, then verify with a simple test."
keywords:
  - "utm shared folder not working"
date: 2026-12-10T11:07:22+08:00
publishDate: 2026-12-10T11:07:22+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You configured a shared folder in UTM, but Windows 11 ARM shows no drive letter or network path, and you are stuck before any controlled diagnosis.

## Confirm the share is actually attached
Open the VM's settings in UTM and select the shared folder entry. Check that the directory path still exists on the Mac and that the share is enabled for this VM, not just saved globally. A missing or renamed host folder silently removes the share from the guest. Also confirm you are editing the correct VM if you have several.

## Check the sharing method inside Windows
UTM shares usually arrive through SPICE tools or a network share. In Windows, open Device Manager and look under System devices for a SPICE or VirtIO component. If it is missing or has a warning icon, the guest cannot see the share. Next, open File Explorer and type \\localhost into the address bar. If that fails, the share service is not running in the guest.

## Test with a network path
Open Command Prompt and run net use. A listed mapping means the share exists but Explorer is hiding it; no output means Windows never received it. Then ping the host gateway shown in UTM's network settings. A reply confirms networking works, so the fault is in the share layer, not the adapter.

## Rollback and recovery
Before changing settings, note the current share path and method. If a change makes things worse, remove the share entry, restart the VM, and re-add it with the same host folder. Keep a snapshot so you can return to a known-good state.

If these checks do not restore the folder, this is a **utm shared folder not working** case that needs a closer look at your VM configuration.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

[Ask for help](/#consult) with your UTM version and the results above.

---
title: "UTM Share Configured but No Drive Appears in Windows 11 ARM: Diagnose the Missing Network Path"
description: "Troubleshoot a UTM shared folder that is configured but not visible in Windows 11 ARM. Check the share protocol, verify the network path, and restore access."
seo_title: "UTM Share Configured but No Drive Appears in Windows 11 ARM: Diagnose the Missing Network Path"
seo_description: "Troubleshoot a UTM shared folder that is configured but not visible in Windows 11 ARM. Check the share protocol, verify the network path, and restore access."
keywords:
  - "utm shared folder not working"
date: 2026-11-30T11:12:02+08:00
publishDate: 2026-11-30T11:12:02+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You configured a shared folder in UTM, but Windows 11 ARM shows no drive or network path, so you are stuck before you can even start a proper diagnosis. Let's walk through the likely causes and get that share visible.

## Check the share protocol and Windows support

First, open UTM's VM settings and confirm the shared folder is enabled. Note the protocol: UTM offers VirtIO-FS and SMB. Windows 11 ARM does not natively mount VirtIO-FS shares, so if you selected VirtIO-FS, switch to SMB. Save the change and restart the VM. After restart, open File Explorer and look under Network. If the share still does not appear, the protocol mismatch was likely the cause.

## Verify the network path manually

If the share is set to SMB, Windows should see it as a network location. Open File Explorer, type \\Mac\ in the address bar, and press Enter. If you get an error, the VM may not be on the same network. Check that the network adapter is set to Shared Network or Bridged in UTM settings. Then run `ipconfig` in Command Prompt and confirm the VM has an IP address. If it does, try `ping` to your Mac's IP. A successful ping means the network is fine; a failure points to a network configuration issue.

## Verification test

Once you have switched to SMB and confirmed network connectivity, open File Explorer and navigate to Network. The shared folder should appear as a computer or folder. Double-click it and enter your Mac credentials if prompted. If the folder opens, the **utm shared folder not working** issue is resolved.

## Rollback and recovery

If changes make things worse, revert the shared folder protocol to its previous setting and restart the VM. You can also remove and re-add the share in UTM settings. For persistent problems, [ask for help](/#consult) before making further changes.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

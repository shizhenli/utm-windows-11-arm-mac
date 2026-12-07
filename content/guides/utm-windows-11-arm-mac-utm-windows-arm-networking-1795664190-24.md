---
title: "UTM Windows 11 ARM Networking: Restore the Missing Network Adapter"
description: "Step-by-step fix when Windows 11 ARM in UTM has no network adapter or cannot reach the host. Check VM settings, drivers, and run a ping test."
seo_title: "UTM Windows 11 ARM Networking: Fix No Network Adapter"
seo_description: "Step-by-step fix when Windows 11 ARM in UTM has no network adapter or cannot reach the host. Check VM settings, drivers, and run a ping test."
keywords:
  - "utm windows arm networking"
date: 2026-12-07T11:12:12+08:00
publishDate: 2026-12-07T11:12:12+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You're running Windows 11 ARM in UTM on your Apple Silicon Mac, and the VM shows no network adapter or cannot reach the host. Start by shutting down the VM completely, then open UTM and select the VM. Click Edit, go to Network, and confirm a network mode is selected—Shared Network is the usual choice for internet access. If it's set to Emulated VLAN or Host Only, switch to Shared Network and save.

## Check the adapter inside Windows

Boot the VM and open Device Manager. Expand Network adapters. If you see a yellow warning icon or no adapter at all, right-click the VM name and choose Scan for hardware changes. A missing adapter often means the virtual hardware wasn't presented at boot. Shut down again, remove the network device in UTM's Network settings, then add it back as Shared Network. This forces Windows to re-detect it.

## Verify the result

Open Command Prompt in the VM and run ipconfig. You should see an IPv4 address like 192.168.64.x. Then run ping 192.168.64.1—that's the host gateway in UTM's shared mode. A reply confirms the link works. If ping fails but ipconfig shows an address, disable Windows Firewall temporarily to rule out blocking.

## Rollback note

If changes make things worse, return to UTM's Network settings and restore the previous mode. Removing and re-adding the adapter is safe; it won't delete your Windows installation.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

For persistent **utm windows arm networking** issues, [ask for help](/#consult) with your UTM version and ipconfig output.

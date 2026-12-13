---
title: "UTM Windows 11 ARM Networking: Fix the Missing Adapter or Host Unreachable"
description: "Windows 11 ARM VM in UTM has no network adapter or cannot reach the host. Follow these checks to diagnose and restore utm windows arm networking."
seo_title: "UTM Windows 11 ARM Networking: Fix the Missing Adapter or Host Unreachable"
seo_description: "Windows 11 ARM VM in UTM has no network adapter or cannot reach the host. Follow these checks to diagnose and restore utm windows arm networking."
keywords:
  - "utm windows arm networking"
date: 2026-12-13T09:13:00+08:00
publishDate: 2026-12-13T09:13:00+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You're running Windows 11 ARM in UTM on an Apple Silicon Mac, and the VM shows no network adapter or cannot reach the host, leaving you stuck before a controlled diagnosis.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## Check the UTM Network Mode

Open UTM, select your Windows 11 VM, and click Edit. Go to Network. Confirm a network interface is enabled. For most setups, Shared Network is the right choice because it lets the VM reach the internet and the host through NAT. If it is set to Emulated VLAN or Host Only, switch to Shared Network. Save and start the VM. If Windows still shows no adapter, the problem is inside the guest, not UTM.

## Verify the Adapter Inside Windows

In Windows, open Device Manager and expand Network adapters. You should see a virtual Ethernet adapter. If it has a warning icon, right-click and choose Update driver, then Search automatically. If no adapter appears at all, shut down the VM, remove the network device in UTM, add a new one set to Shared Network, and boot again. This forces Windows to detect fresh hardware.

## Run a Verification Test

Open Command Prompt in the VM and run ipconfig. A working adapter returns an IPv4 address, typically 192.168.64.x for Shared Network. Then run ping 192.168.64.1 to test the host gateway. A reply confirms **utm windows arm networking** is restored. If ping fails but ipconfig shows an address, check macOS firewall settings for UTM.

## Rollback and Recovery

Before changing drivers or removing devices, create a UTM snapshot. If the VM loses connectivity after a change, restore the snapshot and try Host Only mode to isolate whether the issue is NAT or the guest driver. If none of these steps restore the adapter, [ask for help](/#consult) with your UTM version and ipconfig output.

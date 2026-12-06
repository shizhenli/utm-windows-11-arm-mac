---
title: "UTM Windows 11 ARM: When the VM Has No Network Adapter"
description: "Troubleshoot a Windows 11 ARM VM in UTM where no network adapter appears or the host is unreachable. Step-by-step checks, verification, and rollback."
seo_title: "UTM Network Not Working: Fix Missing Adapter in Windows 11 ARM VM"
seo_description: "Troubleshoot a Windows 11 ARM VM in UTM where no network adapter appears or the host is unreachable. Step-by-step checks, verification, and rollback."
keywords:
  - "utm network not working"
date: 2026-12-06T09:12:52+08:00
publishDate: 2026-12-06T09:12:52+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You are running a Windows 11 ARM VM on your Apple Silicon Mac with UTM, and the VM either shows no network adapter at all or cannot reach the host, leaving you stuck before you can diagnose further.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## Check the VM's network device in UTM settings

Shut down the VM completely (not just suspend). In UTM, select the VM and open Settings > Network. Confirm that a network device is present. If the list is empty, add one: choose Emulated VLAN or Shared Network, then save. Start the VM and open Device Manager in Windows. Expand Network adapters. If you see no adapter, or one with a warning icon, the virtual hardware is not being detected. Note the exact device name and status code.

## Verify the adapter inside Windows

If an adapter exists but shows a red X or "No internet," open Settings > Network & Internet > Status. Check that the adapter is enabled. Run `ipconfig /all` in Command Prompt. A missing IPv4 address or a 169.254.x.x address means DHCP is not reaching the VM. This is a common cause of **utm network not working** when the host link is misconfigured.

## Test host reachability

From the VM, run `ping <host-ip>` (find the host IP in macOS System Settings > Network). If pings fail, switch the UTM network mode to Shared Network and restart the VM. Then ping again. Success means the adapter and host link are restored.

## Rollback and recovery

If changes make things worse, revert to the previous UTM network setting and restart. Keep a snapshot before editing network settings so you can restore quickly. If the adapter still does not appear after these checks, [ask for help](/#consult) with your UTM version and Device Manager details.

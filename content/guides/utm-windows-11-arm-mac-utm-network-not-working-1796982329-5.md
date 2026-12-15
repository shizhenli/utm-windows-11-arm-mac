---
title: "UTM Windows 11 ARM VM Has No Network Adapter: Diagnose Before You Reinstall"
description: "Windows 11 ARM VM in UTM shows no network adapter or cannot reach the host. Follow these checks to confirm the virtual NIC, fix the VM configuration, and verify connectivity before reinstalling."
seo_title: "UTM Windows 11 ARM VM No Network Adapter: Diagnose Before Reinstalling"
seo_description: "Windows 11 ARM VM in UTM shows no network adapter or cannot reach the host. Follow these checks to confirm the virtual NIC, fix the VM configuration, and verify connectivity before reinstalling."
keywords:
  - "utm network not working"
date: 2026-12-15T11:12:15+08:00
publishDate: 2026-12-15T11:12:15+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You started your Windows 11 ARM VM in UTM, but inside Windows there is no network adapter or it cannot reach the host. Before you reinstall anything, confirm whether the problem is the VM configuration or Windows itself.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## Check the VM network device in UTM

Shut down the VM completely, then open its settings and select Network. Confirm that a network device is enabled and set to a mode such as Shared Network or Bridged. If the device is set to None, Windows will never see an adapter. If it is set to Bridged, note the interface name; a wrong or inactive interface also produces no connectivity. Change the mode, save, and start the VM again.

## Confirm Windows sees the adapter

Inside Windows, open Device Manager and expand Network adapters. If no adapter is listed, the VM is not presenting one; return to the UTM network settings. If an adapter appears with a warning icon, open its properties and read the error code. A code 10 or code 43 usually means the virtual hardware is not being passed correctly, so recheck the UTM device settings rather than reinstalling Windows.

## Run a verification test

In Windows, open Command Prompt and run ipconfig /all. Look for an IPv4 address and a default gateway. Then ping the host gateway shown there. A reply confirms the path works; a timeout with a valid address points to a firewall or sharing issue on the Mac. If ipconfig shows no adapter at all, the VM configuration is still wrong.

## Rollback and recovery

If a recent change caused this, revert the VM to its last working snapshot in UTM. If no snapshot exists, record the current network mode, switch to Shared Network, and retest before making further changes. This **utm network not working** check keeps your Windows installation intact. If the adapter still does not appear after these steps, [Ask for help](/#consult) with your UTM network mode and Device Manager error code.

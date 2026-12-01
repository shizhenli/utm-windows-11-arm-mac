---
title: "UTM Network Not Working: Diagnose the Missing Adapter Before You Reinstall"
description: "Step-by-step diagnosis for a Windows 11 ARM VM on UTM where the network adapter is missing or cannot reach the host. Check VM settings, Windows adapter state, and run a ping test before reinstalling."
seo_title: "UTM Network Not Working: Fix Windows 11 ARM VM Adapter"
seo_description: "Step-by-step diagnosis for a Windows 11 ARM VM on UTM where the network adapter is missing or cannot reach the host. Check VM settings, Windows adapter state, and run a ping test before reinstalling."
keywords:
  - "utm network not working"
date: 2026-12-01T11:12:18+08:00
publishDate: 2026-12-01T11:12:18+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You are running a Windows 11 ARM VM in UTM on an Apple Silicon Mac, and the network does not work in the VM, leaving you stuck before you can complete a controlled diagnosis.

## Check the VM Network Mode First

Shut down the VM, open UTM, select the VM, and click Edit. Under Network, confirm a network interface is present. If it is set to Emulated VLAN, change it to Shared Network, save, and start the VM. Shared Network usually gives the guest a usable address through the host. If no interface is listed at all, add one before booting.

## Confirm Windows Sees an Adapter

Inside Windows, open Settings > Network & Internet. If no adapter appears, open Device Manager and expand Network adapters. A missing or warning-marked device means the guest driver did not load. Right-click the device and choose Update driver, then restart Windows. If the adapter appears but shows no IP address, open Command Prompt as administrator and run ipconfig /release, then ipconfig /renew.

## Run a Verification Test

In the VM, open Command Prompt and run ping 8.8.8.8. A reply confirms outbound connectivity. Then run ping followed by your Mac's local IP address. If the first ping works but the second fails, the issue is host-to-guest reachability rather than general internet access. Record both results before changing anything else.

## Rollback and Recovery

If changing the network mode breaks the VM, shut it down and revert to the previous network setting in UTM Edit. Keep a snapshot before further changes so you can return to a known working state. If the adapter still does not appear after these checks, the **utm network not working** problem may need a closer look at your VM configuration;

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

[Ask for help](/#consult) with your ping results and Device Manager screenshot.

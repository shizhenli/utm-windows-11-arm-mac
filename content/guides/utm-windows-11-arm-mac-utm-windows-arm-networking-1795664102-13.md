---
title: "UTM Windows 11 ARM Networking: Restore a Missing Adapter or Host Connection"
description: "Windows 11 ARM VM in UTM has no network adapter or cannot reach the host. Follow these checks to diagnose and restore utm windows arm networking."
seo_title: "UTM Windows ARM Networking Fix: No Adapter or Host Unreachable"
seo_description: "Windows 11 ARM VM in UTM has no network adapter or cannot reach the host. Follow these checks to diagnose and restore utm windows arm networking."
keywords:
  - "utm windows arm networking"
date: 2026-12-03T11:12:24+08:00
publishDate: 2026-12-03T11:12:24+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You are running a Windows 11 ARM VM in UTM on an Apple Silicon Mac, and the guest has no network adapter or cannot reach the host, leaving you stuck before a controlled diagnosis.

## Confirm the VM's network hardware

Shut down the VM, open its settings, and inspect the Network section. If the adapter is set to None, Windows will never see a NIC. Set it to Shared Network or Emulated VLAN, save, and boot. In Windows, open Device Manager and expand Network adapters. A missing or yellow-banged device means the virtual NIC is not being presented or its driver did not load. If the adapter appears healthy, continue below.

## Check host reachability and addressing

In the VM, run `ipconfig /all`. A 169.254.x.x address means DHCP did not answer; an empty or absent adapter confirms the hardware layer. From the host, ping the VM's address if one exists. If the VM has an address but the host is unreachable, the shared network may be isolated. Switch the network mode to Emulated VLAN, reboot, and test again. This is the core of **utm windows arm networking**: the mode must match how you expect traffic to flow.

## Verification test

With the VM running, open Command Prompt and run `ping 8.8.8.8`, then `ping <host-ip>`. A reply to the first proves outbound routing; a reply to the second proves host visibility. If both fail, run `ipconfig /release` then `ipconfig /renew` and retest.

## Rollback and recovery

Before changing modes, note the original setting. If a new mode breaks connectivity, revert to the previous mode and reboot the VM. If the adapter vanishes entirely, remove and re-add the network device in UTM settings, then reinstall the virtio network driver inside Windows.

If these steps do not restore the expected result,

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

[Ask for help](/#consult).

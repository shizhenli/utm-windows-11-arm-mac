---
title: "UTM Windows 11 ARM Networking: When the VM Has No Adapter or Cannot Reach the Host"
description: "Troubleshoot UTM Windows 11 ARM networking when the VM has no network adapter or cannot reach the host. Step-by-step checks, verification, and rollback."
seo_title: "UTM Windows 11 ARM Networking: Fix No Adapter or Host Reachability"
seo_description: "Troubleshoot UTM Windows 11 ARM networking when the VM has no network adapter or cannot reach the host. Step-by-step checks, verification, and rollback."
keywords:
  - "utm windows arm networking"
date: 2026-12-17T11:12:19+08:00
publishDate: 2026-12-17T11:12:19+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

## Troubleshooting

You are running a Windows 11 ARM VM in UTM on your Apple Silicon Mac, and at the network step the VM has no adapter or cannot reach the host. Start by shutting down the VM, not suspending it. In UTM, open the VM settings and inspect the Network section. Confirm at least one network interface is listed and enabled. If it is set to Emulated VLAN, change it to Shared Network, save, and boot. In Windows, open Device Manager and expand Network adapters. If you see an unknown device or a yellow warning, right-click and update the driver automatically; if Windows reports the best driver is already installed, note that result and move on. Next, open Settings > Network & Internet. If no adapter appears, the virtual hardware is not being presented, so return to UTM settings and verify the interface is attached to the correct virtual machine, not a duplicate. If an adapter appears but shows no IP address, open Command Prompt and run ipconfig /all. A 169.254 address means DHCP did not answer; set a static address in the same subnet as the UTM shared network, typically 192.168.64.x with gateway 192.168.64.1. This is the core of **utm windows arm networking**: match the guest to the virtual switch. To verify, run ping 192.168.64.1 from Windows; a reply confirms host reachability. If it fails, switch the interface to Bridged and test again. If networking breaks after a change, revert the UTM network setting to its previous mode and reboot the VM. For guided diagnosis, [Ask for help](/#consult).

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

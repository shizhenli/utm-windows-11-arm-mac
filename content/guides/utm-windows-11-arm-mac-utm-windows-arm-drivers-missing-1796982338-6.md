---
title: "UTM Windows 11 ARM: Clear the x86 App Compatibility Error When Drivers Are Missing"
description: "Fix the x86 app compatibility error in Windows 11 ARM on UTM by checking driver availability, using the right install method, and verifying with a simple test."
seo_title: "UTM Windows 11 ARM Drivers Missing: Fix x86 App Compatibility Error"
seo_description: "Fix the x86 app compatibility error in Windows 11 ARM on UTM by checking driver availability, using the right install method, and verifying with a simple test."
keywords:
  - "utm windows arm drivers missing"
date: 2026-12-16T09:13:04+08:00
publishDate: 2026-12-16T09:13:04+08:00
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

You are running Windows 11 ARM in UTM on your Apple Silicon Mac, and an x86 app or driver refuses to install with an arm app compatibility error.

## Confirm the error type

First, distinguish a missing ARM driver from a 32-bit x86 driver that simply cannot load. Open Device Manager, find the device with a warning icon, and check its Properties > Details > Hardware Ids. If the hardware ID contains `ARM64`, Windows needs an ARM64 driver. If it contains `x86` or `x64`, that driver cannot run natively on ARM. This is your **utm windows arm drivers missing** checkpoint: the driver is absent or incompatible, not a UTM fault.

## Check driver availability

Right-click the device, choose Update driver, then Search automatically. If Windows finds nothing, visit the device maker's site and look specifically for an ARM64 build. Many vendors list only x86/x64 drivers, which will not install. For apps, right-click the installer, choose Properties > Compatibility, and confirm the file is not marked as blocked. Then run the installer as administrator. If it still refuses, the app likely lacks an ARM64 build.

## Verification test

Create a simple test: open PowerShell as administrator and run `Get-WindowsDriver -Online | Select-Object Driver, ProviderName`. Look for your device's driver in the list. If it is absent, the driver is not installed. Then try installing a known ARM64 app from the Microsoft Store; if that succeeds, your ARM compatibility layer is working and the problem is specific to the x86 driver.

## Rollback and recovery

Before changing drivers, create a restore point: run `Checkpoint-Computer -Description "BeforeDriverFix"`. If a new driver causes instability, open Device Manager, right-click the device, choose Properties > Driver > Roll Back Driver. If that option is greyed out, use System Restore to return to the checkpoint.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

If these steps do not resolve the error, [Ask for help](/#consult) with your Device Manager hardware IDs and the exact installer message.

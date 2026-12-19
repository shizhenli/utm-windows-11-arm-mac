---
title: "UTM Windows 11 ARM Drivers Missing: Repair the Virtio Stack"
description: "Diagnose missing virtio drivers in a UTM Windows 11 ARM VM, restore the driver stack safely, and verify before you roll back."
seo_title: "UTM Windows ARM Drivers Missing: Repair Virtio and x86 Errors"
seo_description: "Diagnose missing virtio drivers in a UTM Windows 11 ARM VM, restore the driver stack safely, and verify before you roll back."
keywords:
  - "utm windows arm drivers missing"
date: "2026-11-15T19:12:17+08:00"
publishDate: "2026-11-15T19:12:17+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

A Windows 11 ARM guest in UTM that reports missing drivers, shows unknown devices in Device Manager, or refuses an x86 installer is almost always missing the virtio driver set rather than failing at the hypervisor layer. The guest boots, but it has no working storage, network, or display driver to talk to the virtual hardware UTM presents.

This guide treats **utm windows arm drivers missing** as a driver-stack problem first and an application-compatibility problem second. Work through the triage table, confirm what the guest actually sees, then repair in a way you can reverse.

## Quick triage: match the symptom to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Device Manager shows "Other devices" or yellow marks on PCI devices | Virtio drivers never installed or installed from the wrong architecture | Device Manager hardware IDs and the mounted ISO contents |
| Installer or setup cannot see the target disk | Virtio SCSI/block driver absent during setup | Whether the virtio ISO is attached and loaded via "Load driver" |
| x86 app installer exits with an architecture or compatibility error | Guest is ARM64 and the app is x86/x64 without emulation support | `PROCESSOR_ARCHITECTURE` in the guest and the installer's target |
| No network adapter after boot | Virtio net driver missing or the NIC model changed | Adapter presence in Device Manager and UTM network settings |
| Display stuck at low resolution or no acceleration | Virtio GPU driver missing | Display adapter entry in Device Manager |

## Confirm what the guest actually sees

Before changing anything, capture the current state. Open Device Manager in the guest (`devmgmt.msc`) and expand **Other devices**. Right-click an unknown device, choose **Properties > Details**, and select **Hardware Ids**. Virtio devices carry vendor ID `VEN_1AF4`. If you see that vendor with no matching driver, the diagnosis is settled.

From an elevated PowerShell prompt in the guest, collect the architecture and driver inventory:

```powershell
$env:PROCESSOR_ARCHITECTURE
Get-PnpDevice -PresentOnly | Where-Object { $_.Status -ne 'OK' } |
  Select-Object FriendlyName, Status, InstanceId | Format-Table -AutoSize
Get-CimInstance Win32_PnPSignedDriver |
  Where-Object { $_.DeviceName -match 'VirtIO|Red Hat|QEMU' } |
  Select-Object DeviceName, DriverVersion, InfName | Format-Table -AutoSize
```

On the macOS host, confirm which ISO and disk are attached to the VM. UTM stores configuration under `~/Library/Containers/com.utmapp.UTM/Data/Documents/` as `.utm` bundles; the VM's `config.plist` lists attached drives and their interface types. Check that the virtio ISO is present and that the disk interface matches the driver you intend to install.

If the guest cannot see the disk at all during setup, the problem is earlier in the chain than a missing driver in Windows. Review [UTM Windows 11 ARM Installer Cannot Find the Virtual Disk](/guides/utm-windows-11-arm-mac/) before continuing here.

## Repair the virtio driver stack

1. Download the current `virtio-win` ISO from the Fedora project and attach it to the VM as a CD/DVD drive in UTM settings. Keep the existing Windows ISO attached only if you still need it.
2. Boot the guest. If Windows Setup is running, choose **Load driver > Browse** and point to the `viostor\w11\ARM64` folder on the virtio ISO.
3. If Windows is already installed, open an elevated prompt and run the installer from the mounted ISO:

```powershell
# Replace E: with the mounted virtio ISO drive letter
Get-ChildItem E:\ | Select-Object Name
cd E:\virtio-win-gt-arm64
.\virtio-win-gt-arm64.msi
```

4. Reboot the guest and re-check Device Manager. Every `VEN_1AF4` device should now have a signed driver and no warning icon.
5. If a single device remains unknown, install it manually: **Update driver > Browse my computer > Let me pick > Have Disk**, then select the matching `.inf` from the ISO's `ARM64` folder.

Do not install x64 or x86 driver packages into an ARM64 guest. Mixed-architecture driver installs are a common cause of a stack that looks present but does not function.

## Verification pass condition

Treat the repair as complete only when all of the following hold after a clean reboot:

- `Get-PnpDevice -PresentOnly` returns no entries with a status other than `OK`.
- Device Manager shows no **Other devices** category and no yellow warning icons.
- The virtio network adapter appears and the guest can reach the host gateway.
- The virtio disk is visible in Disk Management with a healthy volume.

If the network adapter is still absent after the driver install, the fault has moved to the UTM network configuration. See [UTM Network Not Working: Fix the Missing Adapter in Windows 11 ARM](/guides/utm-windows-11-arm-mac-utm-network-not-working-1794645967-5/) for that path.

## Backup and rollback

Before installing or updating drivers, take a UTM snapshot and label it with the date and the driver version. If the guest fails to boot or devices regress after the install, restore that snapshot rather than attempting a manual driver rollback inside Windows. Snapshots that will not restore are their own failure mode; if you hit that, follow [UTM Snapshots Not Restoring: Fix a Slow or Unbootable Windows 11 ARM VM](/guides/utm-windows-11-arm-mac-utm-snapshots-not-restoring-1794660814-1/).

For a lighter rollback, use Device Manager: right-click the affected device, choose **Properties > Driver > Roll Back Driver**. This only works if a previous driver is still cached, so it is not a substitute for a snapshot.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## When the error is really x86 app compatibility

A missing driver stack and an x86 install refusal can look similar because both surface as an error during setup. If Device Manager is clean and the virtio devices are healthy, the remaining error is usually architecture, not drivers. Confirm the guest architecture with `$env:PROCESSOR_ARCHITECTURE`; an `ARM64` result means x86 and x64 installers need emulation support that Windows 11 ARM does not provide for every binary. The detailed decision path is in [UTM Windows 11 ARM App Compatibility: Fix the x86 Install Refusal](/guides/utm-windows-11-arm-mac-utm-windows-arm-app-compatibility-1794645960-4/).

If you have already ruled out drivers and architecture and the VM still misbehaves, the [diagnostic kit](/diagnostic-kit/) collects the host and guest state needed for a deeper look. For environments with multiple VMs or shared storage, a short scoping call via [consultation](/#consult) is usually faster than trial and error.

## FAQ

### Why does Device Manager show unknown devices after a clean Windows 11 ARM install?

Windows 11 ARM includes inbox drivers for common hardware but not for the virtio devices UTM presents. The unknown devices are the virtio block, network, and GPU controllers waiting for the `virtio-win` driver package. Install the ARM64 build from the virtio ISO and reboot.

### Can I use the x64 virtio drivers in an ARM64 guest?

No. The driver binaries must match the guest architecture. An x64 package may install without an obvious error but will not bind correctly to the ARM64 device stack. Always select the `ARM64` folder on the virtio ISO.

### The disk works but the network adapter is missing. Is that still a driver problem?

Usually yes, if the virtio net driver was never installed. Check Device Manager for a `VEN_1AF4` network device with no driver. If the device is present and healthy but still has no connectivity, the issue is in UTM's network settings rather than the driver stack.

### Do I need to reinstall Windows after fixing missing drivers?

No. Installing the virtio driver package into an existing guest is sufficient in most cases. Reinstall only if the driver stack is so corrupted that devices cannot be enumerated at all, and take a snapshot first so you can return to the working state.

---
title: "UTM Network Not Working: Restore the Missing Windows 11 ARM Adapter"
description: "Diagnose a missing network adapter in a UTM Windows 11 ARM VM: check the virtual NIC, driver state, and DHCP, then repair and verify safely."
seo_title: "UTM Network Not Working: Fix the Missing Windows 11 ARM NIC"
seo_description: "Diagnose a missing network adapter in a UTM Windows 11 ARM VM: check the virtual NIC, driver state, and DHCP, then repair and verify safely."
keywords:
  - "utm network not working"
date: "2026-11-15T19:12:17+08:00"
publishDate: "2026-11-15T19:12:17+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

When **UTM network not working** shows up as a missing adapter, the usual cause is not a broken Windows install. It is a mismatch between the virtual network card UTM presents to the guest and the driver Windows 11 ARM has loaded, or a NIC that was never attached to the VM configuration in the first place. The symptom is consistent: Device Manager shows no Ethernet device, `ipconfig` returns nothing useful, and the VM behaves as if it were built without networking.

## Quick triage: match the symptom to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| No adapter at all in Device Manager, no unknown devices | Virtual NIC not attached in UTM settings | UTM VM settings, Network tab |
| Unknown device with a yellow warning icon | Driver missing or wrong virtio driver | Device Manager hardware IDs |
| Adapter present but `ipconfig` shows 169.254.x.x | DHCP not reaching the guest | UTM network mode and host connectivity |
| Adapter present, link down, no traffic | Emulated NIC type mismatch or host bridge problem | Network mode (Shared vs Bridged) |
| Works after reboot, fails after snapshot restore | Saved state captured a broken NIC binding | Snapshot and saved-state history |

## Confirm what the guest actually sees

Start inside Windows 11 ARM. Open Device Manager (`devmgmt.msc`) and expand Network adapters. If the list is empty, also check Other devices for an entry with a warning badge. Then run the following in an elevated Command Prompt or PowerShell to capture the hardware ID and current IP state.

```powershell
Get-PnpDevice -Class Net | Format-Table Status, FriendlyName, InstanceId -AutoSize
Get-NetAdapter | Format-Table Name, InterfaceDescription, Status, MacAddress -AutoSize
ipconfig /all
```

If `Get-NetAdapter` returns nothing but `Get-PnpDevice -Class Net` shows an unknown device, the driver is the problem. If both return nothing, the virtual NIC is not attached. To identify the exact device, open the unknown device's properties, go to Details, and read the Hardware Ids. A virtio adapter typically reports a vendor ID beginning with `VEN_1AF4`; an emulated Intel adapter reports `VEN_8086`.

On the macOS side, confirm the VM configuration. In UTM, select the VM, open Settings, and check the Network tab. Note whether a network interface is listed at all, which mode it uses (Shared Network, Bridged, or Host Only), and whether the interface is enabled. UTM stores VM configuration in the `.utm` bundle; the network section lives in `config.plist` inside that bundle. You can inspect it without editing:

```bash
plutil -p ~/Library/Containers/com.utmapp.UTM/Data/Documents/YourVM.utm/config.plist | grep -A 12 -i network
```

If the network array is empty, no amount of driver work inside Windows will help. Attach an interface first.

## Repair the virtual NIC and driver

Work from the outside in, and change one thing at a time.

1. **Attach or re-enable the NIC in UTM.** In VM Settings, Network, add an interface if none exists. Shared Network is the simplest choice for general use; Bridged is appropriate when the guest needs its own address on the physical LAN. Save the setting with the VM shut down, not suspended.
2. **Install the virtio network driver if the device is unknown.** Mount the virtio-win ISO in the VM's CD/DVD drive, then in Device Manager right-click the unknown device, choose Update driver, Browse, and point to the `NetKVM\w11\ARM64` folder on the mounted ISO. If you do not have the ISO attached, add it under Drives in UTM settings.
3. **Switch NIC model if the driver will not bind.** Some Windows 11 ARM builds handle the emulated adapter more reliably than virtio. Change the network card model in UTM settings, shut down fully, and boot again. Do not test by suspending and resuming; saved state can preserve the broken binding.
4. **Reset the network stack inside Windows** only after the adapter appears. Run `netsh winsock reset` and `netsh int ip reset`, then reboot.

If the adapter appears but never gets an address, verify the UTM network mode against your host. Shared Network depends on the host's internet connection and UTM's internal DHCP; Bridged depends on the physical router. A bridged VM on a network that blocks new MAC addresses will show link up but no lease.

## Verification pass condition

Treat the repair as complete only when all of the following hold after a full shutdown and cold boot:

- Device Manager lists a network adapter with no warning icon.
- `Get-NetAdapter` shows Status `Up`.
- `ipconfig /all` shows a valid IPv4 address, subnet mask, default gateway, and DNS servers, not a 169.254.x.x address.
- `ping` to the gateway succeeds, and a DNS lookup such as `nslookup example.com` returns an answer.

If the adapter is present and up but DNS fails, the problem is name resolution, not the NIC. If the adapter disappears again after a reboot, the driver binding is not persisting; recheck that you installed the ARM64 driver and not an x64 package.

## Backup and rollback

Before changing drivers or NIC models, take a UTM snapshot with the VM shut down. If the change makes the VM unbootable or the adapter worse, restore that snapshot rather than stacking more fixes. Keep a copy of the working `config.plist` from the `.utm` bundle so you can compare network settings later. If a snapshot itself fails to restore, the recovery steps in [UTM Snapshots Not Restoring: Fix a Slow or Unbootable Windows 11 ARM VM](/guides/utm-windows-11-arm-mac-utm-snapshots-not-restoring-1794660814-1/) cover the safe path back. For driver packages, keep the virtio-win ISO version that worked; swapping ISO versions mid-troubleshoot is a common source of confusion.

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

## Related failures that look like network problems

A VM that cannot see its disk during setup will also appear to have no working devices, and the symptoms overlap enough to mislead. If you are still in the installer, check [UTM Windows 11 ARM Installer Cannot Find the Virtual Disk](/guides/utm-windows-11-arm-mac/) before chasing network drivers. If apps install but fail to launch after networking is fixed, the issue is usually architecture, covered in [UTM Windows 11 ARM App Compatibility: Fix the x86 Install Refusal](/guides/utm-windows-11-arm-mac-utm-windows-arm-app-compatibility-1794645960-4/). Shared folders failing alongside network issues often point to a broader guest integration problem; see [UTM Shared Folder Not Working: Fix the Missing Drive in Windows 11 ARM](/guides/utm-windows-11-arm-mac-utm-shared-folder-not-working-1794645952-3/) for that path.

For environments with multiple VMs, bridged VLANs, or managed host networks, the checks above may not isolate the fault. The [diagnostic kit](/diagnostic-kit/) provides a structured collection pass for those setups. If you need help interpreting the results, you can [request a consultation](/#consult).

## FAQ

### Why does Windows 11 ARM show no network adapter in UTM at all?

Either the virtual NIC is not attached in the VM's Network settings, or Windows has no driver for the adapter UTM presents. Check the UTM Network tab first; if an interface exists, look for an unknown device in Device Manager and install the ARM64 virtio network driver.

### Which network mode should I use for a Windows 11 ARM VM in UTM?

Shared Network is the default and works for most users because it uses the host connection and UTM's internal DHCP. Use Bridged only when the guest needs its own address on the physical LAN and the router permits new devices. Host Only is for isolated testing without internet access.

### The adapter is present but gets a 169.254 address. What is wrong?

The guest is not receiving a DHCP lease. Confirm the UTM network mode matches your host setup, check that the host has connectivity, and run `ipconfig /release` then `ipconfig /renew` in the guest. On bridged networks, router MAC filtering or DHCP exhaustion can cause the same result.

### Can a snapshot restore break networking in the VM?

Yes. A saved state can capture a NIC binding that no longer matches the current UTM configuration. Shut the VM down fully, recheck the Network tab, and cold boot. If the adapter remains missing, reinstall the driver rather than resuming from the saved state.

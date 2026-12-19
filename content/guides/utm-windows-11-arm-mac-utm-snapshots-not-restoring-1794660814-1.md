---
title: "UTM Snapshots Not Restoring: Fix a Stalled Windows 11 ARM VM"
description: "Diagnose why UTM snapshots fail to restore on Windows 11 ARM, verify a clean boot, and roll back safely without losing the working VM state."
seo_title: "UTM Snapshots Not Restoring: Fix Stalled Windows 11 ARM Restore"
seo_description: "Diagnose why UTM snapshots fail to restore on Windows 11 ARM, verify a clean boot, and roll back safely without losing the working VM state."
keywords:
  - "utm snapshots not restoring"
date: "2026-11-15T19:12:17+08:00"
publishDate: "2026-11-15T19:12:17+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Virtualization"
category_slug: "virtualization"
---

When **utm snapshots not restoring** is the symptom, the usual pattern is a restore that appears to finish and then hangs on the UTM progress bar, drops to a black screen, or boots into a Windows recovery loop. In most cases the snapshot itself is intact; the failure comes from a mismatch between the saved disk state and the VM configuration that now points at it, such as a changed disk image path, a missing UEFI variable store, or a snapshot taken while Windows was mid-shutdown.

## Quick triage: match the symptom to the likely cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Restore progress bar completes, VM window stays black | Snapshot captured during a Windows shutdown or Fast Startup state | Confirm the VM was fully shut down before the snapshot was taken |
| "Cannot restore snapshot" or a generic error dialog | Disk image moved, renamed, or stored on an unmounted external volume | Check the disk path in the VM's `config.plist` |
| Restore works but Windows boots to recovery or "Automatic Repair" | Snapshot predates a driver or virtio disk change | Compare the snapshot date against the last driver install |
| VM boots, then freezes at the spinning logo | Snapshot taken with a suspended (not shut down) guest | Check whether the snapshot state is "suspended" rather than "powered off" |
| Restore fails only on one snapshot, others work | That snapshot's data file is truncated or the volume is full | Check free space on the host and the size of the snapshot folder |

## Where UTM keeps snapshot data

UTM stores each VM as a `.utm` bundle. Inside it, the important paths are:

- `~/Library/Containers/com.utmapp.UTM/Data/Documents/` — default location for VM bundles on macOS.
- `<VM>.utm/config.plist` — the VM configuration, including disk image paths, UEFI settings, and the snapshot list.
- `<VM>.utm/Data/` — the qcow2 disk images and any snapshot overlay files.
- `<VM>.utm/Data/efi_vars.fd` — the UEFI variable store; a missing or zero-byte copy breaks boot after restore.

If you moved the `.utm` bundle or renamed a disk file, the paths recorded in `config.plist` no longer resolve, and UTM will refuse the restore or restore into a broken state.

## Diagnostic and reproduction steps

1. **Confirm the VM is fully shut down, not suspended.** In UTM, select the VM and check the state indicator. A snapshot taken while the guest is suspended captures memory state that often will not resume correctly after a host reboot or UTM update.

2. **Inspect the bundle and disk paths.** Open Terminal and list the bundle contents:

```bash
VM="$HOME/Library/Containers/com.utmapp.UTM/Data/Documents/Windows11.utm"
ls -la "$VM" "$VM/Data"
plutil -p "$VM/config.plist" | grep -iE "path|snapshot|disk|efi"
```

Compare every path in the output against what actually exists in `Data/`. A path pointing to an old volume name is the most common cause of a failed restore.

3. **Check host free space.** A restore writes a new overlay; if the host volume is nearly full, the restore can fail silently or leave a truncated file. Run `df -h` and confirm you have at least the size of the largest disk image free.

4. **Reproduce with a controlled restore.** Duplicate the `.utm` bundle first (see rollback below), then attempt the restore from UTM's snapshot list. Note the exact point of failure: dialog error, black screen, recovery screen, or logo freeze. That point maps to the triage table above.

5. **Check the UEFI variable store.** If `efi_vars.fd` is missing or zero bytes, the restored VM cannot find its boot entry. Restore that file from a known-good backup of the bundle.

6. **Review UTM logs.** Open Console.app and filter for `UTM` or `qemu`, or run:

```bash
log show --last 10m --predicate 'process CONTAINS "UTM" OR process CONTAINS "qemu"' | tail -50
```

Look for `qcow2`, `snapshot`, or `No such file` messages; they usually name the exact missing path.

## Safe repair steps

Work on a copy, never the only copy of the VM.

1. **Back up the bundle.** Quit UTM, then copy the `.utm` bundle to another volume:

```bash
cp -R "$HOME/Library/Containers/com.utmapp.UTM/Data/Documents/Windows11.utm" \
  "$HOME/Desktop/Windows11-backup.utm"
```

2. **Fix broken disk paths.** If `config.plist` references a path that no longer exists, either move the disk file back to the recorded location or edit the path to match the current file. Editing `config.plist` by hand is risky; prefer moving the file to the path UTM expects.

3. **Restore a missing UEFI variable store.** Copy `efi_vars.fd` from your backup bundle into `Data/` and confirm it is non-zero in size.

4. **Discard suspended snapshots.** If the failing snapshot is a suspended state, delete it and take a fresh snapshot after a full Windows shutdown (Start → Power → Shut down, not Restart).

5. **Recreate the snapshot cleanly.** Boot the VM, confirm Windows reaches the desktop, shut down fully, then take a new snapshot. This gives you a known-good restore point.

6. **If the restore still fails, rebuild the VM configuration.** Create a new VM in UTM pointing at the same disk image, attach the same ISO and virtio drivers, and boot. This bypasses a corrupted `config.plist` without touching the disk data.

### Verification pass condition

The repair is complete when a restore from the snapshot list boots Windows 11 ARM to a usable desktop without recovery prompts, and the VM shuts down cleanly from within Windows. If the VM boots but networking or shared folders are missing afterward, that is a separate configuration issue covered in [UTM Network Not Working: Fix the Missing Adapter in Windows 11 ARM](/guides/utm-windows-11-arm-mac-utm-network-not-working-1794645967-5/) and [UTM Shared Folder Not Working: Fix the Missing Drive in Windows 11 ARM](/guides/utm-windows-11-arm-mac-utm-shared-folder-not-working-1794645952-3/).

### Rollback procedure

If a repair makes things worse, quit UTM, delete the working bundle, and restore the backup copy:

```bash
rm -rf "$HOME/Library/Containers/com.utmapp.UTM/Data/Documents/Windows11.utm"
cp -R "$HOME/Desktop/Windows11-backup.utm" \
  "$HOME/Library/Containers/com.utmapp.UTM/Data/Documents/Windows11.utm"
```

Reopen UTM and confirm the VM appears in the list before attempting any further changes.

## When the snapshot problem is really a shutdown or driver problem

A VM that will not shut down cleanly produces snapshots that will not restore cleanly. If Windows hangs on shutdown or the VM is generally sluggish, work through [UTM Windows 11 ARM Slow or Won't Shut Down: A Controlled Diagnosis](/guides/utm-windows-11-arm-mac-utm-virtual-machine-slow-1794645983-7/) before taking new snapshots. Similarly, if the restore lands in a boot loop, the cause may be the same restart cycle described in [UTM Windows 11 Install Loop: Break the Restart Cycle Before Setup Completes](/guides/utm-windows-11-arm-mac-utm-windows-11-install-loop-1794660818-2/).

![UTM virtual machine settings showing a Windows ISO and virtio disk](/images/service-detail-960.webp "UTM Windows 11 ARM disk and driver check")

For environments with multiple VMs, shared storage, or scripted snapshot schedules, the [diagnostic kit](/diagnostic-kit/) collects the bundle paths, disk state, and log excerpts needed to narrow the failure quickly. If you have already worked through the steps above and the restore still fails, you can [request a consultation](/#consult) with the VM bundle details and the exact failure point.

## FAQ

### Why does UTM say the snapshot cannot be restored after I moved the VM?

UTM records absolute disk paths in `config.plist`. Moving the `.utm` bundle to a new folder or volume breaks those paths. Move the bundle back to its original location, or update the disk paths to match the new location before restoring.

### Can I restore a snapshot taken while Windows was suspended?

Sometimes, but it is unreliable across host reboots and UTM updates. Suspended snapshots capture memory state that may not resume correctly. Prefer snapshots taken after a full Windows shutdown, and delete suspended snapshots that fail to restore.

### The restore completes but Windows boots to Automatic Repair. What now?

This usually means the snapshot predates a driver or virtio disk change. Boot from a Windows 11 ARM ISO, use Startup Repair, or restore an older snapshot taken before the driver change. If the disk itself is not visible, see [UTM Windows 11 ARM Installer Cannot Find the Virtual Disk](/guides/utm-windows-11-arm-mac/).

### Does deleting a snapshot delete my disk data?

Deleting a snapshot removes the saved state, not the base disk image. However, if the snapshot is the only copy of a change you need, back up the `.utm` bundle before deleting anything. Always keep at least one known-good snapshot and one full bundle backup.

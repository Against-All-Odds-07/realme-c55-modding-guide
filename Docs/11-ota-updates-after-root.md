# 11 - OTA Updates After Root

## Overview

An over-the-air (OTA) update can install successfully on a Realme C55
(RMX3710) and still leave you without root. Android may be running the new
firmware with a stock boot image while the Magisk app is still on your phone.

**Match the image to the running build.** Keep the old stock image for
the old firmware. Never flash a patched image from the previous build
to regain root after an update.

> [!IMPORTANT]
> Magisk tested its [root-preserving OTA procedure](https://topjohnwu.github.io/Magisk/ota.html)
> on Pixel devices only. Treat the steps below as a reference for
> compatible A/B setups. This guide has no confirmed RMX3710 test result.

---

## Why an Update Can Fail

| Package | How it works | What changes after root |
|---|---|---|
| Incremental OTA | Uses data from a specific installed build to construct the new one. | If the updater needs blocks that Magisk or another modification changed, verification can fail. |
| Full OTA | Supplies the complete target images for the partitions it updates. | A fresh boot image can replace the Magisk patch. Device eligibility and signature checks still apply. |

The updater checks the [package signature](https://source.android.com/docs/core/ota/sign_builds)
against trusted keys. A genuine update can still fail if the installed
partition data differs from what an incremental package expects.

### How slots change at reboot

On [A/B devices](https://source.android.com/docs/core/ota/ab), Android prepares the update in the other
slot while you keep using the current one. For example, if the phone is
running from `_a`, it can boot from `_b` after the update. The old patched
`boot_a` may still exist even though Android now starts from `boot_b`.

[Virtual A/B](https://source.android.com/docs/core/ota/virtual_ab) uses snapshots for dynamic partitions such
as `system` and `vendor`. Android merges the changes after a successful boot.
Leave `super` alone and let the updater finish. Avoid manual slot changes
and partition erases while the [merge is in progress](https://source.android.com/docs/core/ota/virtual_ab/implement).

---

## Before Installing

1. Back up important data off the phone. Keep the original stock image and
   record the full realme UI build number under **Settings → About device**.
2. Check whether you can obtain the stock image and recover the phone on
   the **target build**. A flashing method that worked on older firmware
   may be unavailable after an upgrade.
3. With USB debugging enabled and your computer authorized, run these
   read-only checks. Save the output for comparison after reboot.

```bash
adb shell getprop ro.product.device
adb shell getprop ro.build.fingerprint
adb shell getprop ro.build.version.incremental
adb shell getprop ro.boot.slot_suffix
adb shell getprop ro.virtual_ab.enabled
```

The [slot suffix](https://android.googlesource.com/platform/system/core/%2B/main/fs_mgr/fs_mgr_remount.cpp)
(`_a` or `_b`) identifies the slot running **now**.
A value of `true` for [`ro.virtual_ab.enabled`](https://android.googlesource.com/platform/build/%2B/refs/heads/main/target/product/virtual_ab_ota/vabc_features.mk)
indicates Virtual A/B.
Neither value tells you whether the update has finished. If the slot is
blank or unclear, skip the inactive-slot procedure.

### Optional check for a downloaded OTA

If you already have an official OTA ZIP, you can inspect its standard
[Android metadata](https://source.android.com/docs/core/ota/tools) on Linux without installing it.
Replace `update.zip` with the package filename.

```bash
unzip -p update.zip META-INF/com/android/metadata
```

| Metadata field, if present | Compare with |
|---|---|
| `pre-device` | `ro.product.device` before installation |
| `pre-build` | `ro.build.fingerprint` before installation |
| `pre-build-incremental` | `ro.build.version.incremental` before installation |
| `post-build` and `post-build-incremental` | Fingerprint and incremental version after reboot |

Some packages list multiple accepted values separated by `|`. If a required
value does not match, stop. Missing text metadata leaves this check
inconclusive. A match alone cannot authenticate the file.

---

## Installing the Update

### Using the realme UI updater

Open **Settings → About device → realme UI** to
[check for an update](https://www.realme.com/in/support/kw/doc/2055504?queryId=).
Choose your path **before starting the installation**. If the updater is
already waiting for a restart and you did not prepare Magisk beforehand,
let it finish normally and check the running build afterward.

- **Update without keeping root.** If Magisk was your only change and
  you have its stock backup, use **Magisk → Uninstall → Restore Images**.
  Confirm that restoration succeeded, then reboot into the restored
  image. Use the system updater and restart when prompted.
- **Try to keep root.** Read the A/B procedure below first. The timing
  of the reboot matters.
- **Missing backup or other modified partitions.** Stop and verify the
  stock firmware for the current build. Magisk cannot undo changes you
  made separately to `system`, `vendor`, or other partitions.

### Keeping root on a compatible A/B setup

Use this path only if Magisk has a working stock backup, the phone
supports seamless A/B updates, and the updater lets you choose when to
restart. If the phone has already restarted, go to [After Reboot](#after-reboot).

1. Turn off **Automatic system updates** in Developer options if available.
   Make sure the phone will not restart automatically during installation.
2. Before starting the OTA, open **Magisk → Uninstall → Restore Images**.
   If restoration fails, stop here. If it succeeds, **do not reboot yet**.
   Magisk is still running in memory for this session.
3. Start the OTA in realme UI. Wait until installation and optimization
   finish and the updater asks you to restart. Leave that prompt open.
4. In Magisk, choose **Install → Install to Inactive Slot (After OTA)**.
   If the option is missing, skip patching and let the system updater
   complete the reboot. Do not substitute **Direct Install**.
5. Once Magisk reports success, return to the system updater and use its
   restart button.

---

## After Reboot

Run the same `getprop` checks again. Confirm that the phone is running
the intended build, then check the **Installed** version in Magisk.
The following command checks whether your ADB shell can obtain root.

```bash
adb shell su -c id
```

Approve the request on the phone if prompted. Output containing `uid=0`
confirms root for that shell. A denied request can also mean Magisk
refused permission. See [08 - Verifying Root Access](08-verifying-root-access.md).

### If the update succeeded but root is gone

1. Wait for the updater to finish. [Extract the stock image](05-extracting-boot-img.md)
   from firmware matching the **newly installed build and region**.
2. This guide uses `boot.img`. Confirm which image contains the ramdisk
   for your build using the [Magisk installation guide](https://topjohnwu.github.io/Magisk/install.html).
   [Patch it on this phone](06-magisk-and-boot-image.md) and retain an
   untouched copy.
3. Verify the current slot and flashing support for that firmware before
   writing anything. The `boot_a` example in [chapter 07](07-Flashing-the-Patched-Image.md)
   assumes slot A. If you cannot confirm the target or recovery method,
   leave the phone unrooted.
4. If you install the new patch, reboot and repeat the build and root
   checks above.

---

## Troubleshooting

| Symptom | What to check |
|---|---|
| No update appears | Realme rolls updates out in batches. For an unlocked or rooted phone with a missing update, [Realme support](https://www.realme.com/in/support/kw/doc/2053395?queryId=) recommends backing up and contacting a service center. |
| Magisk cannot find a stock backup | Stop before installing. A patched image or an image from another build cannot substitute for the original. |
| Verification fails | Record the error and check the source build and [modified partitions](https://source.android.com/docs/core/ota/ab/ab_implement). Never patch the other slot after a failed update. |
| The old build returns after reboot | The update may have failed or Android may have fallen back to the previous slot. Check the updater status before retrying. |
| The phone keeps restarting | Avoid erasing partitions. Record the last working build and review [Recovery and Unroot](13-recovery-and-unroot.md) before attempting a restore. |

---

## Summary

Verify the build and slot after reboot, then test root separately.
If Android updated successfully and Magisk is missing, keep the working
firmware until you have a matching stock image and a recovery plan.

---

## Next

[12 - Kernel Modules and WiFi Adapter Drivers](12-kernel-modules.md)

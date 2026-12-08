# Fuxi changelog

[English](CHANGELOG.md) · [Русский](CHANGELOG.ru.md)

## 2026-12-08 — Linux 5.15.227 kernel update

- Updated the fuxi kernel base from Linux 5.15.223 to 5.15.227 using the LineageOS `lineage-21` branch. Stable kernel updates were integrated while preserving Xiaomi fuxi-specific HWID, IR, thermal and charging changes. Commit `49f2d35d4418` in `kernel_xiaomi_sm8550`, branch `inf`.
- Compiled 10 changed kernel and driver object files and ran `git diff --check`.
- A full kernel or ROM build was not run. The updated kernel has not been flashed, so on-device operation still needs verification.

## 2026-12-06 — Device/vendor review and OTA setup

The changes below were committed locally on branch `inf`. A new ROM was not built with them. These notes describe source work from this chat and do not claim that it is present in an installed or published build.

### Device, vendor and camera

- Compared the fuxi device trees with RaeBaeXXX and LineageOS repositories. Confirmed the fuxi camera vendor tree matches OS3.0.310.0.WMCCNXM.
- Added the 64-bit zygote selection and display, haptics, NFC and eSE properties from OS3.0.310.
- Updated `qcrilmsgtunnel.apk` to the OS3.0.310 version and corrected the local `abl.img` SHA1. Removed references to init scripts and services absent from the vendor image.
- Preserved stock product identity for the camera and allowed Camera HAL to read the GPU devfreq symlink.
- Updated Dolby DAX properties to 3.8.5.20, registered `misoundfx` and added volume synchronization to Dolby's 0–150 range.
- Switched the common device tree to AIDL/LIRC for the IR service. Aligned the driver, device tree and ueventd permissions for `/dev/lirc0`.
- Added Xiaomi hardware ID and region based WLAN calibration selection, including `regdb_xiaomi.bin`.
- Narrowed MiCharge sysfs permissions and corrected `chown`/`chmod` commands for thermal paths.

### OTA

- Added separate Updater overlay endpoints for GApps and Vanilla and created `xt0032rus/fuxi_ota`.
- Prepared empty Android 17 OTA feeds, a full A/B package metadata generator, installation guides and changelog. No release ZIP is listed yet.

### Validation

- Soong and Kati processed the fuxi configuration. A full ROM build was not run.
- Verified 41 transferred fuxi properties against the OS3.0.310 images and checked SHA1 for all 20 radio images.
- Separately compiled the modified IR driver, WLAN source and Dolby volume synchronizer. Checked syntax of the affected init files.
- No new ROM was flashed. These changes have not been verified on device.

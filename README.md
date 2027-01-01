# Evolution X 12.5 for Samsung Galaxy S8 (`dreamlte`)

Project overview for the unofficial Evolution X 12.5 / Android 17 source trees of the Samsung Galaxy S8 (`SM-G950F`, Exynos 8895).

This repository is the index for a maintainer-application source drop. It is **not** a ROM download page and it does **not** publish proprietary Samsung firmware.

## Repositories

| Repository | Path in the Android tree | Purpose |
| --- | --- | --- |
| [android_device_samsung_dreamlte](https://github.com/Pizzakaufen/android_device_samsung_dreamlte) | `device/samsung/dreamlte` | Galaxy S8 product definition, overlays, device blob list |
| [android_device_samsung_universal8895-common](https://github.com/Pizzakaufen/android_device_samsung_universal8895-common) | `device/samsung/universal8895-common` | Shared Exynos 8895 BoardConfig, HALs, sepolicy, init |
| [android_vendor_samsung_dreamlte](https://github.com/Pizzakaufen/android_vendor_samsung_dreamlte) | `vendor/samsung/dreamlte` | dreamlte blob inventory and extraction helpers, **no blobs** |
| [android_vendor_samsung_universal8895-common](https://github.com/Pizzakaufen/android_vendor_samsung_universal8895-common) | `vendor/samsung/universal8895-common` | common blob inventory and extraction helpers, **no blobs** |
| [android_kernel_samsung_universal8895](https://github.com/Pizzakaufen/android_kernel_samsung_universal8895) | `kernel/samsung/universal8895` | Linux 4.4.302 kernel and dreamlte defconfig |

All five repositories use branch `main`.

## Additional sources

These are required for a complete checkout and are not re-hosted here:

- Evolution X manifest, branch `main`
- universal8895 `android_hardware_samsung` on `lineage-23.2`, checked out by the local manifest to `hardware/samsung-universal8895` so Evolution X `hardware/samsung` and `hardware/samsung/nfc` stay intact
- LineageOS `android_device_samsung_slsi_sepolicy`, branch `lineage-24.0`
- locally extracted proprietary blobs

## Local manifest

Copy [`manifests/dreamlte.xml`](manifests/dreamlte.xml) to `.repo/local_manifests/dreamlte.xml` in an Evolution X `main` tree, then run `repo sync`. After sync, merge the missing Exynos 8895 modules from `hardware/samsung-universal8895` into `hardware/samsung` without replacing `hardware/samsung/nfc`.

## Current development status

- Target: Evolution X 12.5, Android 17, lunch tag `cp2a`
- Device: Galaxy S8, `dreamlte`, SM-G950F
- Public upstream device/vendor trees were still on LineageOS 23.x; the kernel already had a `lineage-24.0` branch
- Product files have been adapted for an unofficial Evolution X build
- HIDL to AIDL conversion for Bluetooth audio and Health is **not** done
- Proprietary blobs are **not** published
- This source drop is **not** a claim of a stable daily-driver ROM
- Official Evolution X application rules still require a personally tested unofficial build before maintainership; that validation is outside this source-publication step

## License notes

- Device trees: original Apache-2.0 / LineageOS headers preserved
- Kernel: GPL-2.0
- Vendor blobs: proprietary, not redistributed

## Maintainer application note

Official Evolution X device repositories are created under the Evolution X devices organization after acceptance. Until then these trees are published on the applicant GitHub account so they can be reviewed.

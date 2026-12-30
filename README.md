<div align="center">
  <h1>S10_A17_OneUI9</h1>
  <p><strong>One UI 9 · Android 17 · Exynos Galaxy S10 Series</strong></p>
  <p>Maintained fork of <a href="https://github.com/yuefdev/YuROM-Ultra">YuROM Ultra</a> by yuefdev, adapted and maintained for SM-G973F (beyond1lte) by MiCR0.</p>
  <p><strong>This fork targets only the Galaxy S10 (SM-G973F / beyond1lte).</strong> S10e and S10+ are not targets of this fork - use upstream YuROM Ultra for those.</p>
  <p>
    <img src="https://img.shields.io/badge/One_UI-9-2563eb?style=for-the-badge" alt="One UI 9">
    <img src="https://img.shields.io/badge/Android-17-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 17">
    <a href="LICENSE"><img src="https://img.shields.io/badge/Licence-GPLv3-64748b?style=for-the-badge" alt="GNU GPL version 3"></a>
  </p>
  <p>
    <a href="https://github.com/skizilisik/S10_A17_OneUI9"><strong>GitHub Repository</strong></a>
    &nbsp;·&nbsp; <a href="MODS.md">Our modifications (MODS.md)</a>
    &nbsp;·&nbsp; <a href="RELEASE.md">Installation guide</a>
    &nbsp;·&nbsp; <a href="RELEASE_NOTES.md">Release notes</a>
    &nbsp;·&nbsp; <a href="kernel/exynos9820-r37/README.md">Kernel sources (GPLv2)</a>
  </p>
</div>

---

## Release Status (R13 / MiCR0 Ultra S8)

| Release | Brand | Identity (ro.build.display.id) | Version Code | Revision | GitHub Release |
|---------|-------|-------------------------------|--------------|----------|----------------|
| **S8 (R13)** | **MiCR0 Ultra** | `CP2A.260605.016.S942BXXU4ZZH6.R13.MiCR0.S8` | **37018** | **r13** | [S8 release](https://github.com/skizilisik/S10_A17_OneUI9/releases/tag/S8) |
| S7 (R12) | MiCR0 Ultra | `CP2A.260605.016.S942BXXU4ZZH6.R12.MiCR0.S7` | 37017 | r12 | [S7 release](https://github.com/skizilisik/S10_A17_OneUI9/releases/tag/S7) |
| S6 | YuROM Ultra | ...R12.MiCR0.S6 | 37016 | r12 | [S6 release](https://github.com/skizilisik/S10_A17_OneUI9/releases/tag/S6) |
| S5 | YuROM Ultra | ...R12.MiCR0.S5 | 37012 | r12 | [S5 release](https://github.com/skizilisik/S10_A17_OneUI9/releases/tag/S5) |

**R13 S8 (MiCR0 Ultra)** — completed on 2026-12-30. All identity, branding, settings, and OTA information belongs to the `skizilisik` account.

---

## Maintainer

- **Developer:** MiCR0
- **Email:** selcukk@live.com
- **GitHub:** [github.com/skizilisik](https://github.com/skizilisik)

This repository is a derivative work. Original YuROM Ultra by
[yuefdev](https://github.com/yuefdev), itself derived from ArtisanROM / UN1CA.
All upstream credits remain with their authors; see [`LICENSE`](LICENSE) (GPL-3.0).

For the complete list of changes we made on top of upstream (boot splash,
SmartCapture editor fix, Gallery T, KernelSU handling, PIF, installer bootloop
fix and more), read [`MODS.md`](MODS.md).

## R13 S8 (MiCR0 Ultra) — Changes Made

### Identity and Branding
- `ro.build.display.id=CP2A.260605.016.S942BXXU4ZZH6.R13.MiCR0.S8` (two build.prop files: `system/build.prop` + `system/product/etc/build.prop`)
- `ro.adb.secure=0`, `ro.debuggable=1`
- `ro.yurom.name=MiCR0 Ultra`, `ro.yurom.github=https://github.com/skizilisik`
- `ro.yurom.revision=r13`, `ro.yurom.release_id=v35-r37-r13`, `ro.yurom.version_code=37018`, `ro.yurom.build_date_utc=1798609200`
- `/system/etc/yurom-brand.json` updated with MiCR0 information (`name`, `github`, `version_code`, `release_id`, `build_date_utc`, `display_id`, `display_title`)

### System
- EROFS system image: `mkfs.erofs -z lz4hc,9 -b 4096 -C 16384 -U ce039c55-931d-442c-a73f-315ffcf63cd9`, fsck OK, size 6.045.093.888 B
- Original R13 UUID preserved

### Settings
- `/system/system_ext/overlay/S10SettingsSignature.apk` → MiCR0-signed overlay (sha `7eefa7cc4995549c431f9a461938ecec5b08d88f3c573a2cc6f4f1cd06f59a82`)
- `config.xml` keeps `com.artisanrom.s10.settings.signature enabled="true"`
- Canonical Samsung SecSettings preserved (sha `71b0132b65528da61669b9f837703f10e2632c9e7cec538342012570ed37dcbd`), no dex rebrand

### Updater
- `system/priv-app/YuROMUpdater/YuROMUpdater.apk` → MiCR0 Updater v1.1.0 (sha `53917079fb3e728064e534b97bf277aed262410b67f4d2f1ce8014259265733c`)
- Package `com.yurom.updater`, MiCR0 strings, R13 OTA URLs (`skizilisik/S10_A17_OneUI9`)

### Vendor
- R13 vendor + P1 codec-fix: non-secure `OMX.Exynos.avc.dec` block removed (lines 119–135) from `etc/media_codecs.xml`, software decoder used
- Vendor image sha `9350e32dee258699883d6b7cefed96e1eb862290023683b89e99ab5b3d48769d`, 1.153.433.600 B

### Root (KernelSU Next 3.4.2)
- Provided as separate Apply/Revert ZIP package (not bundled with the ROM)
- Apply: `MiCR0_Ultra_SM-G973F_r13_KernelSU-Next-3.4.2_Apply.zip`
- Revert: `MiCR0_Ultra_SM-G973F_r13_KernelSU-Next_Revert_CleanBoot.zip`
- Manager APK: `KernelSU-Next_Manager_3.4.2_33355.apk`

### OTA (Automatic Update)
- Repository: `skizilisik/S10_A17_OneUI9` (branch: `release/v35-r37`)
- Manifest: `yurom-ota-manifest.json`, S8 entry `full-multipart`, `format_data_required=true`, `ors_post_wipe_cache=true`
- Updater APK uses R13 OTA URLs: `raw.githubusercontent.com/skizilisik/S10_A17_OneUI9/HEAD/yurom-ota-manifest.json` and `github.com/skizilisik/S10_A17_OneUI9/releases/latest/download/yurom-ota-manifest.json`

## Supported Models

| Device | Model | Codename | Status |
|--------|-------|----------|--------|
| Galaxy S10e | **SM-G970F** | `beyond0lte` | Upstream builds; our fixes target S10 |
| Galaxy S10 | **SM-G973F** | `beyond1lte` | **Physically flashed and live-verified** (clean install, FBE v2, SELinux Enforcing) |
| Galaxy S10+ | **SM-G975F** | `beyond2lte` | Upstream builds; our fixes target S10 |

**Exynos 9820 variants only.** Snapdragon models, Korean N variants and the S10 5G are not supported.

## Downloads

Releases of this fork are published at:
[github.com/skizilisik/S10_A17_OneUI9/releases](https://github.com/skizilisik/S10_A17_OneUI9/releases)

R13 S8 release under tag `S8`:
[https://github.com/skizilisik/S10_A17_OneUI9/releases/tag/S8](https://github.com/skizilisik/S10_A17_OneUI9/releases/tag/S8)

The release contains 16 assets: 7 DATA zip files (DATA_1of7 … DATA_7of7), INSTALLER.zip, PACKAGE.json, SHA256SUMS.txt, INSTALLATION_EN.md, RELEASE_NOTES.md, yurom-ota-manifest.json, MiCR0 Updater v1.1.0.apk, KernelSU Apply/Revert ZIPs, and Manager APK.

Upstream releases (original YuROM Ultra) remain at:
[github.com/yuefdev/YuROM-Ultra/releases](https://github.com/yuefdev/YuROM-Ultra/releases).

Installation instructions: [`RELEASE.md`](RELEASE.md).

## Security & Attestation Notes

A custom ROM with an unlocked bootloader is not equivalent to certified stock firmware. Stock encryption (`FBE v2`), SELinux `Enforcing` and existing lock-screen / authentication protections remain enabled; no private keys, test ADB keys or lock-screen bypasses are bundled.

## What Is in This Repository

- `scripts/` — ROM assemblers (`micr0_repack_r13.py`, `build_r13_s8_system.sh` etc.), EROFS `lz4hc,9` packers and multipart TWRP packagers
- `packages/ArtisanControl/` & `packages/YuROMUpdater/` — full Java source for Settings → MiCR0 Ultra (`ArtisanControl`) and the in-ROM OTA updater (`com.yurom.updater`)
- `target/beyond1lte/oneui9/` — device-specific overlays (`S10UiR10Overlay`, cutout geometry), display profiles, init scripts, performance profiles and TWRP `update-binary` installers
- `kernel/exynos9820-r37/` — full diff, KernelSU-Next `3.4.2` hooks and shipping `.config` files
- `zip_rom/R13.MiCR0.S8/` — R13 S8 final output set (DATA zips + INSTALLER + metadata)

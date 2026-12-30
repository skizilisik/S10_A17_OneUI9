<div align="center">
  <h1>S10_A17_OneUI9</h1>
  <p><strong>One UI 9 · Android 17 · Exynos Galaxy S10 Series</strong></p>
  <p>Maintained fork of <a href="https://github.com/yuefdev/YuROM-Ultra">YuROM Ultra</a> by yuefdev, adapted and maintained for SM-G973F (beyond1lte) by MiCR0.</p>
  <p><strong>Bu fork yalnız Galaxy S10 (SM-G973F / beyond1lte) için geçerlidir.</strong> S10e ve S10+ bu forkun hedefi değildir - bu modeller için upstream YuROM Ultra'yı kullanın.</p>
  <p>
    <img src="https://img.shields.io/badge/One_UI-9-2563eb?style=for-the-badge" alt="One UI 9">
    <img src="https://img.shields.io/badge/Android-17-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 17">
    <a href="LICENSE"><img src="https://img.shields.io/badge/Licence-GPLv3-64748b?style=for-the-badge" alt="GNU GPL version 3"></a>
  </p>
  <p>
    <a href="https://github.com/skizilisik/S10_A17_OneUI9"><strong>GitHub Repository</strong></a>
    &nbsp;·&nbsp; <a href="MODS.md">Yaptığımız değişiklikler (MODS.md)</a>
    &nbsp;·&nbsp; <a href="RELEASE.md">Kurulum rehberi</a>
    &nbsp;·&nbsp; <a href="RELEASE_NOTES.md">Release notları</a>
    &nbsp;·&nbsp; <a href="kernel/exynos9820-r37/README.md">Kernel kaynakları (GPLv2)</a>
  </p>
</div>

---

## Sürüm Durumu (R13 / MiCR0 Ultra S8)

| Sürüm | Marka | Kimlik (ro.build.display.id) | Version Code | Revision | GitHub Release |
|-------|-------|------------------------------|--------------|----------|----------------|
| **S8 (R13)** | **MiCR0 Ultra** | `CP2A.260605.016.S942BXXU4ZZH6.R13.MiCR0.S8` | **37018** | **r13** | [S8 release](https://github.com/skizilisik/S10_A17_OneUI9/releases/tag/S8) |
| S7 (R12) | MiCR0 Ultra | `CP2A.260605.016.S942BXXU4ZZH6.R12.MiCR0.S7` | 37017 | r12 | [S7 release](https://github.com/skizilisik/S10_A17_OneUI9/releases/tag/S7) |
| S6 | YuROM Ultra | ...R12.MiCR0.S6 | 37016 | r12 | [S6 release](https://github.com/skizilisik/S10_A17_OneUI9/releases/tag/S6) |
| S5 | YuROM Ultra | ...R12.MiCR0.S5 | 37012 | r12 | [S5 release](https://github.com/skizilisik/S10_A17_OneUI9/releases/tag/S5) |

**R13 S8 (MiCR0 Ultra)** — 2026-12-30 tarihinde tamamlandı. Tüm kimlik, marka, ayarlar ve OTA bilgileri `skizilisik` hesabına ait.

---

## Maintainer

- **Developer:** MiCR0
- **Email:** selcukk@live.com
- **GitHub:** [github.com/skizilisik](https://github.com/skizilisik)

Bu depo bir türev çalışmadır. Orijinal YuROM Ultra [yuefdev](https://github.com/yuefdev)'den, kendi başına da ArtisanROM / UN1CA'dan türetilmiştir. Tüm upstream telif hakları yazarların ahline kalır; bkz. [`LICENSE`](LICENSE) (GPL-3.0).

Bizim yaptığımız tam değişiklik listesi için (boot splash, SmartCapture editör fix, Gallery T, KernelSU yönetimi, PIF, installer bootloop fix ve daha fazlası) [`MODS.md`](MODS.md)'ye bakın.

## R13 S8 (MiCR0 Ultra) — Yapılan Değişiklikler

### Kimlik ve Marka
- `ro.build.display.id=CP2A.260605.016.S942BXXU4ZZH6.R13.MiCR0.S8` (iki build.prop: `system/build.prop` + `system/product/etc/build.prop`)
- `ro.adb.secure=0`, `ro.debuggable=1`
- `ro.yurom.name=MiCR0 Ultra`, `ro.yurom.github=https://github.com/skizilisik`
- `ro.yurom.revision=r13`, `ro.yurom.release_id=v35-r37-r13`, `ro.yurom.version_code=37018`, `ro.yurom.build_date_utc=1798609200`
- `/system/etc/yurom-brand.json` MiCR0 bilgileriyle güncellendi (`name`, `github`, `version_code`, `release_id`, `build_date_utc`, `display_id`, `display_title`)

### Sistem
- EROFS sistem imajı: `mkfs.erofs -z lz4hc,9 -b 4096 -C 16384 -U ce039c55-931d-442c-a73f-315ffcf63cd9`, fsck OK, boyut 6.045.093.888 B
- Orijinal R13 UUID korundu

### Ayarlar
- `/system/system_ext/overlay/S10SettingsSignature.apk` → MiCR0 imzalı overlay (sha `7eefa7cc4995549c431f9a461938ecec5b08d88f3c573a2cc6f4f1cd06f59a82`)
- `config.xml` içinde `com.artisanrom.s10.settings.signature enabled="true"` korundu
- Kanonik Samsung SecSettings korundu (sha `71b0132b65528da61669b9f837703f10e2632c9e7cec538342012570ed37dcbd`), dex rebrand yok

### Updater
- `system/priv-app/YuROMUpdater/YuROMUpdater.apk` → MiCR0 Updater v1.1.0 (sha `53917079fb3e728064e534b97bf277aed262410b67f4d2f1ce8014259265733c`)
- Paket `com.yurom.updater`, MiCR0 metinleri, R13 OTA URL'leri (`skizilisik/S10_A17_OneUI9`)

### Vendor
- R13 vendor + P1 codec-fix: `etc/media_codecs.xml` içindeki non-secure `OMX.Exynos.avc.dec` bloğu (satırlar 119–135) çıkarıldı, yazılım çözucu kullanılıyor
- Vendor imaj sha `9350e32dee258699883d6b7cefed96e1eb862290023683b89e99ab5b3d48769d`, 1.153.433.600 B

### Root (KernelSU Next 3.4.2)
- Ayrı Apply/Revert ZIP paketi olarak sunulur (ROM ile birlikte değil)
- Apply: `MiCR0_Ultra_SM-G973F_r13_KernelSU-Next-3.4.2_Apply.zip`
- Revert: `MiCR0_Ultra_SM-G973F_r13_KernelSU-Next_Revert_CleanBoot.zip`
- Manager APK: `KernelSU-Next_Manager_3.4.2_33355.apk`

### OTA (Otomatik Güncelleme)
- Repo: `skizilisik/S10_A17_OneUI9` (branch: `release/v35-r37`)
- Manifest: `yurom-ota-manifest.json`, S8 girdisi `full-multipart`, `format_data_required=true`, `ors_post_wipe_cache=true`
- Updater APK R13 OTA URL'lerini kullanır: `raw.githubusercontent.com/skizilisik/S10_A17_OneUI9/HEAD/yurom-ota-manifest.json` ve `github.com/skizilisik/S10_A17_OneUI9/releases/latest/download/yurom-ota-manifest.json`

## Desteklenen Modeller

| Cihaz | Model | Kod Adı | Durum |
|-------|-------|---------|-------|
| Galaxy S10e | **SM-G970F** | `beyond0lte` | Upstream builds; bizim düzeltmeler S10'i hedefler |
| Galaxy S10 | **SM-G973F** | `beyond1lte` | **Fiziksel olarak flashlandı ve canlı doğrulandı** (temiz kurulum, FBE v2, SELinux Enforcing) |
| Galaxy S10+ | **SM-G975F** | `beyond2lte` | Upstream builds; bizim düzeltmeler S10'i hedefler |

**Yalnız Exynos 9820 varyantları.** Snapdragon modeller, Kore N varyantları ve S10 5G desteklenmez.

## İndirilenler

Bu forkun sürümleri şurada yayınlanmaktadır:
[github.com/skizilisik/S10_A17_OneUI9/releases](https://github.com/skizilisik/S10_A17_OneUI9/releases)

R13 S8 için S8 tag'li release:
[https://github.com/skizilisik/S10_A17_OneUI9/releases/tag/S8](https://github.com/skizilisik/S10_A17_OneUI9/releases/tag/S8)

Release'te 16 varlık mevcuttur: 7 DATA zip (DATA_1of7 … DATA_7of7), INSTALLER.zip, PACKAGE.json, SHA256SUMS.txt, INSTALLATION_EN.md, RELEASE_NOTES.md, yurom-ota-manifest.json, MiCR0 Updater v1.1.0.apk, KernelSU Apply/Revert ZIP'leri ve Manager APK.

Upstream sürümleri (orijinal YuROM Ultra) şurada devam etmektedir:
[github.com/yuefdev/YuROM-Ultra/releases](https://github.com/yuefdev/YuROM-Ultra/releases).

Kurulum talimatları: [`RELEASE.md`](RELEASE.md).

## Güvenlik ve Doğrulama Notları

Kilitli bootloader açılmış özel bir ROM, sertifikalı stock firmware'ye eş değildir. Stock şifreleme (`FBE v2`), SELinux `Enforcing` ve mevcut kilit ekranı / kimlik doğrulama korumaları etkin kalır; hiçbir özel anahtar, test ADB anahtarı veya kilit ekranı atlama yöntemi paketlenmez.

## Bu Depoda Nel Var

- `scripts/` - ROM montajı (`micr0_repack_r13.py`, `build_r13_s8_system.sh` vb.), EROFS `lz4hc,9` paketleyicileri ve multipart TWRP paketleyicileri
- `packages/ArtisanControl/` & `packages/YuROMUpdater/` - tam Java kodu (Settings → MiCR0 Ultra `ArtisanControl` ve iç-ROM OTA güncelleyici `com.yurom.updater`)
- `target/beyond1lte/oneui9/` - cihaza özgü overlay'ler, ekran profilleri, init komut dosyaları, performans profilleri ve TWRP `update-binary` kurucuları
- `kernel/exynos9820-r37/` - tam diff, KernelSU-Next `3.4.2` kancaları ve shipping `.config` dosyaları
- `zip_rom/R13.MiCR0.S8/` - R13 S8 nihai çıkış seti (DATA zip'leri + INSTALLER + meta veriler)

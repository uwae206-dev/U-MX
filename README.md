# U-MX — Offline Audio Cockpit

Pemutar musik lokal **100% offline** dengan kokpit asli + layar pengaturan penuh untuk HP, 10-band EQ, reverb, echo, karaoke, Auto-Rapi, visualizer, meter **ITU-R BS.1770-4 LUFS + True Peak**, dan mesin DSP C/NDK + Kotlin.

Dibuat oleh **uwae206** — https://github.com/uwae206-dev/U-MX · Lisensi **MIT** · © 2026.
Special thanks to **[perchance.org](https://perchance.org)** — https://perchance.org/u-mx

## Isi 3 file ini
- **`U-MX-source.zip`** — seluruh sumber proyek (45 file): versi web (`index.html`, `main.pjs`, `src/`), aplikasi Android native C + Kotlin/Media3 (`app/` termasuk `app/src/main/assets/index.html` kokpit asli, `gradlew`, `build.gradle.kts`), `README.md`, `LICENSE`, `CORRECTIONS.md`, dan uji C.
- **`README.md`** — petunjuk ini.
- **`.github/workflows/android-build.yml`** — workflow GitHub Actions yang **mengekstrak zip dulu**, lalu menjalankan uji C dan build APK otomatis.

## Cara pakai
1. Unggah ketiga file ini ke https://github.com/uwae206-dev/U-MX (termasuk folder `.github/`).
2. Setiap push ke `main` menjalankan workflow: ekstrak `U-MX-source.zip` → uji C DSP → build Gradle/NDK → unggah artifact **`U-MX-Debug-APK`** (tab **Actions**).
3. Untuk build lokal: ekstrak `U-MX-source.zip`, lalu `sh ./run-c-tests.sh` dan `sh ./gradlew assembleDebug` (butuh Android SDK + NDK 26.3.11579264).
4. Versi web: buka `index.html` di browser atau kunjungi https://perchance.org/u-mx

Tidak ada izin internet; pemrosesan audio seluruhnya lokal di perangkat.

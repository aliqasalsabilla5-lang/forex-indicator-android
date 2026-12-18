# forex-indicator — aplikasi Android

Aplikasi Android untuk https://app.forexindicator.app, berbentuk **Trusted Web Activity (TWA)**: situs dibuka layar penuh lewat Chrome di HP, memakai library [android-browser-helper](https://github.com/GoogleChrome/android-browser-helper).

Yang sudah termasuk:

- notifikasi web push (alert harga, robot, order) tampil atas nama aplikasi, dengan izin notifikasi Android 13+
- tautan `app.forexindicator.app` dan `forexindicator.app` langsung terbuka di aplikasi

| | |
|---|---|
| Package (applicationId) | `net.forexindicator.app`, **jangan diganti**: sama dengan APK lama |
| Versi | `versionName` 1.3.0, `versionCode` 4 (di `app/build.gradle`) |
| minSdk / targetSdk | 24 / 36 |
| Build | Gradle 8.11.1 (wrapper), Android Gradle Plugin 8.9.1, **JDK 17 atau 21** |

## Build

Buka folder ini di Android Studio, atau lewat command line:

```bash
chmod +x gradlew            # sekali saja di macOS/Linux (izin eksekusi tidak tersimpan di repo)
./gradlew bundleRelease     # AAB untuk Google Play → app/build/outputs/bundle/release/
./gradlew assembleRelease   # APK → app/build/outputs/apk/release/
```

Tanda tangani dengan **Build › Generate Signed App Bundle / APK** di Android Studio.

## Kunci tanda tangan (penting)

- **Update aplikasi yang sudah ada:** pakai keystore yang sama dengan APK lama (v1.2.0). Kalau beda, HP pengguna menolak update.
- **Aplikasi baru di Play Console:** aktifkan Play App Signing.

Jangan pernah commit file keystore ke repo ini (`.gitignore` sudah memblokir `*.jks` dan `*.keystore`).

## Kirimkan ke pemilik aplikasi: SHA-256

Supaya aplikasi terbuka layar penuh **tanpa bilah alamat Chrome**, situs harus mengenali sidik jari kunci aplikasi.

1. Ambil **SHA-256 certificate fingerprint** dari kunci yang dipakai di HP pengguna:
   - Kalau memakai Play App Signing: Play Console › Test and release › **App integrity** › App signing key certificate.
   - Kalau tidak: dari keystore Anda dengan `keytool -list -v -keystore <file>.jks`.
2. Kirimkan ke pemilik aplikasi. Pemilik akan mengisinya di **Admin › Pengaturan › Aplikasi HP & desktop › SHA-256 fingerprint APK**. Kalau ada lebih dari satu kunci (misalnya kunci upload dan kunci Play), pisahkan dengan koma.

Server lalu menyajikannya otomatis di `https://app.forexindicator.app/.well-known/assetlinks.json`.

## Struktur

```
app/build.gradle                        versi, package, dependency
app/src/main/AndroidManifest.xml        URL awal, warna, splash, tautan, notifikasi
app/src/main/java/.../LauncherActivity  pembuka TWA (nama kelas sama dengan APK lama)
app/src/main/java/.../DelegationService notifikasi web push atas nama aplikasi
app/src/main/res/                       ikon, splash, teks
```

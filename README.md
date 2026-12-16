# AJBku Android (TWA)

Pembungkus Android (Trusted Web Activity, dibuat dengan Bubblewrap) untuk https://ajbku.id.
Package: `id.ajbku.app` · host: `ajbku.id` · minSdk 24 · targetSdk 36.

## Kenapa perubahan web tidak butuh AAB baru?

Aplikasi ini hanya membuka https://ajbku.id. Semua perubahan di sisi web (repo `ajbku-ui`) langsung
sampai ke pengguna tanpa rilis baru di Play Store.

AAB baru **hanya** dibutuhkan bila pembungkusnya berubah: ikon, `twa-manifest.json`, `versionCode`,
`targetSdk`, atau dependensi Android. Jadi rilis dilakukan **sesuai kebutuhan**, bukan tiap perubahan web.

## Versi

- `versionCode` / `versionName` dibaca dari properti Gradle `-PversionCode` / `-PversionName`.
  Jika tidak diberikan, dipakai `appVersionCode` / `appVersionName` di `twa-manifest.json`.
- Versi 1 (`1.0.0`) adalah AAB yang diunggah pemilik secara manual.
- Versi 2 (`1.0.1`, `versionCode` 2) membawa set ikon AJBku yang baru.
- Versi 3 (`1.0.2`, `versionCode` 3) menghapus izin lokasi presisi (`ACCESS_FINE_LOCATION`); hanya `ACCESS_COARSE_LOCATION` yang tersisa. Baris `tools:node="remove"` di `AndroidManifest.xml` ikut hilang bila `bubblewrap update` dijalankan, jadi pasang lagi.
- `versionCode` harus selalu naik pada setiap unggahan ke Play Console.

## Cara rilis

Rilis memakai workflow **Build signed AAB** (`.github/workflows/build-aab.yml`). Pilih salah satu:

**A. Lewat tag**

```bash
git tag v1.0.1 && git push origin v1.0.1
```

`versionName` = tag tanpa `v` (`1.0.1`), `versionCode` = `run_number + 1`.

**B. Run workflow manual**

GitHub > Actions > *Build signed AAB* > *Run workflow*. Isi `version_name` (wajib) dan
`version_code` (opsional, minimal 2; kosong = `run_number + 1`).

Hasil: artifact `ajbku-<versionName>-<versionCode>.aab` (disimpan 30 hari). Workflow memverifikasi
tanda tangan (`jarsigner -verify`) dan sidik jari SHA-256 upload key; jika tidak cocok, build gagal.

Upload key SHA-256 yang diharapkan:

```
21:0E:20:AD:4E:A1:9C:93:22:73:84:0F:86:FE:48:D6:8A:58:0A:C8:A1:F5:03:DC:51:FE:44:70:34:83:3B:DF
```

Workflow **Android CI** (`android-ci.yml`) berjalan pada PR dan push ke `main`: validasi Gradle wrapper
dan `bundleRelease` tanpa secret (hasil tidak ditandatangani).

## Setup secret (sekali saja)

Jalankan dari Git Bash di folder repo ini. Nilai tidak ditampilkan.
Buat dulu environment `android-release` di GitHub (Settings > Environments); pemilik boleh menambahkan *required reviewer*.

```bash
base64 -w0 ../keys/ajbku-upload.keystore | gh secret set ANDROID_KEYSTORE_BASE64 --env android-release
gh secret set ANDROID_KEYSTORE_PASSWORD --env android-release   # akan diminta mengetik
gh secret set ANDROID_KEY_ALIAS --env android-release           # ajbku-upload
gh secret set ANDROID_KEY_PASSWORD --env android-release        # akan diminta mengetik
```

Jangan pernah commit keystore atau password. Simpan cadangan keystore di tempat aman.

## Unggah manual ke Play Console

1. Unduh artifact `.aab` dari halaman run workflow (atau pakai AAB versi 1 untuk unggahan pertama).
2. Play Console > aplikasi AJBku > **Testing > Internal testing** > **Create new release**.
3. Unggah file `.aab`, isi catatan rilis, simpan, lalu **Review release** dan **Start rollout**.
4. Setelah diuji, promosikan ke Production.

## Penting setelah unggahan pertama (assetlinks)

Dengan Play App Signing, Google menandatangani ulang aplikasi dengan kunci yang berbeda dari upload key.
Setelah unggahan pertama, salin **SHA-256 App signing key certificate** dari
Play Console > Setup > **App signing**, lalu tambahkan ke
`ajbku-ui/public/.well-known/assetlinks.json` (package `id.ajbku.app`) dan deploy.
Tanpa itu, aplikasi akan tampil dengan bilah alamat browser (verifikasi Digital Asset Links gagal).
Menambahkan SHA-256 upload key juga berguna untuk build lokal/sideload.

## Build lokal

```bash
./gradlew assembleDebug
./gradlew bundleRelease -PversionCode=2 -PversionName=1.0.1   # tanpa env penanda tangan => tidak ditandatangani
```

Penandatanganan Gradle hanya aktif bila **keempat** env var berikut terisi:
`ANDROID_KEYSTORE_PATH`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`.
Alur Bubblewrap lokal (tanda tangan di luar Gradle) tetap berjalan.

## Peringatan: `bubblewrap update`

`bubblewrap update` **meng-*generate* ulang** `app/build.gradle` dan menghapus dua perubahan kustom
(ada blok komentar `CUSTOM CHANGES` di file itu). Perintah ini juga **menimpa ikon** di
`app/src/main/res/` serta atribut `android:roundIcon` di `AndroidManifest.xml`. Setelah menjalankannya,
terapkan ulang semuanya:

1. `versionCode` / `versionName` dari `-P` atau `twa-manifest.json`.
2. `signingConfig` release berbasis env var di atas.
3. Ikon: salin ulang `android/res/` dan `store_icon.png` dari set ikon AJBku, lalu pasang kembali
   `android:roundIcon="@mipmap/ic_launcher_round"` pada `<application>`.

Periksa juga `twa-manifest.json` (versi harus tetap konsisten) dan jalankan
`./gradlew bundleRelease -PversionCode=2 -PversionName=1.0.1` untuk memastikan build berhasil.

## Opsi masa depan (belum diimplementasikan)

Unggah otomatis ke jalur *internal testing* memakai service account Google Play yang diberi akses oleh
pemilik Play Console. Saat ini unggahan sengaja dibuat manual.

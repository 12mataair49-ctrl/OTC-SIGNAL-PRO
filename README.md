# OTC SIGNAL PRO — All OTC Markets (Android source project)

Project Android native, versi 1.1, dengan tema hitam-emas dan 16 pilihan market:
Bitcoin, Ethereum, Solana, Ripple, Dogecoin, Litecoin, Bitcoin Cash, EUR/USD, GBP/USD, USD/JPY, AUD/USD, USD/CAD, USD/CHF, NZD/USD, Gold, Silver (semuanya berlabel OTC).

## Build APK
1. Ekstrak ZIP.
2. Buka folder project melalui Android Studio.
3. Tunggu Gradle Sync dan instal SDK yang diminta.
4. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK debug ada di `app/build/outputs/apk/debug/app-debug.apk`.

## Batasan
Market yang tersedia di aplikasi Olymptrade dapat berbeda menurut akun/negara/waktu. Cocokkan daftar dengan aplikasi Olymptrade. Prototipe ini menerima input indikator secara manual; tidak terhubung ke data harga/chart OTC langsung dan tidak mengeksekusi transaksi. Hasil aturan tidak mewakili probabilitas WIN atau akurasi yang sudah diuji.

## Aturan awal
BUY: EMA20 > EMA50, RSI 52–68, MACD histogram positif, candle bullish.
SELL: EMA20 < EMA50, RSI 32–48, MACD histogram negatif, candle bearish.
Sideways/volatilitas tinggi: WAIT.

## Build APK hanya dengan HP Android (cloud build)
Project ini menyertakan GitHub Actions workflow `.github/workflows/build-apk.yml`.
1. Buat repository GitHub baru (Public atau Private).
2. Upload isi folder project ke repository, termasuk folder `.github/workflows`.
3. Buka tab Actions pada repository.
4. Pilih workflow `Build OTC SIGNAL PRO APK`.
5. Tekan `Run workflow` dan tunggu selesai.
6. Buka run yang selesai, bagian Artifacts, unduh `OTC-SIGNAL-PRO-debug-APK`.
7. Ekstrak ZIP artifact di HP dan ketuk `app-debug.apk` untuk memasang.
Jika GitHub meminta izin instalasi aplikasi dari sumber ini, aktifkan hanya untuk browser/File Manager yang Anda gunakan, lalu instal. Setelah selesai, matikan kembali izin tersebut.

# Tagihan WiFi Android — versi 2

## Fitur
- Simpan data pelanggan secara lokal (SQLite)
- Nama, tanggal jatuh tempo, nominal tagihan
- Edit data dan update tanggal jatuh tempo
- Status pembayaran: lunas / belum lunas
- Ringkasan jumlah pelanggan, pelanggan belum lunas, tunggakan, serta total tagihan belum lunas
- Filter semua pelanggan, belum lunas/tunggakan, atau sudah lunas
- Pencarian pelanggan
- Tombol WhatsApp membuka WhatsApp/Web dengan pesan pengingat tagihan yang sudah terisi; pengguna tinggal memilih kontak dan mengirim
- Hapus data pelanggan

## Build APK
1. Ekstrak ZIP lalu buka folder project di Android Studio.
2. Gunakan JDK 17 dan Android SDK 35; tunggu Gradle Sync selesai.
3. Pilih Build > Build APK(s).
4. APK debug akan berada di `app/build/outputs/apk/debug/app-debug.apk`.
5. Instal ke ponsel Android. Data tersimpan lokal pada perangkat, tidak disinkronkan ke cloud.

Database versi 1 akan otomatis ditingkatkan dengan kolom status lunas tanpa menghapus data pelanggan lama.

## Build APK via GitHub Actions (tanpa Android Studio lokal)
Project menyertakan workflow `.github/workflows/build-apk.yml`.
1. Upload project ini ke repository GitHub (branch `main`).
2. Buka tab **Actions** pada repository dan jalankan workflow **Build Tagihan WiFi APK** jika tidak otomatis berjalan.
3. Tunggu sampai workflow selesai sukses.
4. Buka run workflow tersebut dan unduh artifact **TagihanWiFi-debug-apk**. Di dalam ZIP artifact terdapat `app-debug.apk` untuk instalasi.

JQH Android - Prototipe 1.0

Isi:
- Proyek Android Studio sederhana (Java + WebView)
- Tampilan dashboard dan menu JQH
- Form demo untuk anggota, data masjid, kritik/saran, dan laporan

PENTING:
Ini belum merupakan aplikasi produksi. Login sungguhan, database online, sinkronisasi antaranggota, pembatasan hak akses, audit log, dan keamanan data belum diimplementasikan.
Jangan masukkan data pribadi/nomor telepon asli ke prototipe ini.

Cara membuat APK:
1. Instal Android Studio pada komputer.
2. Pilih Open, lalu buka folder proyek hasil ekstrak zip ini.
3. Tunggu Gradle Sync selesai (perlu internet untuk mengunduh Android Gradle Plugin).
4. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK debug biasanya muncul di app/build/outputs/apk/debug/app-debug.apk.

Sebelum digunakan sungguhan:
- Siapkan backend/database online.
- Terapkan autentikasi aman dan kontrol akses sesuai keputusan JQH.
- Lindungi data anggota, nomor HP, alamat, dan laporan.

Cara membuat APK lewat GitHub Actions (tanpa Android Studio):
1. Buat repository GitHub (disarankan private), lalu upload seluruh isi folder proyek ini, termasuk folder .github.
2. Buka tab Actions, pilih workflow "Build APK", lalu klik Run workflow. Build juga jalan otomatis setiap push ke branch main/master.
3. Setelah selesai, unduh APK dari bagian Artifacts (JQH-apk) di halaman run.
4. Tanpa Secrets, hasilnya APK debug. Untuk APK release yang ditandatangani, isi Secrets repository: KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_ALIAS, KEY_PASSWORD.


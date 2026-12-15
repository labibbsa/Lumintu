# My Finance — aplikasi keuangan pribadi

## Isi
- `index.html`: aplikasi dan source code utama.
- `manifest.webmanifest`: metadata instalasi PWA.
- `sw.js`: service worker untuk cache/offline setelah pertama kali dibuka melalui HTTPS.
- Database: IndexedDB di browser, dibuat otomatis saat aplikasi pertama kali dibuka.

## Menjalankan
Buka `index.html` di browser untuk mencoba aplikasi. Untuk instalasi PWA di iPhone, file perlu disajikan melalui HTTPS:
1. Unggah folder ini ke hosting statis yang mendukung HTTPS (misalnya GitHub Pages atau Cloudflare Pages).
2. Buka URL situs menggunakan Safari di iPhone.
3. Tekan Share > Add to Home Screen.

Tidak ada backend, akun, atau biaya lisensi aplikasi. Hosting/domain opsional dapat memiliki biaya tersendiri.

## Backup
Di menu Data > Ekspor backup untuk mengunduh JSON. Simpan di iCloud Drive, Files, atau media lain yang aman. Untuk pemulihan, gunakan Impor backup. Impor mengganti seluruh data lokal yang ada.

## Catatan penting
- Data hanya berada di penyimpanan browser pada perangkat ini. Tidak ada sinkronisasi antarperangkat.
- Jangan hapus data situs Safari sebelum backup.
- Versi awal ini adalah pencatatan manual. Belum terhubung ke rekening bank, broker, harga pasar, atau layanan keuangan.
- Nilai kekayaan bersih dihitung dari nilai aset + piutang - utang. Pastikan aset kas/rekening dicatat di modul Aset agar tercermin dalam total aset.

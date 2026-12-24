# Berkah Audio — GitHub Pages

Paket produksi statis untuk GitHub Pages. Paket ini berisi halaman pengarah, aplikasi, modul pendukung, aset logo, ikon PWA, dan pemberitahuan lisensi pihak ketiga.

## Cara memasang
1. Unduh dan ekstrak ZIP.
2. Buka folder `BERKAH-AUDIO-GITHUB` hasil ekstraksi.
3. Unggah **isi folder ini** ke root repository GitHub (bukan folder pembungkus ZIP).
4. Pastikan `index.html` berada sejajar dengan folder `berkah-audio`.
5. Di GitHub, buka **Settings → Pages**, pilih branch yang digunakan dan folder `/ (root)`, lalu simpan.
6. Buka alamat GitHub Pages repository. `index.html` akan mengarahkan ke aplikasi Berkah Audio.

## Isi paket
- `index.html`: pengarah dari root repository ke aplikasi.
- `berkah-audio/`: aplikasi utama, modul pendukung, CSS, logo, ikon PWA, manifest, dan `sw.js` untuk cache dasar app shell.
- `music-nm/`: pengarah kompatibilitas untuk bookmark URL lama; tidak berisi aplikasi lama.
- `THIRD-PARTY-NOTICES.txt`: pemberitahuan lisensi komponen pihak ketiga.

## Catatan tentang identitas lama
Nama yang tampil kepada pengguna, judul browser, ikon aplikasi, banner instalasi, serta laporan bukti produksi sudah diganti menjadi **Berkah Audio**. Beberapa identifier internal `MUSIC_NM` dan namespace penyimpanan browser tetap dipertahankan agar data/pengaturan pengguna lama tidak terputus. Identifier tersebut bukan nama yang ditampilkan pada antarmuka. Folder `music-nm/` hanya berisi pengalihan ke lokasi aplikasi baru supaya bookmark lama tetap berfungsi.

## Catatan penting tentang API Key
GitHub Pages hanya menyajikan file statis; ia tidak menyediakan server rahasia untuk menyimpan API Key. Key yang dimasukkan pada Pengaturan aplikasi disimpan di penyimpanan lokal browser (`localStorage`) dan dikirim dari browser ke layanan API. Jangan menaruh API Key pribadi di file JavaScript, HTML, konfigurasi publik, atau commit repository publik. Menyembunyikan klik kanan/F12 hanya penghalang ringan, bukan perlindungan API Key. Untuk memakai satu set key milik pemilik aplikasi secara aman bagi semua pengunjung, diperlukan backend/proxy dengan autentikasi dan pembatasan penggunaan.

## Catatan fitur
Service worker menyimpan halaman dan aset aplikasi agar kerangka aplikasi dapat dibuka kembali saat offline. Pembuatan lagu, Cover, upload, dan pengambilan hasil audio tetap memerlukan koneksi internet dan layanan API pihak ketiga. File ini bukan paket server/backend.


## Perbaikan Cover vokal
- Audio sumber dipakai sebagai acuan melodi, urutan nada, ritme, dan phrasing; karakter/timbre vokal mengikuti prompt Style utama.
- Bobot audio Cover default 0,72 dan dibatasi maksimum 0,75.
- Bundle utama tetap memakai nama file V11 untuk kompatibilitas hosting; cache service worker diperbarui.

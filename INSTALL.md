# Panduan pemasangan HOOT 0.5.4

HOOT menampilkan pil interaktif di tepi atas desktop Windows. Panduan ini menggunakan installer resmi HOOT untuk satu akun Windows.

**Sistem yang didukung** · Windows 10 x64 build 19041 atau lebih baru dan Windows 11 x64. Untuk memeriksa PC, buka **Settings → System → About** dan lihat **System type** serta **OS build**.

## Sebelum mulai

- Unduh dari [rilis resmi HOOT 0.5.4](https://github.com/muhammadnurhidayat711/HOOT/releases/tag/v0.5.4). Jika mengunduh ZIP, klik kanan arsip dan pilih **Extract All**. Buka folder hasil ekstraksi sebelum menjalankan EXE.
- Jika HOOT atau BOO sudah aktif, simpan dulu isi Pocket yang diperlukan dan selesaikan timer. Klik kanan pil atau ikon di dekat jam lalu pilih **Quit HOOT** atau **Keluar dari HOOT**.
- Installer versi 0.5.4 belum ditandatangani dengan sertifikat penerbit Windows (Authenticode). Jika Windows memblokir berkas atau antivirus menampilkan deteksi, hentikan pemasangan dan periksa sumber unduhan. Biarkan perlindungan Windows tetap aktif.

## Memeriksa unduhan

Buka PowerShell di folder unduhan. Ganti nama berkas sesuai pilihanmu.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\HOOT-Setup.exe
```

Cocokkan seluruh kolom **Hash** dengan baris untuk nama berkas yang sama di [SHA256SUMS.txt](https://github.com/muhammadnurhidayat711/HOOT/releases/download/v0.5.4/SHA256SUMS.txt). Huruf besar dan kecil dianggap sama. Jika nilainya berbeda, jangan jalankan berkas. Hash membantu memeriksa kesamaan isi berkas. Status tanda tangan penerbit tetap terpisah.

## Setup

1. Buka **HOOT-Setup.exe**. Pemasangan berlaku untuk akun Windows yang sedang digunakan.
2. Pertahankan centang **Start HOOT when I sign in to Windows** jika ingin HOOT berjalan saat masuk Windows. Hapus centang jika ingin membukanya sendiri.
3. Klik **Install**, tunggu hingga selesai, lalu pilih **Launch HOOT** dan klik **Finish**.
4. Untuk membukanya lagi, cari **HOOT** di menu Start. Lokasi pemasangan standar adalah `%LOCALAPPDATA%\Programs\HOOT`.

## Penggunaan pertama

- Pil muncul di tepi atas layar. Jika belum terlihat, cari ikon HOOT di dekat jam, termasuk di balik panah ikon tersembunyi. Klik sekali untuk menampilkan pil.
- Klik kanan pil untuk membuka pengaturan. Pilih **Language → Bahasa Indonesia** untuk mengganti bahasa.
- Periksa pengaturan Clipboard, notifikasi, dan fitur lain yang menggunakan data pribadi. Berikan izin Windows hanya untuk fitur yang ingin kamu gunakan. Baca [kebijakan privasi](PRIVACY.md).
- Untuk menghubungi pengembang, gunakan [formulir masukan HOOT](https://hoot-web-woad.vercel.app/#masukan). Jangan sertakan kata sandi, isi Clipboard, atau pesan pribadi.

## Pembaruan dan perpindahan dari BOO

Buka **Settings → General → Software update → Check now**. Saat versi yang lebih tinggi tersedia, simpan pekerjaan sebelum memilih **Install and restart HOOT**. Berkas `HOOT.update` dipakai aplikasi untuk memverifikasi pembaruan dan tidak perlu dibuka sendiri.

### Jika memakai HOOT atau BOO 0.5.3

1. Simpan isi Pocket, selesaikan sesi dan pilihan Pomodoro, lalu tutup aplikasi sebelum menjalankan Setup. Isi sesi sementara dapat hilang saat memulai ulang.
2. Jika perlu, cadangkan folder data lokal sebelum memperbarui. Pertahankan folder lama sampai semua catatan dan pengaturan sudah diperiksa.
3. Jika versi lama tidak menemukan pembaruan, unduhan terputus, atau HOOT gagal dibuka setelah pembaruan, jalankan kembali **HOOT-Setup.exe** dari rilis resmi yang checksum-nya sudah kamu periksa. Jangan hapus folder data. Jika masih gagal, simpan cadangan dan hubungi pengembang.
4. Setelah berpindah dari BOO, pastikan hanya satu entri mulai otomatis yang aktif. Periksa kembali pilihan startup jika sebelumnya memakai salinan di folder lain.

## Mencoba fitur baru

Buka **More → Water reminder → Set schedule** atau **Lainnya → Pengingat Minum → Atur jadwal**. Pilih hari, ketuk jam dan ketik waktu seperti `07:16`. Pilih interval 5–720 menit dan durasi tunda 1–60 menit yang lebih pendek dari interval. Periksa waktu berikutnya dan pilih **Simpan jadwal**. Atur **Target harian** dan ukuran porsi sesuai pilihanmu. Jadwal boleh melewati tengah malam. Progres minum direset saat tanggal lokal berganti.

Buka **Kesehatan PC** untuk melihat beban prosesor, memori dan penyimpanan. Ketersediaan kondisi drive bergantung pada informasi yang diberikan Windows dan perangkat.

## Menghapus aplikasi

Tutup HOOT lalu cari HOOT di **Settings → Apps → Installed apps** atau **Apps & features** dan pilih **Uninstall**.

Data dan pengaturan disimpan terpisah di `%LOCALAPPDATA%\HOOT`. Simpan cadangan jika diperlukan dan jangan unggah folder data ini ke GitHub.

© 2026 Muhammad Nurhidayat. HOOT gratis untuk penggunaan pribadi dan bisnis internal sesuai lisensi. Lisensi HOOT dan pemberitahuan komponen pihak ketiga tersedia dalam paket lengkap.

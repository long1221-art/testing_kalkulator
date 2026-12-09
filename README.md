# BlackBox Tester – Kalkulator Android

Sistem web untuk pengujian fungsional aplikasi kalkulator Android dengan metode **black box testing** (Equivalence Partitioning, Boundary Value Analysis, Decision Table).

## Fitur
- Daftar akun dan login dengan email (kata sandi di-hash SHA-256 dengan salt), dashboard statistik dan grafik
- Kelola kasus uji: tambah, ubah, hapus, cari, filter, impor CSV
- Generator kasus uji otomatis (EP dan BVA)
- Eksekusi pengujian: hasil aktual, status otomatis, catatan, bukti screenshot
- Simulator kalkulator sebagai pembanding
- Laporan: unduh CSV, cetak atau simpan PDF
- Riwayat aktivitas, tema terang dan gelap

## Struktur
```
index.html
css/style.css
js/app.js
```

## Menjalankan
Buka `index.html` di browser. Tidak perlu server atau instalasi.

## Publikasi di GitHub Pages
1. Buat repositori baru di GitHub, lalu unggah seluruh isi folder ini (index.html harus berada di akar repositori).
2. Buka **Settings > Pages**.
3. Pada **Source**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu beberapa menit, situs tersedia di `https://<username>.github.io/<nama-repositori>/`.

## Catatan
- Data tersimpan di localStorage browser masing-masing pengguna (tanpa server).
- Akun dan data pengujian disimpan di localStorage browser, terpisah per email. Akun tidak berpindah antar perangkat atau browser. Untuk akun bersama antar penguji diperlukan backend (misalnya Supabase atau Firebase).
- Format impor CSV: `fitur, teknik, skenario, masukan, diharapkan` (teknik: EP, BVA, atau Decision Table).

# Tutorial Textdraw Editor

Panduan langkah demi langkah untuk pemula.

## 1. Pertama kali membuka aplikasi

1. Buka aplikasi. Intro dan loading screen tampil sebentar.
2. Jika texture belum ada, muncul jendela **Download Texture**.
   - Tekan **Download**.
   - Tunggu progres sampai penuh. Tombol berubah menjadi **Selesai**.
   - Tekan **Selesai**.
3. Texture tersimpan di `/sdcard/TextdrawTextures/TEXTURE_TE/`.
   Kamu tidak perlu mengekstrak apa pun.

Jika memilih **Nanti Saja**, jendela tertutup dan texture bisa diunduh lagi
nanti.

## 2. Mengenal tampilan

- **Kolom kiri**: tombol menambah dan mengelola elemen (+ Teks, + Texture,
  + Gambar, Layer, Salin, Kunci, Hapus).
- **Tengah**: kanvas dengan latar GTA SA dan grid.
- **Kolom kanan**: Undo, Redo, Tampilan, Panel, Menu, dan Export.
- **Panel properti**: pengaturan elemen yang dipilih.

## 3. Membuat teks

1. Tekan **+ Teks**, ketik isinya, lalu konfirmasi.
2. Geser teks ke posisi yang diinginkan.
3. Atur font, ukuran huruf, warna, outline, bayangan, dan rata teks di panel
   properti.

## 4. Memakai texture (sprite)

1. Tekan **+ Texture** untuk membuka daftar.
2. Cari lewat kolom pencarian atau pilih kategori TXD.
3. Ketuk untuk memakai. Tahan untuk menjadikan favorit.
4. Tarik titik kuning di pojok untuk mengubah ukuran.
5. Warna (tint) diatur di panel properti.

Sprite polos seperti `LD_SPAC:white` dan `LD_BUM:blkdot` ditampilkan sebagai
kotak berwarna, cocok untuk box dan panel.

## 5. Mengatur layer

Tekan **Layer** untuk melihat daftar. Di sana kamu bisa menaikkan atau
menurunkan urutan, mengganti nama, dan memilih elemen yang tertutup elemen
lain.

## 6. Foto menjadi pixel

Lihat bagian "Foto Menjadi Pixel" di [README](../README.md).

## 7. Export

1. Tekan **Export**.
2. Isi nama proyek (atau biarkan nama otomatis).
3. Pilih mode:
   - **Global**: memakai TextDraw biasa, tampil untuk banyak pemain.
   - **Player**: memakai PlayerTextDraw, dibuat per pemain.
4. Tekan **Export**. Aplikasi menampilkan lokasi file.
5. File ada di `/sdcard/TE/<nama proyek>/`:
   - `<nama proyek>.txt` berisi textdraw 
   - `Credits.txt`

Nama proyek yang sudah dipakai tidak akan ditimpa. Aplikasi menambahkan angka
di belakangnya.

## 8. Memakai kode di server

1. Buka file `.txt` hasil export.
2. Salin kode pembuatan textdraw ke gamemode atau filterscript.
3. Tampilkan dengan `TextDrawShowForPlayer` (mode Global) atau
   `PlayerTextDrawShow` (mode Player).
4. Jangan lupa menghancurkan textdraw saat tidak dipakai
   (`TextDrawDestroy` / `PlayerTextDrawDestroy`).

## 9. Import textdraw yang sudah ada

Lewat **Menu**, pilih import, lalu pilih file kode textdraw. Aplikasi membaca
perintah seperti `TextDrawCreate`, `TextDrawFont`, `TextDrawColour`, dan
`TextDrawTextSize`.

## 10. Tips

- Simpan proyek penting dengan Export sebelum menghapus data aplikasi.
- Gunakan **Kunci** pada elemen latar supaya tidak tergeser tidak sengaja.
- Jangan membuat textdraw terlalu banyak. Semakin banyak textdraw, semakin
  berat untuk pemain

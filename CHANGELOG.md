# Changelog

Semua perubahan penting pada Textdraw Editor dicatat di file ini.
Urutan dari yang terbaru. Versi mengikuti format `MAYOR.MINOR`.

## [2.0] - 2026-11-28

### Ditambahkan
- **+ Gambar (Foto jadi Pixel)**: pilih foto dari galeri atau file, atur posisi
  dan ukuran, lalu ubah menjadi sprite `LD_SPAC:white` berwarna.
- Pilihan **Detail**: Rendah, Sedang, Tinggi, Ultra, dan **Custom** (ketik
  sendiri jumlah maksimal index).
- Pilihan **Background foto**: Tetap, Hapus, Hapus kuat.
- Jendela **Tunggu Sebentar** saat foto diproses.
- Pembatas otomatis: 2048 textdraw global dan 256 untuk mode Player.
- Tombol **Hapus semua kotak pixel** di panel layer.
- Tabel nama TXD resmi GTA untuk menamai texture dengan benar.
- File `Credits.txt` ikut dibuat saat export.

### Diubah
- Nama texture dari paket download kini otomatis menjadi nama GTA yang benar,
  contoh `TEXTURE_TE:11dice` menjadi `LD_TATT:11dice`.
- Ukuran huruf dan lebar huruf di preview dikalibrasi ulang berdasarkan
  perbandingan dengan tampilan game asli.
- Preview default mengikuti rasio layar HP.
- Daftar layer dipersingkat saat jumlahnya banyak supaya tetap lancar.
- Popup download texture: tombol Download diganti menjadi Selesai yang aktif
  setelah unduhan tuntas, tombol Nanti Saja menutup popup.
- Teks aplikasi dirapikan.

### Diperbaiki
- Proyek lama tertimpa saat export setelah aplikasi dibuka ulang. Sekarang nama
  proyek otomatis unik dan penomoran tidak dibatasi.
- Daftar proyek kini berurutan wajar (TE 2 sebelum TE 10).
- Sprite `LD_SPAC:white` yang tampil sebagai `TEXTURE_TE:white`.
- Import textdraw yang memakai penulisan `TextDrawColour` dan konstanta
  seperti `TEXT_DRAW_FONT_SPRITE_DRAW` sekarang terbaca benar.
- Aplikasi langsung berhenti saat dibuka pada sebagian perangkat.
- Layar crash kini tampil dengan teks error yang bisa disalin.

### Dihapus
- File aset terenkripsi lama (`.dat`) dari dalam APK. Aset gambar tetap ada.

## [1.0] - 2026-11-19

- Rilis awal Textdraw Editor.

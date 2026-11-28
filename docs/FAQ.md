# Pertanyaan yang Sering Diajukan (FAQ)

## Instalasi

**APK tidak bisa di-install.**
Izinkan "Install dari sumber tidak dikenal" untuk aplikasi yang kamu pakai
membuka APK (browser atau file manager). Jika sudah ada versi lama dengan
tanda tangan berbeda, uninstall dulu lalu install ulang.

**Aplikasi langsung tertutup saat dibuka.**
Uninstall versi lama, install versi terbaru, lalu buka lagi. Jika masih
terjadi, buka lagi aplikasinya. Layar "Aplikasi Berhenti" akan tampil dengan
teks error yang bisa disalin. Kirim teks itu lewat Issues.

## Texture

**Download texture masuk ke mana?**
`/sdcard/TextdrawTextures/TEXTURE_TE/`. Diekstrak otomatis.

**Daftar texture kosong.**
Tekan **Muat ulang** di jendela pilih texture. Pastikan folder di atas berisi
file PNG dan aplikasi punya izin penyimpanan.

**Nama texture di kode export terlihat aneh.**
Nama harus berbentuk `TXD:nama`, contoh `LD_TATT:11dice`. Jika ada texture
yang namanya masih salah, laporkan lewat Issues beserta nama filenya.

**Bisakah memakai texture sendiri?**
Bisa untuk preview di editor: taruh PNG di
`/sdcard/TextdrawTextures/<nama_txd>/<nama>.png`. Ingat, di server texture
yang dipakai harus ada di game (bawaan GTA atau yang kamu kirim ke pemain).

## Export dan Import

**Hasil export disimpan di mana?**
`/sdcard/TE/<nama proyek>/`.

**Proyek lama tertimpa.**
Sudah diperbaiki di versi 2.0. Jika nama sudah dipakai, aplikasi menambahkan
angka di belakang nama.

**Kode import tidak terbaca sempurna.**
Pastikan file berisi perintah textdraw standar. Jika ada perintah yang belum
dikenali, kirim contoh kodenya lewat Issues.

## Foto jadi Pixel

**Berapa jumlah index yang dihasilkan?**
Tergantung foto dan Detail yang dipilih. Rendah maksimal sekitar 300, Sedang
sekitar 700, Tinggi sekitar 1200, Ultra sekitar 1900. Custom mengikuti angka
yang kamu ketik. Foto yang warnanya polos menghasilkan jauh lebih sedikit.

**Bisa mengurangi index?**
Bisa. Pilih Detail yang lebih rendah atau Custom dengan angka lebih kecil.
Aktifkan **Hapus background** bila latarnya polos.

**Kenapa ada batas 2048 dan 256?**
Itu batas SA-MP: 2048 textdraw global dan 256 PlayerTextDraw per pemain.

**Hasil di game ada garis tipis antar kotak.**
Aplikasi sudah menambah sedikit tumpang tindih antar kotak. Jika masih
terlihat, perbesar sedikit ukuran foto atau turunkan detail.

## Lainnya

**Apakah aplikasi ini gratis?**
Ya, gratis dipakai. Lihat [LICENSE](../LICENSE) untuk batasannya.

**Bisa untuk open.mp?**
Kode yang dihasilkan memakai fungsi textdraw standar yang juga tersedia di
open.mp.

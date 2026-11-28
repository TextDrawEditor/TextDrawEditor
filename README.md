<div align="center">

# Textdraw Editor

**Editor Textdraw SA-MP / open.mp untuk Android**

Desain textdraw langsung dari HP, lihat hasilnya di atas latar GTA San Andreas,
lalu export menjadi textdraw.

Versi **2.0** | Android 5.0+ | Dibuat oleh **DemBuzzzy**

</div>

---

## Daftar Isi

1. [Tentang Aplikasi](#tentang-aplikasi)
2. [Fitur](#fitur)
3. [Fitur Baru di Versi 2.0](#fitur-baru-di-versi-20)
4. [Download dan Instalasi](#download-dan-instalasi)
5. [Cara Pakai Singkat](#cara-pakai-singkat)
6. [Lokasi File](#lokasi-file)
7. [Foto Menjadi Pixel](#foto-menjadi-pixel)
8. [Pertanyaan Umum](#pertanyaan-umum)
9. [Masalah dan Saran](#masalah-dan-saran)
10. [Credit](#credit)
11. [Lisensi](#lisensi)
12. [English Summary](#english-summary)

---

## Tentang Aplikasi

Membuat textdraw lewat kode biasanya butuh banyak percobaan: ubah angka,
compile, masuk game, cek hasilnya, lalu ulangi. Textdraw Editor dibuat supaya
proses itu jauh lebih singkat. Kamu menyusun textdraw secara visual di HP,
langsung melihat posisinya di atas latar GTA SA, dan hasil akhirnya tinggal
di-export menjadi textdraw siap pakai.

Aplikasi ini cocok untuk developer gamemode, pembuat UI server, dan siapa saja
yang ingin membuat textdraw tanpa harus menghitung koordinat satu per satu.

---

## Fitur

**Editor**
- Tambah **teks**, **texture (sprite)**, dan **objek 3D** (preview model).
- Geser dengan jari, tarik titik kuning untuk mengubah ukuran, cubit dua jari
  untuk zoom.
- Panel properti untuk posisi, ukuran, warna, font, rata teks, outline,
  bayangan, box, dan selectable.
- **Layer** untuk mengatur urutan dan nama, serta **Salin**, **Kunci**,
  **Hapus**.
- **Undo / Redo** dan **autosave** supaya pekerjaan tidak hilang.

**Preview**
- Latar GTA SA dengan pilihan tampilan (foto, foto gelap, polos) dan grid.
- Ukuran dan posisi teks dikalibrasi mengikuti tampilan di game.
- Pilihan rasio layar preview.

**Texture**
- Daftar texture dengan pencarian, kategori per TXD, dan favorit
  (tahan untuk menandai favorit).
- Nama sprite otomatis memakai **nama TXD GTA yang benar**, contoh
  `LD_TATT:11dice`, `LD_SPAC:white`, `LD_BEAT:chit`, `hud:radar_BIGSMOKE`.
- Paket texture bisa diunduh langsung dari dalam aplikasi.

**Import dan Export**
- **Import** kode textdraw yang sudah ada, lalu edit lagi.
- **Export** kode Pawn mode **Global (TextDraw)** atau **PlayerTextDraw**.
- Setiap export menghasilkan file kode `.txt` dan `Credits.txt`.
- Nama proyek otomatis bertambah (TE 1, TE 2, ...), proyek lama tidak
  tertimpa.

---

## Fitur Baru di Versi 2.0

- **+ Gambar (Foto jadi Pixel)**: ubah foto dari galeri atau file menjadi
  kumpulan sprite `LD_SPAC:white` berwarna.
- **Detail** Rendah / Sedang / Tinggi / Ultra, atau **Custom** (ketik sendiri
  jumlah maksimal index).
- **Hapus background** foto supaya hanya objeknya yang menjadi textdraw.
- Kotak pixel yang warnanya sama digabung otomatis supaya jumlah index hemat.
- Batas SA-MP dijaga otomatis: 2048 textdraw global, 256 untuk mode Player.
- **Nama TXD otomatis sesuai GTA** (sebelumnya muncul sebagai `TEXTURE_TE:...`).
- Kalibrasi ukuran dan lebar huruf supaya preview lebih mirip tampilan di game.
- Perbaikan: proyek lama tidak lagi tertimpa saat export, perbaikan crash saat
  dibuka, dan pembersihan aset di dalam APK.

Daftar lengkap ada di [CHANGELOG.md](CHANGELOG.md).

---

## Download dan Instalasi

1. Unduh **[TextdrawEditor.apk](TextdrawEditor.apk)** dari repo ini
   (buka file, lalu tekan tombol download / "Download raw file").
2. Buka file APK di HP. Jika diminta, izinkan **"Install dari sumber tidak
   dikenal"** untuk browser atau file manager yang kamu pakai.
3. Tekan **Install**, lalu buka aplikasinya.
4. Saat pertama dibuka, jika texture belum ada, aplikasi menawarkan
   **Download** paket texture. Tekan **Download**, tunggu sampai muncul tombol
   **Selesai**, lalu tekan **Selesai**.

**Persyaratan:** Android 5.0 (Lollipop) atau lebih baru, sekitar 20 MB ruang
kosong untuk aplikasi dan data texture, dan koneksi internet hanya saat
mengunduh texture.

---

## Cara Pakai Singkat

1. Tekan **+ Teks** atau **+ Texture** untuk menambah elemen.
2. Ketuk elemen di layar untuk mengedit. Atur posisi, ukuran, dan warna di
   panel properti.
3. Gunakan **Layer** untuk mengatur urutan tumpukan.
4. Tekan **Export**, isi nama proyek, pilih mode **Global** atau **Player**.
5. Ambil file hasilnya di `/sdcard/TE/<nama proyek>/`, lalu tempel kodenya ke
   gamemode atau filterscript kamu.

Panduan lebih lengkap: [docs/TUTORIAL.md](docs/TUTORIAL.md)

---

## Lokasi File

| Apa | Lokasi |
|---|---|
| Texture hasil download | `/sdcard/TextdrawTextures/TEXTURE_TE/` |
| Hasil export | `/sdcard/TE/<nama proyek>/<nama proyek>.txt` |
| Credits ikut export | `/sdcard/TE/<nama proyek>/Credits.txt` |

Texture hasil download **diekstrak otomatis**. Kamu tidak perlu memindahkan
atau mengekstrak sendiri.

---

## Foto Menjadi Pixel

1. Tekan **+ Gambar**, lalu pilih foto dari galeri atau file.
2. Foto tampil di layar. **Geser** ke posisi yang diinginkan dan **tarik titik
   kuning** untuk mengubah ukuran.
3. Pilih **Detail**:
   - Rendah (maks sekitar 300 index)
   - Sedang (maks sekitar 700 index)
   - Tinggi (maks sekitar 1200 index)
   - Ultra (maks sekitar 1900 index)
   - Custom (ketik sendiri jumlah maksimalnya)
4. Pilih **Background foto**: Tetap, Hapus, atau Hapus kuat.
5. Tekan **Ubah jadi Pixel**. Jendela **Tunggu Sebentar** muncul selama aplikasi
   mengatur pixel dan posisinya secara otomatis.
6. Hasilnya berupa banyak sprite `LD_SPAC:white` dengan warna dari foto.

Tips:
- Foto dengan warna polos (logo, ikon, UI) menghasilkan index jauh lebih
  sedikit dibanding foto yang ramai.
- Pakai **Hapus background** untuk logo atau objek supaya tidak menghabiskan
  index untuk latar.
- Jika hasilnya terlalu banyak index, turunkan detail atau pakai Custom.
- Posisi dan ukuran ditentukan **sebelum** tombol Ubah jadi Pixel ditekan.
  Setelah jadi, gunakan Undo lalu ulangi bila perlu.

---

## Pertanyaan Umum

**Texture download masuk ke mana?**
Ke `/sdcard/TextdrawTextures/TEXTURE_TE/` dan diekstrak otomatis.

**Hasil export disimpan di mana?**
Di `/sdcard/TE/<nama proyek>/`.

**Texture di daftar masih kosong.**
Tekan **Muat ulang** di jendela pilih texture. Jika masih kosong, pastikan
aplikasi punya izin akses penyimpanan.

**Berapa batas textdraw di SA-MP?**
2048 untuk textdraw global dan 256 untuk PlayerTextDraw per pemain. Aplikasi
menjaga batas ini saat membuat pixel dari foto.

Daftar lengkap: [docs/FAQ.md](docs/FAQ.md)

---

## Masalah dan Saran

Menemukan bug atau punya ide fitur? Buka tab **Issues** di repo ini dan pilih
template yang sesuai. Sertakan:
- versi Android dan merek HP,
- langkah untuk memunculkan masalah,
- screenshot atau teks error bila ada.

---

## Credit

| Peran | Nama |
|---|---|
| Pengembang utama | **DemBuzzzy** |
| Logo aplikasi | Akmal |
| Loading screen dan intro | Defuu |
| Pengembangan | Crochles, ReTp |

Terima kasih juga kepada teknologi AI yang membantu proses pengembangan
(Claude AI, Replit AI, Groq AI). Detail lengkap ada di
[Credits.txt](Credits.txt).

---

## Lisensi

Hak cipta (c) 2026 DemBuzzzy. Seluruh hak dilindungi.

Aplikasi ini boleh dipakai secara pribadi. Dilarang memodifikasi, menyebarkan
ulang versi modifikasi, mengaku sebagai karya sendiri, atau menjualnya tanpa
izin tertulis dari developer. Textdraw yang kamu buat dengan aplikasi ini
sepenuhnya milikmu. Selengkapnya di [LICENSE](LICENSE).

---

## English Summary

**Textdraw Editor** is an Android app for creating SA-MP / open.mp textdraws
visually. Place text, sprites, and 3D model previews over a GTA San Andreas
background, then export ready-to-use Pawn code (global TextDraw or
PlayerTextDraw mode).

**Highlights**
- Visual editor with layers, undo/redo, and autosave
- Texture picker with proper GTA TXD names (for example `LD_TATT:11dice`)
- Import existing textdraw code and keep editing
- **Image to Pixel (new in 2.0):** turn a photo into colored `LD_SPAC:white`
  sprites, with adjustable detail, custom max index, and background removal

**Install:** download `TextdrawEditor.apk`, allow installs from unknown
sources, install, and open. Texture pack downloads inside the app on first
launch.

**Where are my files?**
- Downloaded textures: `/sdcard/TextdrawTextures/TEXTURE_TE/`
- Exported code: `/sdcard/TE/<project name>/`

Requires Android 5.0 or newer. All rights reserved by DemBuzzzy.

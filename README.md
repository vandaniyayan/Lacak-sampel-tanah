# Lacak Sampel Lab

Halaman web untuk pengirim sampel laboratorium. Pengirim bisa melihat sampelnya sudah sampai tahap mana, dan petugas lab bisa mengisi progres langsung dari halaman yang sama.

## Fitur

**Untuk pengirim sampel**
- Cari sampel dengan kode sampel.
- Lihat banyaknya sampel, tanggal masuk, dan jenis sampel.
- Progres 6 tahap dengan tanda centang:
  1. Persiapan dan pengeringan
  2. Pengerjaan parameter (dengan rincian per parameter)
  3. Input data
  4. TTD Ketua Unit Bisnis
  5. Final data
  6. Hasil analisis siap diambil
- Status hasil: sudah diambil atau belum diambil.
- Hasil analisis hanya bisa dibuka dan diunduh dengan kode akses milik sampel tersebut.

**Untuk petugas (akses Editor)**
- Daftarkan sampel baru. Kode akses dibuat otomatis.
- Pilih parameter uji dengan centang, dikelompokkan per jenis sampel. Tanah dibagi menjadi Kimia, Fisika, dan Biologi.
- Centang tahap dan parameter yang sudah selesai.
- Tandai hasil sudah diambil beserta tanggalnya.
- Unggah file hasil (PDF, XLSX, CSV, DOCX, TXT, ZIP, JPG, PNG; maksimal 10 MB).
- Ubah jumlah sampel dan parameter, atau hapus sampel.

## Keamanan hasil

File hasil dienkripsi di browser petugas dengan AES-GCM 256-bit sebelum disimpan. Kuncinya diturunkan dari kode akses sampel lewat PBKDF2-SHA256 sebanyak 150.000 iterasi. Tanpa kode akses yang benar, isi file tidak bisa dibaca, termasuk oleh orang yang melihat kode halaman.

Kode akses disimpan terpisah dan hanya bisa dibaca oleh pengguna dengan akses Editor.

## Cara menjalankan

Halaman ini berjalan sebagai Artifact di claude.ai dan memakai kemampuan bawaannya:

| Kemampuan | Dipakai untuk |
|---|---|
| `db` | Menyimpan data sampel, progres, kode akses, dan file hasil terenkripsi |
| `user` | Mengenali petugas (Editor) untuk menampilkan panel petugas |
| `downloads` | Mengunduh file hasil |

Kalau `index.html` dibuka langsung di browser atau di GitHub Pages, halamannya tampil tetapi data sampel tidak muncul, karena kemampuan di atas tidak tersedia di luar claude.ai. Untuk menjalankannya secara mandiri, penyimpanan data perlu dipindahkan ke layanan basis data sendiri, misalnya Firebase atau Supabase.

## Struktur data

| Koleksi | Isi | Siapa yang bisa membaca |
|---|---|---|
| `sampel/{kode}` | Data sampel, progres, status pengambilan, metadata hasil | Semua yang bisa membuka halaman |
| `akses/{kode}` | Kode akses sampel | Hanya Editor |
| `hasil/{kode}` dan `hasil/{kode}/bagian/{n}` | File hasil terenkripsi, dipecah per 200.000 karakter | Semua (tetap terenkripsi) |

# Timbang bahan masuk

Demo pencatatan truk bahan baku di jembatan timbang untuk Sinergi Beton. Statusnya prototipe untuk bahan diskusi, bukan aplikasi produksi.

## Akun

- Saat pertama dibuka, atasan membuat akunnya, lalu menambahkan akun petugas dengan PIN sementara. Petugas wajib menggantinya saat pertama masuk.
- **Petugas** hanya membuka Pos security. **Atasan** juga membuka Pantauan direktur, akun, batas selisih, dan pengosongan data.
- Setiap mulai shift, petugas memotret layar timbangan kosong yang harus menunjukkan 0.
- Nama petugas yang sedang masuk tercatat di setiap langkah.

## Alur

1. **Truk baru datang:** nomor polisi, supplier, bahan, nomor dan berat surat jalan, serta foto surat jalan. Nomor surat jalan yang sudah dipakai ditolak.
2. **Timbang truk isi:** ketik angka di layar timbangan, foto truk dan layar timbangan, lalu cocokkan angka dengan fotonya.
3. **Cek isi bak:** bongkar di bak yang ditunjukkan, atau tolak truk.
4. **Timbang truk kosong:** berat bersih dan selisih langsung dihitung. Surat jalan belum bisa dicap kalau bak belum kosong.
5. **Cap surat jalan:** foto surat jalan yang sudah ditandai, lalu selesai.

Salah ketik bisa diperbaiki di tiap langkah, dan tiket bisa dibatalkan dengan alasan. Semua perubahan masuk riwayat.

Layar **Pantauan direktur** menampilkan bahan masuk, selisih harian dan bulanan per supplier, serta truk yang perlu ditinjau.

## Rekap dan pengosongan data

Di layar Pantauan direktur, **Unduh rekap** menghasilkan ZIP berisi `rekap.xlsx` dan semua foto. Data hanya bisa dikosongkan setelah rekap diunduh, kode di dalam rekap diketik, dan atasan memasukkan PIN. PIN atasan yang lupa tidak bisa dipulihkan, jadi sebaiknya ada dua akun atasan.

PIN hanya melindungi tombol di aplikasi. Data tetap bisa hilang kalau data browser dihapus.

## Menjalankan

Seluruh aplikasi ada di `index.html`, tanpa proses build.

- **GitHub Pages:** Settings > Pages > Deploy from a branch > `main` dan `/ (root)`.
- **Di komputer sendiri:** `python3 -m http.server 8000`, lalu buka `http://localhost:8000`.

Kamera hanya berfungsi lewat HTTPS atau `localhost`.

## Batasan saat ini

- Data dan foto tersimpan di browser masing-masing perangkat, belum tersambung antarperangkat.
- Akun hanya berlaku di satu perangkat dan bukan pengganti login lewat server.
- Batas selisih 1% dan 5% serta nama bak adalah contoh, bukan ketentuan perusahaan.

## Keamanan data

Repo ini publik. Jangan menyimpan data pegawai, pelanggan, faktur, piutang, foto lapangan, password, atau API key di sini.

# Bisnis dan produk

## Target
Arahnya entrepreneur, karyawan, dan AI enthusiast. Ketiganya punya motif berbeda, jadi webinar pertama disarankan memilih satu.

| Segmen | Motif | Catatan |
|---|---|---|
| Karyawan non-IT | Rekap, laporan, dan dashboard manual di kantor | Paling menarik menurut analisis, tapi permintaannya belum terbukti |
| Entrepreneur pemula | Membuat produk atau sistem sendiri | Cocok, tapi dekat dengan kelas "vibecoding to SaaS" |
| AI enthusiast | Ingin tahu | Paling susah dijual karena materi gratis sudah banyak |

Pemilik usaha yang sudah stabil cenderung membayar orang untuk membuatkan sistem. Mereka lebih cocok jadi klien jasa.

## Niche kelas video pertama
Diputuskan Bima (16 Desember 2026):
- Niche-nya penjual yang sekarang berjualan di marketplace dan terpotong biaya layanan serta pajak.
- Aplikasi contoh di kelas video diganti jadi toko online sendiri, terhubung ke payment gateway dan API jasa kirim. Menggantikan Catat Order & Stok.

Catatan Claude untuk materi jualan:
- Tulis "tanpa potongan biaya layanan marketplace".
- Jangan menjanjikan bebas pajak. Kewajiban pajak penjual tetap ada; marketplace hanya memotongnya di depan.
- Biaya per transaksi dari payment gateway dan ongkos kirim tetap ada, jadi jangan menulis "tanpa biaya".

## Pembeda
- Yang dijual hasil: aplikasi jadi, online, dan bisa dipakai. Bukan "belajar Next.js".
- Peserta mendapat alur kerja siap pakai lewat `/blueprint`, bukan hanya video.
- Keamanan diajarkan di setiap modul. Sebut sebagai "mengurangi celah keamanan", jangan "dijamin aman".

## Tiga produk

| Produk | Harga awal | Setelah itu | Isi |
|---|---|---|---|
| Kelas video | Rp199rb untuk 50 pembeli pertama (diputuskan 16 Desember 2026) | Rp299rb | 10 video, belajar sendiri, akses selamanya, tanpa refund |
| Bootcamp | Rp1,5jt (usulan) | Rp2–2,5jt setelah ada testimoni | 4 minggu, 8 sesi live 90 menit, maks 15 orang, termasuk kelas video |
| Private 4 sesi | Rp2jt atau Rp3jt (belum dipilih) | – | Dibantu langsung 1-on-1 |
| Private sampai live | Rp4–6jt (usulan) | – | Didampingi sampai aplikasi online |

- Bootcamp belum dijual di awal. Yang dijual sekarang: kelas video dan private (diputuskan 16 Desember 2026).

- Pembeli kelas video mendapat potongan bootcamp senilai harga yang sudah dibayar (usulan).
- Alasan private 4 sesi dinaikkan: Rp2jt berarti Rp500rb per sesi, sedangkan bootcamp penuh 15 orang menghasilkan sekitar Rp2,8jt per sesi. Selisih dengan bootcamp juga hanya Rp500rb.
- Platform: peserta mengakses materi lewat dashboard user di web sendiri (diputuskan 16 Desember 2026). Ini menggantikan usulan lama untuk memakai platform jualan yang sudah ada dulu. Pembayaran lewat payment gateway di web, ditambah akses manual dari admin (diputuskan 16 Desember 2026). Rinciannya di `06-web-dan-brand.md`.

## Kelas video – 10 video (versi terbaru)

**Perlu disusun ulang.** Tabel ini masih memakai Catat Order & Stok. Kasusnya sudah diganti toko online (16 Desember 2026), jadi modul 01 sampai 05 perlu disusun ulang oleh Lingga.

| No | Video | Hasil |
|---|---|---|
| 1 | Peta fundamental web app | Paham istilah yang dipakai AI |
| 2 | Persiapan akun dan instal tools | Akun dan laptop siap |
| 3 | PRD di Claude chat + `/blueprint` | PRD.md, RULES.md, daftar modul |
| 4 | Modul 00: Setup proyek | Aplikasi jalan di lokal, repo GitHub private |
| 5 | Modul 01: Login dan peran | Dua peran bisa login |
| 6 | Modul 02: Produk dan stok | Pemilik kelola produk |
| 7 | Modul 03: Input order | Stok berkurang otomatis |
| 8 | Modul 04: Rekap harian | Karyawan ditolak (RLS) |
| 9 | Modul 05: Deploy ke Vercel | Aplikasi online |
| 10 | Debugging: baca error, minta AI | Bisa lanjut sendiri |

Fundamental cukup satu video berisi peta istilah (frontend, backend, database, deploy), bukan kursus coding dari nol.

Usulan nama paket: "10 Langkah: Dari Ide ke App Live". Hindari "10 modul", karena bentrok dengan Modul 00, 01, dan seterusnya.

## Bootcamp – 8 sesi (perlu disesuaikan)

| Minggu | Sesi | Fokus | Output peserta |
|---|---|---|---|
| 1 | 1 | Kickoff: PRD aplikasi masing-masing + `/blueprint` | RULES.md dan daftar modul |
| 1 | 2 | Setup dan fundamental live | Halaman pertama jalan |
| 2 | 3 | Alur halaman dan UI | Semua halaman utama ada |
| 2 | 4 | Database Supabase | Data tersimpan |
| 3 | 5 | Login dan hak akses | User bisa login |
| 3 | 6 | Review keamanan: RLS dan env | Lolos checklist |
| 4 | 7 | Deploy dan bug bash | Aplikasi online |
| 4 | 8 | Demo day dan review | Demo dan feedback |

Di luar sesi ada grup WA dan review proyek mingguan.

**Masalahnya:** tabel ini masih membagi pekerjaan per lapisan (UI, database, lalu login). `/blueprint` membaginya per modul, dengan login biasanya di Modul 01 dan keamanan di setiap modul. Rundown perlu disusun ulang sebelum batch 1 dijual.

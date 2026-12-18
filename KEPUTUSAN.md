# Keputusan dan status

Posisi per 18 Desember 2026.

## Sudah diputuskan
- Fokus awal ke vibecoding. Animasi dan editing ditunda.
- Arah target: entrepreneur, karyawan, dan AI enthusiast. Pemilik usaha yang sudah stabil bukan sasaran utama, tapi boleh masuk.
- Tiga produk: kelas video, bootcamp, private 1-on-1.
- Kelas video di kisaran Rp199–299rb, beli sekali. Rp199rb untuk 50 pembeli pertama, lalu Rp299rb (16 Desember 2026).
- Akses kelas video selamanya, tidak dibatasi. Tidak ada refund (16 Desember 2026).
- Stack dikunci: Next.js, Supabase, Claude Code. Peserta tidak diberi pilihan stack.
- Satu skill bernama `/blueprint`, dijalankan sekali per proyek.
- Aplikasi contoh memakai 2 peran, tanpa data publik. Diganti toko online pada 16 Desember 2026, lihat poin berikut.
- Kasus kelas video diganti jadi toko online (diputuskan Bima, 16 Desember 2026). Niche-nya penjual yang sekarang berjualan di marketplace dan terpotong biaya layanan serta pajak. Toko online terhubung ke payment gateway dan API jasa kirim. Menggantikan Catat Order & Stok. Rinciannya di `docs/01-bisnis-dan-produk.md`.
- Alur terbaru: Supabase cloud lewat MCP (tanpa Supabase CLI dan Docker), Vitest untuk test, ada Modul 00 Setup.
- Satu proyek Supabase dari awal sampai production.
- Istilah "kelas video" untuk produk, "modul" untuk potongan aplikasi.
- Brand pindah dari pintarclaude. Nama baru wajib mengandung "vibecoding", berkesan premium modern, domainnya masih tersedia, dan bagus untuk SEO.
- Repo `vibecoding-blueprint` dan `kelas-vibecoding-plan` dibuat public (16 Desember 2026).
- Pembagian kerja (16 Desember 2026): Lingga mengerjakan teknis skill `/blueprint`, Bima fokus ke sisi bisnis.
- Web dikerjakan dulu: company profile, dashboard user tempat peserta mengakses materi, dan dashboard admin (16 Desember 2026). Alasannya: kendali penuh, tahu siapa menonton apa dan berapa lama, dan terasa eksklusif. Rinciannya di `docs/06-web-dan-brand.md`.
- Pembayaran lewat payment gateway di web, akses terbuka otomatis setelah bayar. Admin juga bisa memberi akses manual (16 Desember 2026).
- Semua fitur web disiapkan di versi pertama, termasuk pemutar video dan pelacakan tontonan. Video memakai dummy sampai materi asli direkam (16 Desember 2026).
- Isi dashboard user, webinar, dan dashboard admin disetujui sesuai `docs/06-web-dan-brand.md` (16 Desember 2026).
- Arah desain web mengambil pola layout BuildWithAngga, dibuat lebih bagus, tanpa meniru tampilan atau teksnya. Baru ada 1 kelas di awal, jadi tampilan marketplace disembunyikan dulu. Web tetap disiapkan untuk banyak kelas nanti (16 Desember 2026).
- Bootcamp belum dijual di awal. Yang dijual sekarang kelas video dan private. Di web, bootcamp tampil di bagian tersendiri tanpa tombol beli (16 Desember 2026).
- Desain web harus berkesan mahal (16 Desember 2026).
- Web dikerjakan mulai dari desain. Belum ada development sampai desain disetujui. Mockup dibuat dengan aturan anti-AI-slop (16 Desember 2026).
- Kode web disimpan di satu monorepo private `akademivibecoding` di akun GitHub Bima. Isinya landing, backend, dashboard user, dan dashboard admin. Pakai Svelte kalau bisa, tidak harus Next.js atau NestJS, dengan JavaScript yang ringan (diputuskan Bima, 18 Desember 2026). Stack web ini terpisah dari stack yang diajarkan di kelas. Rincian stack masih usulan Claude, lihat `docs/06-web-dan-brand.md`.
- Nama brand final: **Akademi Vibecoding** (16 Desember 2026). Logo dari Bima (wordmark "akademivibecoding"). Menggantikan nama kerja Vibecoding Academy. Domain akademivibecoding.com dan .id belum terdaftar saat dicek 16 Desember 2026, tapi belum dibeli.
- Mentor kelas: Bima dan Lingga berdua. Di web, nama mereka tidak ditulis eksplisit, dan foto memakai slot dulu sampai foto asli ada (16 Desember 2026).
- Landing page memakai layout v3, bukan v4 (v4 dinilai kurang bersih). Warnanya mengikuti logo (navy dan biru logo), dan lebar konten 10/12 layar (16 Desember 2026). Mockup kerja: `landing-v5.html`.
- Landing page (16 Desember 2026): warna biru bernuansa profesional, ada section testimoni, private tanpa harga (cukup tombol kontak), bootcamp berlabel Coming soon, tanpa section webinar gratis. Section animasi alat sempat ada, lalu dihapus di v6. Rinciannya di `docs/06-web-dan-brand.md`.
- Arah desain landing page v7 disetujui Bima: warna, ornamen, dan gayanya jadi patokan (16 Desember 2026). Setiap section di landing dan halaman kelas setinggi satu layar (100% tinggi layar di bawah header), isinya di tengah (diputuskan Bima, 16 Desember 2026).
- Landing page tidak membuka isi kelas (16 Desember 2026): tanpa nama alat, tanpa nama atau urutan modul, tanpa contoh arahan ke AI. Aplikasi contoh boleh tampil sebagai contoh hasil.
  - Pengecualian (Bima, 17 Desember 2026): langganan AI ditulis "Claude Pro" di semua halaman web, menggantikan "langganan AI berbayar". Nama alat lain tetap tidak disebut.
- Revisi landing page setelah v7 (diputuskan Bima, 16 Desember 2026):
  - "Yang dibangun" dan "Modul demi modul" dilebur jadi satu section yang lebih umum.
  - Section ruang kelas diganti karya peserta, dan cerita peserta digabung ke situ. Isinya contoh sampai ada karya asli. Section ini dipercantik (permintaan Bima, 17 Desember 2026): tampilannya jadi contoh aplikasi di laptop dan HP, isi dan tampilannya usulan Claude, rinciannya di `docs/06-web-dan-brand.md`.
  - Tampilan aplikasi di laptop dan HP pada section karya peserta dibuat seperti aplikasi production (Bima, 17 Desember 2026). Dari empat versi, Bima memilih versi kedua. Isinya usulan Claude, rinciannya di `docs/06-web-dan-brand.md`.
  - Karya peserta tidak harus toko online (Bima, 17 Desember 2026). Toko online adalah salah satu yang diajarkan, karya peserta bisa juga aplikasi lain.
  - Section karya peserta sekaligus section testimoni: testimoni dan hasilnya dalam satu tempat (Bima, 17 Desember 2026). Susunannya usulan Claude, rinciannya di `docs/06-web-dan-brand.md`.
  - Nama, foto, dan kutipan peserta diisi fiktif sementara di semua mockup supaya tampilannya utuh (Bima, 17 Desember 2026). Wajib diganti cerita asli peserta, dengan izin mereka, sebelum web tayang. Foto orang dari Unsplash juga tidak boleh dipakai sebagai peserta di web yang tayang.
  - Section mentor disembunyikan dulu, ditampilkan lagi nanti.
  - Ada section "Kenapa harus kami". Bentuknya tanya jawab dropdown, tetap menjawab kenapa belajar di sini (Bima, 17 Desember 2026). Isi pertanyaan dan jawabannya usulan Claude, rinciannya di `docs/06-web-dan-brand.md`.
  - Bootcamp: diskon 30% untuk 10 orang pertama yang membayar saat batch dibuka (angka awal, bisa diubah). Kuotanya sungguhan dan tercatat di dashboard admin.
  - Tombol "Beli kelas video" membuka halaman kelas tersendiri (usulan Claude, Bima lanjut tanpa koreksi).
  - Section "Pilih cara belajarmu." dibuat lebih menarik dengan kelas video sebagai sorotan. Private 1-on-1 pindah ke bawah, berdampingan dengan bootcamp (Bima, 17 Desember 2026). Bentuknya usulan Claude, rinciannya di `docs/06-web-dan-brand.md`.
  - Dua versi dekoratif untuk section itu dan section mentor dinilai Bima masih AI slop. Arahnya diganti jadi clean dan mudah dibaca, mengambil pola kompetitor (Bima, 17 Desember 2026). Yang dipakai: pola kartu beli BuildWithAngga untuk kelas video dan pola kotak daftar Maven untuk private dan bootcamp. Polanya saja, isinya tidak.
  - Versi clean itu dinilai Bima masih kurang menarik. Kedua section dibuat selaras dengan section lain (Bima, 18 Desember 2026): judul rata kiri, foto orang dengan sudut melengkung, motif balok, dan kartu yang menumpuk di atas foto. Bentuknya usulan Claude, rinciannya di `docs/06-web-dan-brand.md`.
  - Section "Kamu membangun toko online sendiri." diganti total jadi perjalanan belajar dari awal sampai akhir: vertikal (bukan geser horizontal), tahap disambung panah, tiap tahap punya gambar dan penjelasan singkat, dengan kesan eksklusif dan premium. Rinciannya di `docs/06-web-dan-brand.md`.
  - Teks: kartu "Penjual online" di section "Untuk kamu yang belum pernah coding." diganti "Business owner", dan judul perjalanan jadi "Dari nol sampai aplikasimu jalan."
  - Section "Untuk kamu yang belum pernah coding." ditambah persona Entrepreneur dan kalimat "Siapapun kamu yang mau belajar Vibe Coding!", lalu dibuat lebih menarik dan kena secara emosional. Teksnya kemudian dikurangi: tanpa subjudul, satu kalimat pendek per persona. Lalu dipoles supaya tidak sepi tapi tetap mudah dibaca. Isi teks dan tampilannya masih usulan Claude, rinciannya di `docs/06-web-dan-brand.md`.
- Landing page final (diputuskan Bima, 18 Desember 2026): v8, dengan section "Pilih cara belajarmu." dan "Mau didampingi mentor?" versi putaran keempat. Salinannya ada di folder `design/` repo web. Nama, foto, dan cerita peserta tetap wajib diganti yang asli sebelum tayang.
- Footer di semua halaman berisi kontak admin, tautan ketentuan (syarat, refund, privasi), serta nama dan alamat usaha. Checkout punya status menunggu pembayaran untuk transfer bank dan QRIS (diputuskan Bima, 16 Desember 2026). Rinciannya dan usulan yang menyertainya di `docs/06-web-dan-brand.md`.

## Masih usulan (belum disetujui tegas)
- Harga bootcamp Rp1,5jt untuk batch 1, lalu Rp2–2,5jt.
- Harga private. Usulan awal Rp2jt untuk 4 sesi, lalu dikoreksi ke sekitar Rp3jt. Paket sampai live Rp4–6jt.
- Update gratis dibatasi sampai akhir 2027. Ide awalnya "update selamanya".
- Pre-order dan webinar dulu, baru rekam semua video. Rencana awalnya langsung build seminggu.
- MCP diberi `read_only=true` setelah deploy.
- Iklan Meta ke webinar gratis, dengan tes Rp1,5jt.

## Belum dijawab
1. Kapan domain akademivibecoding.com dan .id dibeli? Handle IG dan merek di PDKI juga belum dicek.
2. Segmen webinar pertama: karyawan non-IT atau entrepreneur pemula? Sejak 16 Desember 2026 niche kelas video adalah penjual marketplace, jadi segmen webinar kemungkinan ikut. Perlu dipastikan.
3. Harga private 4 sesi: Rp2jt atau Rp3jt?
4. Proyek klien mana yang nilainya boleh disebut sebagai pembanding harga?
5. Budget iklan per bulan.
6. Nama paket 10 video. Usulan lama: "10 Langkah: Dari Ide ke App Live". Sejak kasusnya jadi toko online, usulan Claude: "Bangun Toko Online Sendiri".
7. Hook yang memblokir push berisi `.env`: dibuat sekarang atau nanti?
8. Section webinar dihapus dari landing page. Apakah halaman daftar webinar terpisah untuk iklan tetap dibuat?
9. Repo ini public dan memuat daftar lengkap 10 video serta nama modulnya. Kalau isi kelas mau dirahasiakan, repo dijadikan private lagi atau silabusnya dipindah keluar? (Bima dan Lingga)
10. Data untuk footer dan pendaftaran payment gateway: nomor WA admin, email kontak, jam layanan, bentuk usaha (perorangan, CV, atau PT) dengan namanya, dan alamat usaha.
11. Pesanan yang menunggu pembayaran: apakah harga Rp199rb terkunci selama batas bayar, dan kapan kuota 50 dihitung? Usulan Claude: batas bayar 24 jam, harga terkunci selama itu, kuota terpakai sejak pesanan dibuat dan kembali kalau batas bayarnya habis.
12. Siapa yang menyusun dan mengecek teks lengkap syarat, refund, dan privasi? Aturan pemakaian akun (misalnya larangan berbagi akun) juga belum diputuskan.

## Yang belum sinkron
- `read_only=true` belum ada di `RULES.md` maupun `module-deploy.md` di repo itu.
- Rundown bootcamp dibuat sebelum ada Modul 00, jadi urutannya belum cocok dengan `/blueprint`. Rinciannya di `docs/01-bisnis-dan-produk.md`.
- Belum ada catatan bahwa `/blueprint` pernah diuji jalan penuh di Claude Code.
- Papan lama masih menulis 9 video. Yang berlaku 10 video.
- Kasus kelas video sudah jadi toko online, tapi tabel 10 video di `docs/01-bisnis-dan-produk.md`, tabel modul di `docs/02-alur-dan-blueprint.md`, dan `PROMPT-PRD.md` di repo `/blueprint` masih Catat Order & Stok. Perlu disusun ulang oleh Lingga.
- `/blueprint` merekomendasikan aplikasi tanpa data publik, dan data publik ditunda ke materi lanjutan. Toko online butuh katalog dan checkout yang terbuka untuk publik, plus payment gateway dan API jasa kirim. Lingga perlu memastikan ini muat di kelas untuk pemula, dan menyesuaikan `/blueprint`.
- Salinan `/blueprint` di Claude Project adalah versi lama. Yang terbaru ada di GitHub.

## Langkah berikutnya (usulan urutan)
1. Pilih segmen dan harga private. Beli domain akademivibecoding.
2. Uji `/blueprint` dari nol sampai deploy dengan aplikasi toko online (dikerjakan Lingga).
3. Bangun web (company profile, dashboard user, dashboard admin) dan 1 demo.
4. Posting 5–7 Reels, lalu adakan webinar gratis dan buka pre-order.
5. Putuskan lanjut, perbaiki, atau stop memakai batas di `docs/04-omzet-dan-skala.md`.

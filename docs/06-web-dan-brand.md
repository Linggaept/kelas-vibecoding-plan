# Web dan brand

Posisi per 16 Desember 2026. Masih tahap brainstorm.

## Web
Diputuskan (16 Desember 2026): web dikerjakan dulu, dengan tiga bagian.
- Company profile untuk publik, berisi tiga arah: kelas video, bootcamp, private 1-on-1.
- Dashboard user: peserta login dan mengakses materinya di sana.
- Dashboard admin.

Isi web (usulan Claude, disetujui Bima 16 Desember 2026):
- Dashboard user menyesuaikan produk yang dibeli:
  - Kelas video: daftar 10 video dengan progres tiap video, dan lanjut dari menit terakhir.
  - Bootcamp: semua isi kelas video, jadwal 8 sesi dengan link Zoom yang baru muncul menjelang sesi, rekaman tiap sesi, dan setor progres per modul aplikasi (link aplikasi atau repo) yang dibalas catatan review mentor.
  - Private: jadwal sesi diatur admin (bukan booking sendiri), dan catatan per sesi.
- Video diputar lewat layanan video yang hanya memutar untuk user yang login, bukan YouTube unlisted. Pemutar melaporkan progres tontonan.
- Nama peserta tampil samar di pojok video supaya enggan direkam dan disebar.
- Webinar: halaman daftar, data masuk ke admin, link grup WA muncul setelah daftar, pengingat lewat email. Pengingat WA otomatis tidak dibuat dulu karena butuh WhatsApp Business API berbayar.
- Dashboard admin mengelola pendaftar webinar, pembayaran, user dan hak aksesnya, produk, batch dan sisa kursi.
- Admin melihat per peserta: video yang ditonton, sampai menit berapa, kapan terakhir dibuka. Per video: di menit berapa orang berhenti.
- Bima dan Lingga sama-sama admin penuh. Peran mentor (hanya melihat peserta di batch-nya) bisa ditambah nanti.
- Data tontonan dan data peserta disimpan di database web, tidak pernah di repo ini.

Konsekuensinya, LMS dibangun sendiri dari awal. Ini menggantikan usulan lama di `01-bisnis-dan-produk.md` untuk memakai platform jualan yang sudah ada dulu. Login, pembayaran, dan video yang tidak bisa dibagikan sembarangan harus jadi sebelum penjualan pertama.

Alasan memakai web sendiri (dijawab Bima, 16 Desember 2026):
- Kendali penuh atas platform dan data.
- Tahu siapa menonton video apa, sampai menit berapa, dan data sejenisnya.
- Terasa eksklusif.

Pembayaran (diputuskan 16 Desember 2026):
- Payment gateway di web, misalnya Midtrans atau Xendit. Akses terbuka otomatis setelah bayar.
- Dashboard admin punya tombol beri akses manual untuk klien private, peserta undangan, dan kasus khusus.
- Ditolak: transfer manual sebagai cara utama (kerja manual, kurang eksklusif) dan checkout di platform luar (data pembeli dipegang pihak lain).

Tahapan (diputuskan 16 Desember 2026):
- Semua fitur disiapkan di versi pertama, tidak dibagi dua tahap.
- Video memakai dummy sampai materi asli direkam.
- Desain dulu. Development baru dimulai setelah mockup disetujui. Mockup dibuat dengan aturan anti-AI-slop selama dikerjakan.

Repo dan stack web (diputuskan Bima, 18 Desember 2026):
- Satu monorepo private `akademivibecoding` di akun GitHub Bima. Isinya landing, backend, dashboard user, dan dashboard admin.
- Pakai Svelte kalau bisa. Tidak harus Next.js atau NestJS. JavaScript yang ringan, tidak bloated.
- Stack web ini terpisah dari stack yang diajarkan di kelas. Peserta tetap memakai Next.js, Supabase, dan Claude Code.
- Isi awal repo (18 Desember 2026): README, aturan kerja, dan salinan mockup landing, halaman kelas, checkout, serta ketentuan di folder `design/`. Belum ada kode aplikasi.

Usulan Claude untuk rincian stack (belum diputuskan):
- SvelteKit untuk landing dan dashboard. Landing dirender jadi HTML statis supaya cepat dibuka dan bagus untuk SEO.
- Hono untuk backend. Ukurannya kecil dan bisa jalan di Node, Bun, atau Cloudflare.
- pnpm workspaces tanpa alat monorepo tambahan, dan TypeScript.
- Susunan folder: `apps/landing`, `apps/dashboard` (user dan admin dalam satu aplikasi, dibedakan lewat peran), `apps/api`, dan `packages/ui` untuk warna, font, serta komponen bersama.
- Database, login, penyimpanan video, dan payment gateway belum dipilih.
- Mockup login, dashboard user, dan dashboard admin belum ada. Itu perlu didesain dulu sebelum bagian dashboard dikerjakan.

Arah desain (diputuskan 16 Desember 2026):
- Arahnya seperti BuildWithAngga (buildwithangga.com): web kelas Indonesia, bukan tampilan SaaS.
- Yang diambil hanya pola layout, lalu dibuat lebih bagus. Jangan meniru tampilan, warna, logo, atau teks BuildWithAngga, supaya tidak berisiko somasi atau pelanggaran hak cipta.
- Baru ada 1 kelas di awal. Tampilan marketplace (katalog banyak kelas) disembunyikan dulu.
- Web tetap disiapkan untuk banyak kelas, karena nanti akan ada banyak kelas.
- Kesannya harus mahal.
- Bootcamp belum dijual. Tampil di bagian tersendiri tanpa tombol beli. Usulan Claude: form "kabari saya" berisi email untuk batch pertama.
- Ditolak dalam proses ini: tiga mockup awal (dinilai "AI slop"), referensi web kursus luar negeri, referensi brand premium, referensi sekolah luar negeri, mockup halaman kelas hijau muda dengan banyak kotak (dinilai jelek dan murahan), mockup hijau botol dengan kuningan dan judul serif (dinilai jelek), dan 28 referensi kelas, akademi, dan brand mahal (belum ada yang pas).
- Catatan referensi: makers.tech dinilai bagus tapi kurang cocok. Bima minta referensi yang mirip BWA.
- Arah landing page dari Bima: DumbWays dinilai sedikit oke. Layout tidak kaku, ada ornamen seperti makers.tech, tidak terlalu ngejreng, original.

Revisi landing page (diputuskan Bima, 16 Desember 2026):
- Warna utama biru dengan nuansa profesional. Bukan biru atau kuning yang menyolok. Versi pasir, sage, dan kuning mentega diganti.
- Ada animasi alat yang dipakai di kelas: Claude Code, Next.js, Supabase, Vitest, Vercel. (Dihapus di v6, lihat di bawah.)
- Ada section testimoni. Usulan Claude: hanya testimoni asli, tiap testimoni disertai aplikasi yang dibangun pesertanya. Sebelum ada peserta, section ini belum tampil di web live.
- Private 1-on-1 tidak menampilkan harga, hanya tombol kontak. Usulan Claude: tombolnya membuka WhatsApp admin.
- Bootcamp diberi label "Coming soon".
- Section webinar gratis dihapus dari landing page. Halaman daftar webinar terpisah (untuk iklan) belum diputuskan.
- Mockup kerja: `landing-v2.html` di folder visual companion (bukan bagian repo ini).

Polesan landing page v3 (usulan Claude, 16 Desember 2026). Bima memilih layout v3 ini setelah melihat v4:
- Bima minta section modul dan testimoni dibuat lebih "wah". Bima menilai section alat sudah bagus, tapi daftar alat saja kurang menarik.
- Section modul jadi menara interaktif. Pengunjung memilih balok modul, lalu melihat contoh arahan ke AI dan layar aplikasi setelah modul itu. Balok di atasnya bergaris putus-putus (belum dibangun). Menara berjalan otomatis sekali saat terlihat, dengan tombol Jeda. Contoh arahan perlu dicocokkan Lingga dengan alur `/blueprint`.
- Section alat tetap dengan animasinya, tapi sudutnya diganti: "Kode sungguhan, di akunmu sendiri." Dasarnya: peserta memakai akun GitHub, Supabase, dan Vercel milik sendiri (`02-alur-dan-blueprint.md`).
- Testimoni jadi cerita utama: slot video testimoni, kutipan besar, layar aplikasi peserta, dan tab untuk ganti cerita. Isinya tetap slot sampai ada testimoni asli.

Landing page v4 (usulan Claude, ditolak Bima, 16 Desember 2026):
- Isinya hero gelap dengan slot trailer, contoh aplikasi per target pembeli, section mentor, bukti (demo dan repo GitHub), dan tanya jawab.
- Penilaian Bima: v3 lebih bersih dan layoutnya tidak terasa AI slop. Yang disukai dari v4 hanya warnanya yang mengikuti logo.

Landing page v5 (diputuskan Bima, 16 Desember 2026):
- Layout v3.
- Warna mengikuti logo:
  - Header, hero, section alat, dan footer memakai navy logo (#071029), dengan logo asli.
  - Section lain tetap terang.
  - Biru logo (#1478F8) dipakai untuk bentuk. Tombol dan teks biru memakai #0B5FD6, karena teks putih di atas biru logo kontrasnya kurang.
- Lebar konten 10/12 layar.
- Nama Bima dan Lingga tidak ditulis eksplisit di web. Section mentor memakai slot foto, nama, peran, dan cerita singkat.
- Usulan Claude yang ikut masuk:
  - Menu header berubah jadi tombol Menu di bawah lebar 1180px, supaya tautannya tidak patah dua baris.
  - Section mentor ditaruh sebelum pilihan cara belajar.
- Mockup kerja: `landing-v5.html`. Versi v2, v3, dan v4 tetap disimpan untuk pembanding.
- Usulan v4 yang belum dipakai dan bisa dibahas lagi nanti: tanya jawab soal biaya langganan Claude dan laptop, serta tautan demo aplikasi dan repo `/blueprint`.

Landing page v6 dan v7 (16 Desember 2026):
- Diminta Bima:
  - Section alat ("Kode sungguhan, di akunmu sendiri") dihapus. Alasannya: menyebut alat sama dengan membuka isi kelas.
  - Contoh aplikasi tampil seperti aplikasi production yang rapi.
  - Tinggi tiap section diusahakan maksimal satu layar laptop.
  - Section modul dibuat tidak kaku, section "Yang dibangun" dan testimoni dibuat lebih bersih.
- Yang dibuat Claude di v7:
  - "Yang dibangun" berupa dua layar yang terhubung: HP karyawan dan kartu rekap pemilik.
  - Modul berupa jalur horizontal, gelembung arahan dan hasil, serta jendela aplikasi.
  - Section ruang kelas berisi pratinjau dashboard.
  - Testimoni tanpa hiasan.
  - Data contoh disatukan jadi satu toko buah dan jus.
- Arah desain v7 disetujui Bima: warna, ornamen, dan gayanya jadi patokan. Mockup kerja: `landing-v7.html`.

Revisi setelah v7 (diputuskan Bima, 16 Desember 2026):
- Landing page tidak membuka isi kelas: tanpa nama alat, tanpa nama atau urutan modul, tanpa contoh arahan ke AI. Aplikasi contoh boleh tampil sebagai contoh hasil.
  - Pengecualian (Bima, 17 Desember 2026): langganan AI ditulis "Claude Pro" di semua halaman web. Tempatnya: landing (tahap persiapan di perjalanan belajar, jawaban "Apa saja yang perlu kusiapkan?", kartu kelas video), halaman kelas (kotak "Perlu langganan" dan bagian yang perlu disiapkan), checkout (centang tanda paham dan pesan error-nya), dan ketentuan (biaya di luar harga kelas, kebijakan refund). Tes regresi sudah disesuaikan: "Claude Pro" boleh, "Claude" saja dan nama alat lain tetap ditandai.
- "Yang dibangun" dan "Modul demi modul" dilebur jadi satu section yang lebih umum. Usulan Claude:
  - 4 tahap umum yang berlaku untuk aplikasi apa pun: ide jadi rencana, jalan di laptop, ada login dan data, lalu online.
  - Kalimatnya tetap jujur bahwa kelas video membangun satu aplikasi contoh, dan caranya bisa dipakai lagi untuk ide sendiri. Membangun ide peserta sendiri adalah bagian private dan bootcamp.
- Section ruang kelas diganti karya peserta. Cerita peserta digabung ke situ: galeri aplikasi (layar, nama aplikasi, pembuat, tautan live) dengan cerita atau video testimoni menempel di aplikasinya. Isinya dummy berlabel sampai ada karya asli.
- Section mentor disembunyikan dulu, ditampilkan lagi nanti.
- Ada section "Kenapa harus kami". Bima menyerahkan pilihan isinya ke Claude. Yang dipilih Claude, bentuknya perbandingan "Biasanya / Di sini" tanpa menyebut kelas lain:
  - Hasilnya aplikasi utuh yang online dan dipakai, bukan potongan latihan.
  - Kodenya milik peserta dan tersimpan di akunnya sendiri (tanpa menyebut nama alat).
  - Keamanan dibahas di setiap bagian. Ditulis "mengurangi celah keamanan", bukan "dijamin aman".
  - Cara kerjanya bisa dipakai lagi untuk aplikasi berikutnya.
- Section itu kemudian diubah jadi tanya jawab dropdown, tetap menjawab kenapa belajar di sini (Bima, 17 Desember 2026). Yang diputuskan Bima hanya bentuknya. Isinya usulan Claude, judulnya "Kenapa belajar di sini?":
  - 5 pertanyaan dengan suara calon peserta, hanya satu jawaban terbuka dalam satu waktu. Pertanyaan pertama terbuka sejak awal.
  - Empat alasan di atas jadi jawaban empat pertanyaan: bedanya dengan tutorial gratis, aplikasinya milik siapa, apakah aplikasi buatan AI gampang dibobol, dan apakah setelah kelas bisa membuat aplikasi lain sendiri.
  - Pertanyaan kelima soal yang perlu disiapkan: laptop dan Claude Pro, biayanya terpisah dari harga kelas.
  - Ada tautan "Tanya admin" ke kontak admin di footer.
  - Pertanyaannya belum diambil dari calon peserta sungguhan. Sebaiknya diganti pertanyaan yang benar-benar masuk lewat DM atau WhatsApp begitu ada.
  - Calon pertanyaan yang jawabannya perlu dari Bima: kalau macet di tengah belajar bisa bertanya ke siapa. Soal refund sudah ada jawabannya (tidak ada refund, diputuskan 16 Desember 2026) kalau mau ditambahkan.
- Section "Pilih cara belajarmu." (Bima, 17 Desember 2026): kelas video disorot, private pindah ke bawah dan berdampingan dengan bootcamp. Bentuknya usulan Claude:
  - "Pilih cara belajarmu." hanya berisi satu kartu navy lebar untuk kelas video. Kiri: deskripsi, tiga fakta (10 video, akses selamanya, laptop dan Claude Pro), harga Rp199.000 dengan tombol beli, dan catatan harga perdana. Kanan: foto kantong kopi dengan dua potongan aplikasi, yaitu kelas yang terbuka dan toko Kopi Rina yang sama dengan hero.
  - Private dan bootcamp ada di section berikutnya, "Mau didampingi mentor?", dua kartu berdampingan. Private berlatar biru muda karena sudah bisa dipesan. Bootcamp bergaris putus-putus karena batch-nya belum dibuka, dan form "Kabari saya" tetap ada.
  - Dipisah jadi dua section supaya tiap section tetap setinggi satu layar laptop. Kalau tiga kartu masuk satu section, tingginya lebih dari satu layar di laptop 768 px.
  - Tidak ada harga coret dan tidak ada label "Paling populer". Sorotannya dari ukuran dan warna kartu.
- Putaran kedua (Bima, 17 Desember 2026: kelas video "masih kurang menjual", section mentor "masih flat"). Usulan Claude:
  - Kartu kelas video menjual hasilnya. Judulnya "Toko online sendiri, tanpa potongan marketplace." Di bawahnya lima fitur toko yang jadi di akhir kelas, diambil dari halaman kelas: katalog dan keranjang, pembayaran online, ongkir otomatis, dashboard penjual, dan alamat web sendiri.
  - Di tengah kartu ada HP berisi toko Kopi Rina dengan notifikasi "Pesanan baru, lunas". Datanya contoh, sama dengan halaman kelas.
  - Di kanan ada tiket harga putih: label harga perdana, Rp199.000, "50 pembeli pertama. Lalu Rp299.000.", sisa kuota, tombol "Ambil harga perdana" (ke halaman kelas), dan tiga penenang: bayar sekali dan akses selamanya, kelas terbuka otomatis setelah bayar, perlu langganan Claude Pro.
  - Sisa kuota masih slot `[angka asli]`. Angkanya harus dari data penjualan asli. Ini terkait pertanyaan terbuka no. 11 di `KEPUTUSAN.md` (kapan kuota 50 dihitung).
  - Private diberi label "Tersedia" dan contoh kartu jadwal (berlabel "Contoh"). Tombolnya jadi "Konsultasi lewat WhatsApp", dan biaya tetap "dibahas saat konsultasi".
  - Bootcamp diberi linimasa 4 minggu dengan 2 sesi per minggu (sesuai rundown di `docs/01-bisnis-dan-produk.md`, tanpa isi sesinya) dan 15 lingkaran kursi kosong (maks 15 orang). Teks promonya disingkat.
  - Di laptop 1366×768 (layar terpakai sekitar 1366×657) kedua section tetap muat satu layar. Di layar 961–1180 px HP-nya disembunyikan. Di HP, isi kartu tampil dulu, lalu tiket harga.
  - Versi navy putaran pertama disimpan di `.superpowers/mockup-kerja/versi-cara/landing-v8.cara-kartu-navy.html`.
- Putaran ketiga (Bima, 17 Desember 2026): dua versi di atas dinilai "masih AI slop". Bima minta yang clean, mudah dibaca, dan kokoh, dengan mengambil pola kompetitor yang paling menarik.
  - Yang dicek: halaman harga dan halaman kelas BuildWithAngga, MySkill, Joy of React, Scrimba, Frontend Masters (master.dev), dan Maven. MySkill, Joy of React, dan Frontend Masters dinilai terlalu ramai, bertema, atau gelap.
  - Yang diambil hanya polanya, bukan isi atau gayanya. Kelas video memakai pola kartu beli di halaman kelas BuildWithAngga: nama, harga, satu kalimat, tombol, dan daftar yang didapat bercentang. Di laptop kartunya mendatar, harga di kiri dan daftar di kanan. Private dan bootcamp memakai pola kotak daftar Maven: nama dengan status di kanan, satu kalimat, dua baris detail, lalu tindakan di bawah.
  - Yang dibuang: HP, notifikasi, tiket, sisa kuota, contoh jadwal, linimasa minggu, kursi, ornamen, dan harga coret.
  - Tombol kelas kembali "Beli kelas video" ke halaman kelas. Tombol private "Konsultasi lewat WhatsApp". Form bootcamp tetap "Kabari saya".
  - Gambar referensinya ada di `.superpowers/mockup-kerja/referensi-kompetitor/`. Versi putaran kedua ada di `versi-cara/landing-v8.cara-tiket.html`.
- Putaran keempat (Bima, 18 Desember 2026): putaran ketiga dinilai "masih kurang menarik styling UI-nya". Arahan Bima: dibuat selaras dengan section lain. Isi kartu putaran ketiga tetap. Bentuknya usulan Claude:
  - Judul kedua section rata kiri, sama dengan section lain. Sebelumnya rata tengah.
  - Bahasa visualnya diambil dari hero, perjalanan, dan "Untuk kamu": foto orang dengan satu sudut melengkung besar, balok kecil di tepi foto, dan kartu putih yang menumpuk di atas foto dengan bayangan.
  - "Pilih cara belajarmu.": foto orang belajar sendiri dengan laptop di kiri, kartu beli kelas video menumpuk di tepi kanan foto. Daftar "Yang kamu dapat" berlatar abu-biru muda. Ada seperempat lingkaran biru muda besar di sudut latar, seperti section "Untuk kamu".
  - "Mau didampingi mentor?": judul dan foto sesi video (orang melambai ke laptop) di kolom kiri, seperti susunan "Kenapa belajar di sini?". Dua kotak di kanan. Private berlatar navy dengan balok navy2 di sudut, karena sudah bisa dipesan. Bootcamp tetap putih karena batch-nya belum dibuka.
  - Saat section terlihat, foto terbuka dari bawah lalu kartunya naik, sama dengan section perjalanan. Hanya sekali, dan mati kalau pengunjung memilih kurangi gerakan.
  - Di laptop 961–1180 px foto mentor disembunyikan supaya kotak private dan bootcamp cukup lebar. Di HP foto tampil di atas, kartu beli menumpuk di bagian bawah foto.
  - Dua foto baru dari Unsplash (`foto-cara.jpg`, `foto-mentor.jpg`). Foto kelas video dibalik horizontal supaya orangnya menghadap kartu. Wajib diganti sebelum tayang, sama dengan foto lain. Orang di foto mentor bukan mentor sungguhan.
  - Versi putaran ketiga disimpan di `versi-cara/landing-v8.cara-putih.html`.
- Landing page dinyatakan final oleh Bima (18 Desember 2026): v8 dengan putaran keempat. Salinannya ada di folder `design/` repo web `akademivibecoding`. Konten contoh (nama, foto, dan cerita peserta, foto Unsplash, data toko) tetap wajib diganti sebelum tayang.
- Tidak dipakai dulu di "Kenapa harus kami":
  - "Berbahasa Indonesia, untuk yang belum pernah coding", karena sudah ada di section "Untuk kamu yang belum pernah coding".
  - "Mentor praktisi yang membangun aplikasi untuk klien", sampai Bima memastikan klaim ini.
- Bootcamp: diskon 30% untuk 10 orang pertama yang membayar saat batch dibuka (angka awal, bisa diubah). Usulan Claude yang disetujui: yang sudah mengisi "Kabari saya" dikabari lebih dulu, tapi diskon dihitung dari urutan bayar. Kalau ada angka sisa kuota, angkanya diambil dari data asli di dashboard admin.
- Tombol "Beli kelas video" membuka halaman kelas tersendiri, bukan popup (usulan Claude, Bima lanjut tanpa koreksi). Alasannya: nanti ada banyak kelas dan tiap kelas butuh halaman sendiri, dan halaman ini bisa jadi tujuan iklan. Isi usulannya:
  - hasil akhir;
  - yang didapat: jumlah video dan total durasi, tanpa judul per video;
  - yang perlu disiapkan;
  - masa akses;
  - langkah checkout.
  - Hal yang belum diputuskan diisi slot berlabel.

Halaman kelas dan checkout (diputuskan Bima, 16 Desember 2026):
- Kasus kelas video jadi toko online untuk penjual marketplace (lihat `01-bisnis-dan-produk.md`). Data contoh di semua mockup ikut diganti.
- Harga Rp199rb untuk 50 pembeli pertama, lalu Rp299rb.
- Halaman kelas memberi tahu sejak awal bahwa peserta perlu berlangganan AI berbayar. Usulan Claude: tanpa menyebut merek, supaya alatnya tidak terbuka.
- Checkout: pembeli mengisi nama, email, dan nomor WA, lalu bayar. Akun dibuat otomatis dan link masuk dikirim ke email. Tidak perlu daftar atau masuk dulu.
- Akses selamanya, tidak dibatasi. Tidak ada refund.
- Nama kelas belum diputuskan. Di mockup dipakai nama kerja usulan Claude: "Bangun Toko Online Sendiri".

Footer, halaman ketentuan, dan menunggu pembayaran (diputuskan Bima, 16 Desember 2026):
- Semua halaman punya footer berisi kontak admin (WhatsApp dan email), tautan kelas, tautan ketentuan (syarat, refund, privasi), serta nama dan alamat usaha. Alasannya: calon pembeli bisa bertanya dulu, dan payment gateway biasanya minta kontak serta halaman ketentuan terlihat di web sebelum akun merchant aktif.
- Checkout punya status "Menunggu pembayaran" untuk transfer bank (virtual account) dan QRIS, karena pembayaran seperti itu tidak langsung lunas. Isinya nomor VA, jumlah transfer, batas waktu, nomor pesanan, cara bayar, tombol cek status, dan tombol ganti metode. Ada juga status "Batas waktu habis".
- Usulan Claude (belum diputuskan):
  - Footer di checkout dibuat ringkas: tanpa tautan belajar, supaya pembeli tidak terpancing keluar.
  - Halaman ketentuan baru berisi draf dari keputusan yang sudah ada. Teks hukum lengkapnya masih slot.
  - Batas waktu bayar 24 jam. Harga perdana terkunci sampai batas itu.
  - Pembeli mencentang tanda paham soal langganan Claude Pro dan tidak ada refund sebelum bayar, dengan tautan ke syarat dan kebijakan refund.
- Mockup: `landing-v8.html`, `kelas-v1.html`, `checkout-v1.html`, `ketentuan-v1.html`.

Tinggi section (diputuskan Bima, 16 Desember 2026): setiap section di landing dan halaman kelas setinggi satu layar (100% tinggi layar di bawah header), dengan isi di tengah secara vertikal. Sebelumnya aturannya "maksimal satu layar".
- Catatan Claude: memakai tinggi minimum, jadi section yang isinya lebih tinggi dari layar (di HP) tetap memanjang dan tidak terpotong.
- Checkout dan halaman ketentuan tidak dibuat per layar. Checkout setinggi layar tapi isinya rata atas, supaya judul tidak melompat saat pindah langkah.

Section "Kamu membangun toko online sendiri." diganti jadi perjalanan belajar (diputuskan Bima, 16 Desember 2026). Versi pertama yang hanya menambah animasi scroll ke tab lama ditolak karena tampilannya masih sama. Yang diminta: scroll ke bawah terasa seperti pengalaman belajar dari awal sampai akhir, ada gambar dan sedikit penjelasan, dan berkesan eksklusif dan premium.
- Usulan Claude, isinya 5 tahap umum tanpa nama modul atau alat: Hari pertama (kelas terbuka), Persiapan, Membangun, Online (pesanan pertama masuk), dan Lanjut sendiri. Tiap tahap punya foto besar, potongan aplikasi contoh di atas foto, dan dua kalimat.
- Arahnya vertikal, bukan geser horizontal, dan tahap disambung panah (diputuskan Bima, 16 Desember 2026). Versi geser horizontal ditolak.
- Usulan Claude, tampilannya: latar navy, tahap zig-zag kiri dan kanan. Panah melengkung dari foto ke foto berikutnya tergambar mengikuti scroll, dengan jalur titik-titik yang menunjukkan arah di depan. Panah terakhir menunjuk ke penutup dan tombol "Lihat kelas video". Saat tahap tiba di layar, fotonya terbuka dari bawah, lalu potongan aplikasinya bekerja (ceklis tercentang, produk masuk, status jadi Lunas). Section ini lebih tinggi dari satu layar karena isinya perjalanan.
- Foto sementara dari Unsplash (lisensi gratis), sama seperti foto hero. Bisa diganti foto sendiri. Label "Foto hanya ilustrasi" ada di akhir perjalanan.
- Saat pengunjung mematikan animasi di perangkatnya, semua tahap dan panah langsung tampil utuh.
- Menu "Yang dibangun" diganti jadi "Perjalanan".
- Judul section: "Dari nol sampai aplikasimu jalan." (diputuskan Bima, 16 Desember 2026). Kartu "Penjual online" di section untuk siapa diganti "Business owner" (diputuskan Bima, 16 Desember 2026). Kalimat kartunya ikut ditulis ulang saat section itu digodok, lihat paragraf berikut.

Section "Untuk kamu yang belum pernah coding." (diputuskan Bima, 16 Desember 2026): ditambah persona Entrepreneur dan kalimat "Siapapun kamu yang mau belajar Vibe Coding!", lalu section-nya digodok supaya lebih menarik dan kena secara emosional.
- Usulan Claude, isinya: tiap persona membawa satu kalimat pendek yang mungkin pernah terlintas di kepala pembaca, tanpa nama orang.
  - Business owner: "Potongan marketplace jalan duluan."
  - Entrepreneur: "Punya ide, terhalang biaya developer."
  - Karyawan: "Rekap mingguan masih manual."
  - Penggemar AI: "Hasil AI-ku berhenti di chat."
- Teks dikurangi supaya mudah dibaca (diputuskan Bima, 16 Desember 2026): kalimat "Di sini..." di bawah tiap kartu dihapus, kalimat persona dipendekkan, dan subjudul "Kalau salah satu kalimat di bawah ini pernah terlintas di kepalamu, kamu ada di tempat yang tepat." dihapus.
- Setelah teks dikurangi, Bima menilai section-nya jadi sepi dan minta dipoles supaya lebih menarik dengan keterbacaan tinggi (16 Desember 2026). Usulan Claude: tiap kartu jadi percakapan singkat. Keluhan persona di gelembung putih, lalu Akademi Vibecoding membalas di gelembung biru dengan avatar logo, maksimal 4 kata:
  - Business owner: "Bangun toko sendiri."
  - Entrepreneur: "Wujudkan sendiri."
  - Karyawan: "Bikin jadi otomatis."
  - Penggemar AI: "Jadikan aplikasi utuh."
- Usulan Claude, tampilannya: 4 kartu di desktop, kartu kedua dan keempat sedikit turun supaya barisnya tidak kaku. Judul satu baris di laptop. Satu bentuk seperempat lingkaran biru sangat muda di pojok kanan atas. Saat section terlihat, keluhan muncul dulu, lalu titik mengetik di gelembung biru, lalu balasannya, berurutan dari kartu pertama sampai keempat (selesai sekitar 2 detik). Di HP, foto jadi avatar kecil di kiri, keluhan dan balasan di kanan seperti percakapan chat, jadi tidak ada kartu yang terpotong di tepi layar.
- Penutupnya panel biru: "Siapa pun kamu yang mau belajar Vibe Coding!", lalu "Mahasiswa, freelancer, ibu rumah tangga, atau yang baru penasaran. Tanpa latar IT pun tidak apa-apa." Tombolnya "Lihat perjalanannya" ke section perjalanan. Ejaan "siapa pun" dipisah mengikuti KBBI (usulan Claude, kalimat dari Bima).
- Foto Entrepreneur sementara dari Unsplash (lisensi gratis), sama seperti foto lainnya.

Section "Karya peserta." dipercantik (permintaan Bima, 17 Desember 2026). Sebelumnya kotak navy kosong berisi teks dalam kurung siku.
- Diputuskan Bima: karya peserta tidak harus toko online. Toko online adalah salah satu yang diajarkan, karya peserta bisa juga aplikasi lain.
- Usulan Claude, isinya: tiga contoh aplikasi dengan jenis berbeda, dipasangkan dengan persona di section "Untuk kamu": Sangrai Pagi (toko online kopi, business owner), Rekap Gudang (alat kerja: stok dan laporan mingguan, karyawan), dan Jam Main (booking lapangan badminton, entrepreneur). Semuanya contoh, ditandai catatan kecil di bawah panggung dan label "Contoh tampilan" untuk pembaca layar. Label "Contoh tampilan" di bilah jendela sempat ada, lalu diganti bilah alamat saat layarnya dibuat seperti aplikasi production.
- Diputuskan Bima: nama, foto, dan kutipan peserta diisi fiktif sementara di semua mockup supaya tampilannya utuh. Sebelum web tayang wajib diganti cerita asli peserta dengan izin mereka. Testimoni fiktif di web yang tayang bisa dianggap iklan menyesatkan, dan foto Unsplash berisi orang sungguhan.
- Usulan Claude, isi fiktifnya (Dulu, lalu Sekarang): Rani Pertiwi, pemilik toko kopi, Bandung, belum pernah coding, selesai 4 minggu ("Pesanan dari WA kucatat satu-satu." lalu "Pelanggan langganan pesan langsung di tokoku sendiri."). Dimas Prasetyo, staf admin gudang, Surabaya, cuma bisa Excel, selesai 3 minggu ("Tiap Jumat salin stok ke Excel sampai sore." lalu "Laporan stok jadi sendiri. Aku tinggal buka."). Ayu Lestari, pengelola lapangan, Yogyakarta, belum pernah coding, selesai 5 minggu ("Jadwal lapangan kucatat di buku, sering bentrok." lalu "Pemain pilih jam kosong sendiri. Nggak ada yang bentrok lagi."). Lama pembuatan juga fiktif dan wajib diganti angka asli. Kutipannya tanpa janji penghasilan. Video ceritanya masih tombol mockup.
- Di halaman lain (kelas, checkout, ketentuan) tidak ada slot nama atau foto peserta. Slot yang tersisa adalah data usaha (badan usaha, alamat, jam layanan, nomor admin) dan teks hukum, jadi tetap kurung siku.
- Usulan Claude, tampilannya: panggung navy berisi jendela browser dan HP yang menumpuk di kanan, jadi terlihat aplikasi utuh dari dua sisi. Toko: halaman toko untuk pembeli, daftar pesanan untuk pemilik. Rekap Gudang: ringkasan minggu ini, grafik barang keluar, dan tabel stok di laptop, form catat barang untuk staf di HP. Jam Main: pilihan hari dan petak jam kosong untuk pemain, jadwal hari ini untuk pengelola. Tiap aplikasi punya warna sendiri (cokelat kopi, hijau tua, merah bata) hanya di dalam layar contoh.
- Diputuskan Bima: tampilan aplikasi di laptop dan HP dibuat lebih nyata, seperti aplikasi production (17 Desember 2026).
- Diputuskan Bima: dari empat versi layar aplikasi, yang dipakai versi kedua, yaitu versi production pertama (17 Desember 2026). Versi ketiga (pola aplikasi populer) dan keempat (dirombak dengan identitas per aplikasi) dinilai lebih terasa buatan AI.
- Usulan Claude, cara dan isinya: tiap layar dibuat di ukuran asli (web 1180 px, HP 414 px) lalu dikecilkan pas ke panggung, jadi terlihat seperti tangkapan layar. Jendela browser punya bilah alamat, HP punya status bar, dynamic island, dan menu bawah. Semua nama, angka, alamat, dan harga di dalam layar fiktif.
- Sangrai Pagi (Rani), usulan Claude: laptop menampilkan halaman depan toko dengan pita gratis ongkir se-Bandung, judul "Kopi segar, disangrai sebelum dikirim.", foto kopi minggu ini, kartu "Terlaris minggu ini", dan kartu langganan. HP menampilkan daftar pesanan untuk pemilik dengan filter status, penjualan hari ini, dan peringatan stok menipis.
- Rekap Gudang (Dimas), usulan Claude: laptop menampilkan "Ringkasan mingguan" dengan angka barang masuk, barang keluar, dan barang yang perlu dipesan, grafik barang keluar per hari, daftar stok menipis, dan aktivitas terakhir. HP menampilkan form catat barang (masuk atau keluar, jumlah, pemasok, foto surat jalan).
- Jam Main (Ayu), usulan Claude: laptop menampilkan info GOR, pilihan tanggal, petak jam per lapangan, dan ringkasan dengan tombol "Lanjut bayar". HP menampilkan jadwal hari ini untuk pengelola, berisi jam yang terisi dan daftar booking.
- Layar memakai font landing, kecuali judul toko kopi yang memakai font serif bawaan perangkat. Di web yang tayang, layar ini diganti tangkapan layar aplikasi asli peserta.
- Diputuskan Bima: section ini sekaligus section testimoni, jadi memberi testimoni dan hasilnya dalam satu tempat (17 Desember 2026).
- Usulan Claude, susunan sejak itu: judul "Karya dan cerita peserta." dengan subjudul "Dari belum pernah coding sampai aplikasinya dipakai tiap hari." Pilihan di samping judul berupa orang (wajah, nama depan, jenis aplikasi). Di kanan panggung: foto peserta besar yang sekaligus tombol video ("Tonton"), nama, pekerjaan dan kota, dua fakta singkat (latar coding dan lama pembuatan), lalu gelembung abu "Dulu" dan kartu putih "Sekarang". Gelembung ini sengaja mirip gelembung keluhan di section "Untuk kamu": di sana keluhannya, di sini jawabannya. Paling bawah: foto kecil dan nama aplikasinya, dengan tombol "Buka aplikasinya". Catatan "Aplikasi, nama, foto, dan cerita di sini masih contoh." ada di bawah panggung.
- Saat section pertama terlihat dan saat ganti peserta, kolom cerita muncul berurutan, kartu "Sekarang" paling akhir. Di laptop dengan layar pendek, jaraknya dirapatkan supaya section tetap muat satu layar.
- Gerak: HP naik dari bawah sekali saat section terlihat. Saat ganti aplikasi, isi layar berganti halus. Tanpa animasi bila perangkat minta gerak dikurangi.
- Foto sementara dari Unsplash (lisensi gratis), dipilih yang tanpa logo atau papan nama.
- Nama kelas video yang dijual di landing, halaman kelas, checkout, dan ketentuan masih bertema toko online. Belum diubah karena belum ada permintaan.

## Nama brand
Syarat (diputuskan): mengandung "vibecoding", berkesan premium modern, domainnya masih tersedia, dan bagus untuk SEO.

Ditolak (16 Desember 2026): Studio Vibecoding, Vibecoding Atelier, Ruang Vibecoding, Vibecoding Jadi, Kelas Vibecoding.

**Nama final (diputuskan Bima, 16 Desember 2026): Akademi Vibecoding.**
- Domain: akademivibecoding.com dan akademivibecoding.id belum terdaftar saat dicek lewat whois pada 16 Desember 2026. Belum dibeli.
- Logo dari Bima: tanda huruf A dengan topi wisuda dan lengkungan biru, ditambah wordmark "akademivibecoding". Latarnya navy gelap (sekitar #01071D), birunya sekitar #1478F8.
- File yang ada baru JPG berlatar gelap. Untuk web perlu SVG atau PNG transparan, plus versi untuk latar terang. Di mockup dipakai salinan yang latarnya dibuang dari JPG.
- Catatan Claude (usulan, belum diputuskan):
  - Pemisahan warna wordmark sekarang terbaca "akademivibe / coding". Lebih kuat "akademi" putih dan "vibecoding" biru.
  - Untuk favicon cukup huruf A-nya.
  - Teks putih di atas biru logo kontrasnya 4,14, kurang dari 4,5. Tombol di web memakai biru yang lebih tua.
- Nama kerja lama (Vibecoding Academy) tidak dipakai lagi. vibecodingacademy.com memang sudah terpakai pihak lain.

Mentor (diputuskan Bima, 16 Desember 2026): Bima dan Lingga berdua. Foto di web memakai slot sampai foto asli ada.

### Kandidat baru (usulan)
Domain dicek lewat whois pada 16 Desember 2026. "Kosong" berarti belum terdaftar saat dicek, bukan jaminan bisa dibeli.

| Nama | .com | .id | Kelebihan | Kekurangan |
|---|---|---|---|---|
| Vibecoding Blueprint | kosong | kosong | Sama dengan nama repo skill gratis di GitHub, jadi orang yang menemukan skill langsung ketemu brand. Kesannya metode yang rapi | Bahasa Inggris. Perlu jelas bahwa skill gratis, pendampingan berbayar |
| Metode Vibecoding | kosong | kosong | Bahasa Indonesia, cocok dengan "satu metode, tiga tingkat pendampingan" | Terdengar seperti judul buku |
| Karya Vibecoding | kosong | kosong | "Karya" terasa premium dan menekankan hasil | Tidak menambah apa pun untuk pencarian |
| Sekolah Vibecoding | kosong | kosong | Mudah dipercaya, mudah dicari | Kesannya program panjang dan formal |
| Vibecoding Builders | kosong | kosong | Modern, menekankan membangun sendiri | Bahasa Inggris, bentuk jamak agak kaku |
| Vibecoding Circle | kosong | kosong | Terasa eksklusif seperti klub | Lebih ke komunitas daripada kelas |
| Akademi Vibecoding | kosong | kosong | Terasa resmi | Kurang modern |

Nama lain yang `.com` dan `.id`-nya juga kosong: Rumah Vibecoding, Kursus Vibecoding, Bootcamp Vibecoding, Vibecoding Nusantara, Vibecoding Guild, Vibecoding Garage, Pusat Vibecoding, Mentor Vibecoding, Komunitas Vibecoding, Vibecoding Karya, Rilis Vibecoding, Vibecoding Tuntas, Vibecoding Way, Vibecoding Clinic, Vibecoding Solo, Vibecoding Maju, vibecodingid.

Yang `.com`-nya sudah terpakai: vibecoding.com (juga vibecoding.id), Vibecoding Indonesia, Belajar Vibecoding, Vibecoding Academy, Vibecoding School, Vibecoding Club, Vibecoding Lab, Vibecoding Pro, Vibecoding Method, dan beberapa lain. Versi `.id` sebagian besar masih kosong.

### Catatan SEO
- Kata kunci di domain hanya membantu sedikit. Peringkat lebih banyak ditentukan isi halaman, kecepatan web, dan tautan dari situs lain.
- Orang lebih sering mengetik "vibe coding" dengan spasi. Isi web perlu memakai frasa itu, walaupun brandnya ditulis "vibecoding".
- `.id` membantu menandai web untuk pengguna Indonesia. `.com` lebih familier. Kalau namanya sudah dipilih, beli keduanya dan arahkan salah satunya ke yang utama.
- Sebelum memutuskan: cek handle IG dan merek di PDKI. Belum dicek.

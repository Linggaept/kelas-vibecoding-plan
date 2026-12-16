# Keputusan dan status

Posisi per 16 Desember 2026.

## Sudah diputuskan
- Fokus awal ke vibecoding. Animasi dan editing ditunda.
- Arah target: entrepreneur, karyawan, dan AI enthusiast. Pemilik usaha yang sudah stabil bukan sasaran utama, tapi boleh masuk.
- Tiga produk: kelas video, bootcamp, private 1-on-1.
- Kelas video di kisaran Rp199–299rb, beli sekali.
- Stack dikunci: Next.js, Supabase, Claude Code. Peserta tidak diberi pilihan stack.
- Satu skill bernama `/blueprint`, dijalankan sekali per proyek.
- Aplikasi contoh memakai 2 peran, tanpa data publik.
- Alur terbaru: Supabase cloud lewat MCP (tanpa Supabase CLI dan Docker), Vitest untuk test, ada Modul 00 Setup.
- Satu proyek Supabase dari awal sampai production.
- Istilah "kelas video" untuk produk, "modul" untuk potongan aplikasi.
- Brand pindah dari pintarclaude. Nama baru wajib mengandung "vibecoding" dan berkesan premium modern.

## Masih usulan (belum disetujui tegas)
- Harga bootcamp Rp1,5jt untuk batch 1, lalu Rp2–2,5jt.
- Harga private. Usulan awal Rp2jt untuk 4 sesi, lalu dikoreksi ke sekitar Rp3jt. Paket sampai live Rp4–6jt.
- Update gratis dibatasi sampai akhir 2027. Ide awalnya "update selamanya".
- Pre-order dan webinar dulu, baru rekam semua video. Rencana awalnya langsung build seminggu.
- MCP diberi `read_only=true` setelah deploy.
- Iklan Meta ke webinar gratis, dengan tes Rp1,5jt.

## Belum dijawab
1. Nama brand. Kandidat: Vibecoding Atelier, Ruang Vibecoding.
2. Segmen webinar pertama: karyawan non-IT atau entrepreneur pemula?
3. Harga private 4 sesi: Rp2jt atau Rp3jt?
4. Proyek klien mana yang nilainya boleh disebut sebagai pembanding harga?
5. Budget iklan per bulan.
6. Nama paket 10 video. Usulan: "10 Langkah: Dari Ide ke App Live".
7. Hook yang memblokir push berisi `.env`: dibuat sekarang atau nanti?

## Yang belum sinkron
- **Repo `vibecoding-blueprint` berstatus public** (dicek 16 Desember 2026), padahal rencananya private karena bagian dari produk berbayar.
- `read_only=true` belum ada di `RULES.md` maupun `module-deploy.md` di repo itu.
- Rundown bootcamp dibuat sebelum ada Modul 00, jadi urutannya belum cocok dengan `/blueprint`. Rinciannya di `docs/01-bisnis-dan-produk.md`.
- Belum ada catatan bahwa `/blueprint` pernah diuji jalan penuh di Claude Code.
- Papan lama masih menulis 9 video. Yang berlaku 10 video.
- Salinan `/blueprint` di Claude Project adalah versi lama. Yang terbaru ada di GitHub.

## Langkah berikutnya (usulan urutan)
1. Ubah repo `vibecoding-blueprint` jadi private.
2. Pilih segmen, nama brand, dan harga private.
3. Uji `/blueprint` dari nol sampai deploy dengan aplikasi Catat Order & Stok.
4. Buat 1 halaman penjualan dan 1 demo.
5. Posting 5–7 Reels, lalu adakan webinar gratis dan buka pre-order.
6. Putuskan lanjut, perbaiki, atau stop memakai batas di `docs/04-omzet-dan-skala.md`.

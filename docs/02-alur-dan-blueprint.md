# Alur peserta dan skill /blueprint

Sumber utama skill: https://github.com/Linggaept/vibecoding-blueprint (rangkuman ini mengacu ke commit `f559165`).

## Stack
Next.js (App Router), Supabase cloud lewat MCP, Vitest, Claude Code, deploy ke Vercel. Tidak perlu Supabase CLI atau Docker.

Stack dikunci karena aturan keamanannya spesifik, video dan support cukup satu jalur, dan peserta awam tidak punya dasar untuk memilih.

## Alur dari awal sampai online
0. **Persiapan.** Akun GitHub, Supabase, Vercel. Pasang Node 20+, git, `gh`, Claude Code, dan skill `/blueprint`.
1. **PRD di Claude chat.** Isi `PROMPT-PRD.md`, simpan hasilnya sebagai `PRD.md`. Referensi tampilan masuk ke folder `design/`.
2. **`/blueprint`, sekali saja.** Tanya maksimal 3 hal, minta persetujuan daftar modul, lalu menulis berkas aturan. Tidak menulis kode dan tidak push.
3. **Modul 00 Setup.** Next.js, Supabase MCP, Vitest, test dan build lolos, repo private lewat `gh`.
4. **Modul fitur, berulang.** Lihat putaran di bawah.
5. **Modul Deploy.** `npm audit`, `get_advisors`, import ke Vercel, atur URL login di Supabase.

## Putaran per modul
1. Plan: tujuan, alur, aturan akses, edge case bernomor.
2. Tunggu persetujuan. Tanpa persetujuan, kode tidak diubah.
3. Kerjakan: migration, RLS, dan TDD untuk logika.
4. Cek keamanan, test, tipe/lint, dan build.
5. Tulis laporan ke `docs/reports/modul-NN.md`.
6. Peserta mengecek tampilan dan hak akses lewat checklist. Ada yang cacat: kembali ke langkah 3.
7. Commit dan push ke `main` setelah peserta bilang oke.
8. Perbarui `PROGRESS.md`, lalu `/clear`.

`/clear` disarankan, tidak wajib. Aturan tetap aktif karena `CLAUDE.md` memuat `RULES.md` dan `PROGRESS.md` di setiap sesi, jadi PRD tidak perlu dibaca ulang.

## Berkas yang dibuat /blueprint
| Berkas | Fungsi |
|---|---|
| `CLAUDE.md` | Mengimpor `@RULES.md` dan `@PROGRESS.md` |
| `RULES.md` | Aturan kerja, keamanan, git, format laporan |
| `PROGRESS.md` | Status modul dan "Lanjut dari sini" |
| `docs/modules/NN-nama.md` | Rincian tiap modul |
| `docs/reports/` | Tempat laporan modul |
| `supabase/migrations/` | Tempat berkas perubahan database |
| `.claude/settings.json` | Memblokir pembacaan berkas `.env` |
| `.env.example`, `.gitignore` | Nama variabel tanpa nilai, dan pengaman `.env` |

## Aturan keamanan inti
- Setiap tabel baru memakai RLS dengan policy per aksi.
- Hak akses dan validasi input dicek di server.
- Kunci secret/service_role tidak pernah ada di browser atau variabel `NEXT_PUBLIC_`.
- Setiap poin "Yang TIDAK boleh terjadi" di PRD menjadi edge case wajib.
- Hak akses dicek manual dengan login sebagai akun lain. Versi awal mewajibkan test otomatis, versi terbaru di repo tidak lagi.
- `RULES.md` adalah panduan, bukan pemblokir. Yang dipaksakan hanya `settings.json`, dan itu pun tidak menutup semua cara membaca berkas.

## Risiko satu proyek Supabase
Dokumentasi Supabase menganjurkan MCP tidak disambungkan ke data production. Pilihan satu proyek diambil supaya sederhana, dengan pengaman:
- URL MCP dibatasi dengan `project_ref`. Sudah ada di Modul 00.
- URL MCP diberi `read_only=true` setelah deploy. **Masih usulan dan belum ada di repo.** Saat perlu mengubah tabel, peserta mematikannya sementara lalu menyalakannya lagi.

Contoh: `https://mcp.supabase.com/mcp?project_ref=abc123&read_only=true`

## Aplikasi contoh: Catat Order & Stok
**Diganti toko online (diputuskan Bima, 16 Desember 2026).** Isi di bawah versi lama dan menunggu disusun ulang oleh Lingga. Rinciannya di `01-bisnis-dan-produk.md`.

Toko yang masih mencatat order dan stok di buku, dengan 1 pemilik dan 2 karyawan.

| Aksi | Pemilik | Karyawan |
|---|---|---|
| Kelola produk dan harga | Ya | – |
| Lihat produk dan stok | Ya | Ya |
| Input order | Ya | Ya |
| Lihat order | Semua | Miliknya saja |
| Lihat rekap harian | Ya | – |

| Modul | Isi | Edge case utama |
|---|---|---|
| 00 Setup | Next.js, Supabase, Vitest, GitHub | `.env.local` tidak ikut ter-commit |
| 01 Login dan peran | Daftar, login, dua peran | Karyawan tidak bisa membuka halaman pemilik |
| 02 Produk dan stok | Pemilik mengelola produk, harga, stok | Karyawan tidak bisa mengubah harga |
| 03 Input order | Order dicatat, stok berkurang | Stok tidak minus, order kosong ditolak |
| 04 Rekap harian | Jumlah order dan omzet | Karyawan ditolak |
| 05 Deploy | Vercel dan cek akhir | Tidak ada kunci rahasia di browser |

# Diagram dari papan

Versi teks dari diagram di dua papan. GitHub menampilkannya sebagai gambar. Tabel-tabel papan ada di dokumen 01 dan 02.

- Papan terbaru: https://claude.ai/artifact/EnNJiDr9axCCc9m8uMHzST
- Papan lama: https://claude.ai/artifact/4VT1knEfjJDYVgu6HwhuSJ

## Model bisnis (papan lama)
Harga bootcamp dan private masih usulan.

```mermaid
flowchart LR
  subgraph gratis["Funnel gratis"]
    A["Konten IG harian<br/>tips AI maks 1 menit"] --> B["Webinar gratis 60 menit<br/>build 1 app kecil live"]
  end
  subgraph bayar["Produk berbayar"]
    C["Kelas video<br/>Rp199rb, lalu Rp299rb"] --> D["Bootcamp, omzet utama<br/>Rp1,5jt, lalu Rp2–2,5jt"]
    D --> E["Private 1-on-1<br/>4 sesi atau sampai live"]
  end
  B -->|tawaran di akhir| C
```

## Alur pitch webinar (papan lama)

```mermaid
flowchart LR
  A["1 – Masalah"] --> B["2 – Bukti"] --> C["3 – Pembanding harga"] --> D["4 – Tangga produk"] --> E["5 – Scarcity jujur"]
```

## Alur kerja dari persiapan sampai tayang (papan terbaru)

```mermaid
flowchart LR
  A["0 – Persiapan<br/>akun dan tools"] --> B["1 – PRD di Claude chat"]
  B --> C["2 – /blueprint, sekali"]
  C --> D["3 – Modul 00 Setup"]
  D --> E["4 – Modul fitur<br/>berulang"]
  E --> F["5 – Modul Deploy"]
```

## Putaran per modul (papan lama)

```mermaid
flowchart TD
  A["1 – Plan"] --> B["2 – Persetujuan pengguna"]
  B --> C["3 – Kerjakan, TDD untuk logika"]
  C --> D["4 – Cek keamanan, test, build"]
  D --> E["5 – Laporan"]
  E --> F["6 – Cek tampilan manual"]
  F -->|oke| G["7 – Commit dan push"]
  F -.->|ada yang cacat| C
  G --> H["8 – Update PROGRESS, lalu /clear"]
  H -->|modul berikutnya| A
```

## Detail papan yang tidak ada di dokumen lain
- Konten IG bertujuan membangun audiens dulu sebelum jualan.
- Aplikasi contoh dibangun di kelas video dan didemokan di webinar. Di bootcamp, peserta membangun aplikasi mereka sendiri dengan alur yang sama.
- Alasan memilih Catat Order & Stok: riset OCBC Indonesia 2023 menyebut 80% pelaku usaha masih mencatat keuangan dan stok secara manual. Cek lagi sumber aslinya sebelum dipakai di materi jualan.
- Data publik ditunda ke materi lanjutan.
- Pertanyaan `/blueprint` ke peserta menurut papan lama: jumlah jenis pengguna (rekomendasi 2) dan ada tidaknya data publik (rekomendasi tidak ada). Versi repo juga menanyakan kebutuhan login dan pemecahan modul yang terlalu besar, hanya bila PRD belum menjawabnya.

| Berkas | Kapan dipakai |
|---|---|
| `PRD.md` | Bila berkas modul kurang jelas |
| `CLAUDE.md`, `RULES.md`, `PROGRESS.md` | Otomatis di setiap sesi |
| `docs/modules/NN-nama.md` | Saat modul itu dikerjakan |
| `docs/reports/modul-NN.md` | Di awal modul berikutnya |

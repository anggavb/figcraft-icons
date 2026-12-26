<div align="center">

<h1>figcraft-icons</h1>

<p><strong>Ambil ikon vektor Iconify yang konsisten dan terapkan secara rapi di Figma maupun FigCraft (ArtCraft).</strong></p>

<p>Agent Skill yang mencari, memvalidasi, mengimpor, menormalisasi, dan mengubah set ikon Iconify asli menjadi komponen vektor yang dapat diedit — menghilangkan glyph gambar manual dan simbol Unicode/emoji yang tidak konsisten.</p>

<p>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-7c3aed?style=flat-square" alt="Lisensi MIT" /></a>
  <a href="./SKILL.md"><img src="https://img.shields.io/badge/format-Agent%20Skill-9230f6?style=flat-square" alt="Agent Skill" /></a>
  <a href="#tool-desain-yang-didukung"><img src="https://img.shields.io/badge/hosts-Figma%20%26%20FigCraft-0f766e?style=flat-square" alt="Mendukung Figma dan FigCraft (ArtCraft)" /></a>
  <a href="#cara-kerja"><img src="https://img.shields.io/badge/source-Iconify%20API-1769aa?style=flat-square" alt="Menggunakan Iconify API" /></a>
</p>

<p>
  <sub><a href="./README.md">English</a> · <strong>Bahasa Indonesia</strong></sub>
</p>

</div>

---

`figcraft-icons` mengganti placeholder kasar dan glyph Unicode/emoji bawaan OS (`×`, `✓`, `⚠`, `⛔`, `🔒`) dengan ikon vektor terverifikasi dari **Iconify**. Skill ini mendukung **Figma** maupun **FigCraft (ArtCraft)**, menyertakan referensi API serta panduan kedua host secara mandiri (*self-contained*), dan mewajibkan konfirmasi set ikon terlebih dahulu bila desain belum memiliki referensi ikon.

## Prasyarat

> [!IMPORTANT]
> **Set ikon yang didukung Iconify wajib disepakati sebelum ikon apa pun diunduh atau diimpor.**

- Akses ke file desain target di **Figma** (melalui MCP, plugin, atau impor SVG) atau **FigCraft (ArtCraft)** (melalui FigCraft MCP).
- Akses jaringan ke `https://api.iconify.design` (menggunakan `curl` atau HTTP client setara) untuk mencari dan mengunduh SVG tervalidasi.
- Jika prompt maupun file desain belum menyebutkan set ikon sama sekali, skill akan **berhenti dan menanyakan keluarga ikon Iconify mana yang ingin digunakan**, sambil merekomendasikan opsi yang cocok dengan karakter desain.

## Tool Desain yang Didukung

| Tool desain | Cara kerja integrasi |
| --- | --- |
| **FigCraft (ArtCraft)** | Mengimpor SVG tervalidasi melalui `file.import` (base64 `data` + `name`), mengelompokkan impor dalam satu undo step via `batch`, menormalisasi komponen `Icon/*` dengan `component.createMultiple`, memasang properti `Show Icon` / `Icon` (*instance swap*), dan memeriksa tampilan via screenshot. |
| **Figma** | Mengimpor SVG tervalidasi ke halaman `Components` / `Icons` (melalui Figma MCP, plugin, atau impor SVG), menormalisasi frame `24×24` dengan constraint *scale*, membuat komponen `Icon/*`, mengikat properti `Show Icon` / `Icon`, dan memverifikasi frame secara visual. |

## Hasil yang Dibuat

| Hasil | Deskripsi |
| --- | --- |
| **Paket SVG tervalidasi** | File SVG Iconify terverifikasi (`>= 100 bytes` dan berisi geometri vektor asli) siap dipakai di desain maupun di kode (misalnya Slint, React, Flutter). |
| **Library komponen `Icon/*`** | Komponen vektor `24×24` yang dinormalisasi (`Icon/X`, `Icon/Check`, `Icon/AlertTriangle`, `Icon/Settings`, dll.) dari satu keluarga Iconify dengan ketebalan stroke seragam dan penamaan layer rapi (`Glyph`, `Stroke`, atau `Fill`). |
| **UI & slot komponen yang diperbarui** | Penggantian glyph Unicode/emoji, slot opsional `Show Icon` (`boolean`) dan `Icon` (`instanceSwap`) pada tombol, wrapper `Content` transparan pada banner peringatan, serta perataan ikon+label pada baris menu bershortcut. |
| **Laporan cakupan & lisensi** | Ringkasan set ikon Iconify dan lisensi SPDX (misalnya `ISC`, `MIT`, `Apache-2.0`), jumlah komponen/instance, pengecualian teks yang disengaja, dan hasil verifikasi screenshot. |

## Mulai Cepat

### Opsi 1 — Instalasi per proyek (workspace)

```bash
npx skills add anggavb/figcraft-icons
```

### Opsi 2 — Instalasi global

```bash
npx skills add anggavb/figcraft-icons -g
```

Mulai ulang atau refresh sesi agen bila diperlukan agar skill terdeteksi.

## Cara Penggunaan

```text
Perbarui semua ikon placeholder dan Unicode di file FigCraft kita menggunakan Lucide lewat figcraft-icons.
```

```text
Audit tampilan dashboard Figma kita dan ganti simbol emoji dengan satu set ikon Iconify yang seragam. Tanyakan dulu jika belum ada gaya ikon yang ditentukan.
```

```text
Tambahkan ikon toolbar dan menu konteks pada docs/app.figcraft memakai figcraft-icons dan rapikan semuanya di satu library komponen.
```

Jika kamu belum menentukan keluarga ikon di awal, agen akan merekomendasikan 3–4 set yang didukung Iconify (seperti `lucide`, `tabler`, `ph`, atau `material-symbols`) lengkap dengan gaya visual dan lisensinya, lalu menunggu pilihanmu sebelum mengunduh apa pun.

## Cara Kerja

1. **Audit file target** — Periksa halaman, komponen yang ada, glyph Unicode/emoji, serta tombol atau baris menu yang cocok memakai ikon di Figma atau FigCraft (ArtCraft).
2. **Konfirmasi set Iconify** — Gunakan keluarga ikon Iconify yang sudah ditentukan, atau tanyakan kepada user jika belum ada referensi sama sekali.
3. **Cari, unduh, dan validasi** — Selalu cari di Iconify API terlebih dahulu (jangan menebak nama ikon), unduh SVG pada grid seragam, lalu validasi ukuran byte dan geometri vektor asli.
4. **Impor dan jadikan komponen** — Impor ke Figma atau FigCraft, normalisasi nama (`Icon/<PascalName>`), ketebalan stroke, serta warna default, lalu ubah setiap ikon menjadi komponen yang dapat dipakai ulang.
5. **Terapkan instance** — Ganti placeholder dan tambahkan ikon melalui instance terhubung dengan warna semantik, frame wrapper transparan, dan perataan baris shortcut yang rapi.
6. **Verifikasi dan simpan** — Cek screenshot frame representatif, pastikan tidak ada frame ikon kosong, simpan jika diizinkan host (atau minta user menekan `Ctrl+S` di FigCraft bila dibatasi `agent_folders`), lalu laporkan atribusi lisensi.

## Ruang Lingkup dan Batasan

| Diperbolehkan | Tidak diperbolehkan |
| --- | --- |
| Mengambil ikon vektor terverifikasi dari satu set yang didukung Iconify | Menebak nama ikon atau mencampur beberapa keluarga ikon tanpa persetujuan |
| Mengimpor, menormalisasi, mengomponenkan, dan mewarnai ikon di Figma dan FigCraft (ArtCraft) | Menggambar pendekatan vektor manual secara diam-diam saat Iconify tidak bisa diakses |
| Menambahkan ikon pada tombol, banner, checkbox, header, dan menu | Mengubah panah/tanda di dalam kalimat atau delta ukuran (seperti `255 → 175 GiB`) tanpa diminta |
| Melaporkan metadata lisensi dan menyiapkan SVG untuk dipakai ulang di kode | Melewati batasan `agent_folders` FigCraft, izin akses Figma, atau memalsukan hasil jaringan |

## Struktur Repositori

```text
figcraft-icons/
├── SKILL.md                                    # Instruksi dan aturan utama Agent Skill
├── references/
│   └── iconify-and-host-workflows.md           # Panduan bawaan Iconify API, Figma & FigCraft
├── README.md                                   # Dokumentasi Bahasa Inggris (utama)
├── README.zh-ID.md                             # Dokumentasi Bahasa Indonesia
├── CODE_OF_CONDUCT.md                          # Kode etik komunitas
├── CONTRIBUTING.md                             # Panduan kontribusi
├── SECURITY.md                                 # Kebijakan keamanan dan batasan ancaman
└── LICENSE                                     # Lisensi MIT
```

## Checklist Validasi

- Keluarga ikon sudah dikonfirmasi dan didukung Iconify sebelum proses unduh dimulai.
- Setiap nama ikon berasal langsung dari hasil pencarian Iconify API (`prefix:name`).
- Setiap SVG berukuran `>= 100 bytes` dan memiliki elemen vektor asli (`<path`, `<circle`, `<rect`, `<line`, `<polyline`, atau `<polygon`).
- Tidak ada frame ikon kosong di struktur layer Figma maupun FigCraft.
- Screenshot representatif mengonfirmasi konsistensi stroke, wrapper transparan, kontras, dan perataan.
- Nama set ikon dan lisensi SPDX dilaporkan untuk kebutuhan atribusi.

## Dukungan dan Kontribusi

[Laporkan bug atau ajukan saran](https://github.com/anggavb/figcraft-icons/issues) · [Panduan kontribusi](./CONTRIBUTING.md) · [Kode etik](./CODE_OF_CONDUCT.md) · [Kebijakan keamanan](./SECURITY.md)

## Lisensi

`figcraft-icons` menggunakan [lisensi MIT](./LICENSE). Setiap set ikon yang diimpor tetap mengikuti lisensi upstream masing-masing (misalnya `ISC` untuk Lucide, `MIT` untuk Tabler dan Phosphor, `Apache-2.0` untuk Material Symbols).

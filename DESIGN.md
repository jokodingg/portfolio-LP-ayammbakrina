---
name: Ayam Mbak Rina
description: Ayam & bebek bumbu kuning dari dua lapak pasar di Semarang, dipesan lewat WhatsApp.
colors:
  cream: "#FFF8EC"
  red: "#C8102E"
  red-dark: "#A30D25"
  red-soft: "#FBE1E1"
  yellow: "#FFC72C"
  gold: "#7A5C12"
  ink: "#1E1410"
  body: "#5B403D"
  muted: "#6B5A50"
  stone: "#ECE7E3"
  stone-2: "#F3F0EE"
  green: "#008139"
  green-dark: "#00652B"
  green-soft: "#E6F4EA"
typography:
  display:
    fontFamily: "Poppins, sans-serif"
    fontSize: "3.25rem"
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "Poppins, sans-serif"
    fontSize: "2.5rem"
    fontWeight: 700
    lineHeight: 1.2
  title:
    fontFamily: "Plus Jakarta Sans, sans-serif"
    fontSize: "2rem"
    fontWeight: 700
    lineHeight: 1.2
  body:
    fontFamily: "Plus Jakarta Sans, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.625
  label:
    fontFamily: "Plus Jakarta Sans, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 700
rounded:
  sm: "12px"
  md: "16px"
  lg: "20px"
  xl: "24px"
  full: "9999px"
spacing:
  gutter: "20px"
  container: "1200px"
  section-mobile: "64px"
  section-desktop: "96px"
components:
  button-primary:
    backgroundColor: "{colors.red}"
    textColor: "#FFFFFF"
    rounded: "{rounded.full}"
    padding: "16px 28px"
  button-primary-hover:
    backgroundColor: "{colors.red-dark}"
  button-secondary:
    backgroundColor: "{colors.stone}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
  button-branch:
    backgroundColor: "{colors.green}"
    textColor: "#FFFFFF"
    rounded: "{rounded.full}"
    padding: "16px 24px"
  price-board:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.cream}"
    rounded: "{rounded.md}"
    padding: "20px 28px"
  card-menu:
    backgroundColor: "#FFFFFF"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
---

# Design System: Ayam Mbak Rina

## Overview

**Creative North Star: "Papan Harga Lapak"**

Halaman ini terasa seperti berdiri di depan lapak pasar: foto makanan apa adanya, papan harga yang jujur, dan satu cara memesan (WhatsApp). Isinya fakta yang bisa dicek, yaitu harga, jam buka, alamat lapak, dan bumbu, bukan slogan. Warnanya diambil dari logo: merah cabai, kuning kunyit, dan latar krem seperti kertas nasi.

Kepadatannya sedang. Satu foto besar lebih baik daripada banyak kartu kecil yang melayang. Gerak hanya ada di satu momen, yaitu saat hero dimuat.

**Key Characteristics:**
- Papan harga berwarna gelap dengan garis titik-titik penghubung (leader) sebagai elemen khas.
- Foto asli dari lapak; tidak ada ilustrasi atau stok.
- Semua CTA mengarah ke WhatsApp.
- Harga ditulis lengkap: "Rp 17.000", angka tabular.

## Colors

Palet hangat dari logo: merah untuk aksi, kuning untuk sorotan, krem sebagai kertas.

### Primary
- **Merah Cabai** (red): tombol pesan, harga di kartu menu, latar section Nasi Box dan footer. Hover memakai Merah Tua (red-dark).

### Secondary
- **Kuning Kunyit** (yellow): strip keunggulan, judul papan harga, focus ring, seleksi teks. Jangan dipakai untuk teks di atas krem.
- **Hijau Lapak** (green / green-dark / green-soft): hanya untuk tombol chat per cabang dan label "Buka setiap hari".

### Neutral
- **Kertas Nasi** (cream): latar halaman.
- **Arang** (ink): teks utama dan papan harga.
- **Kecap** (body) / **Abu Bumbu** (muted): teks isi dan keterangan.
- **Batu** (stone / stone-2): tombol sekunder, latar placeholder foto.

**The Satu Merah Rule.** Merah hanya untuk aksi dan harga. Kalau sebuah elemen merah tidak bisa diklik dan bukan harga, ganti warnanya.

## Typography

**Display Font:** Poppins 700
**Body Font:** Plus Jakarta Sans (400–800)

**Character:** Poppins yang tebal dan bulat terasa seperti papan nama toko, sedangkan Plus Jakarta Sans tetap terbaca di layar HP.

- **Display** (Poppins 700, 38px → 52px, 1.08, -0.02em): hanya judul hero, dengan `text-wrap: balance`.
- **Headline** (Poppins 700, 30–40px): judul section di atas warna merah.
- **Title** (Jakarta 700, 28–32px): judul section di atas krem.
- **Body** (Jakarta 400, 14–18px, 1.625): maksimal sekitar 52–65ch.
- **Label** (Jakarta 700, 11–13px): tag menu, judul kolom footer.

**The Tanpa Kicker Rule.** Tidak ada label kecil atau eyebrow di atas judul. Judul harus berdiri sendiri.

## Layout

Container 1200px dengan gutter 20px di mobile. Hero dua kolom di ≥1024px (teks + papan harga | foto 520px, rasio 4:5); di mobile ditumpuk dengan papan harga dan CTA di atas foto, supaya harga dan tombol pesan langsung terlihat. Jarak antar-section 64px di mobile dan 96px di desktop. Di mobile, menu tampil sebagai baris ringkas dan sisanya disembunyikan di balik "Lihat menu lain".

## Elevation & Depth

Hampir datar. Kedalaman berasal dari perbedaan warna permukaan (krem → putih → batu → arang), bukan dari bayangan. Satu-satunya bayangan adalah saat kartu menu di-hover di desktop (`0 18px 40px -24px rgba(30,20,16,.45)`).

**The Tanpa Badge Melayang Rule.** Tidak ada badge, pil, atau kartu yang ditumpuk miring di atas foto.

## Shapes

Sudut lembut yang konsisten: 12px untuk elemen kecil, 16px untuk kartu dan papan, 20px untuk foto hero, dan pil (full) untuk semua tombol. Garis titik-titik penghubung di papan harga adalah satu-satunya garis dekoratif.

## Components

### Buttons
- **Primary:** pil merah, teks putih bold, 16×28px; hover merah tua; saat ditekan scale .97.
- **Secondary:** pil batu, teks arang, ukuran kecil untuk "+ Pesan" di kartu menu.
- **Cabang:** pil hijau dengan ikon chat, hanya di kartu lokasi.

### Papan Harga (signature)
Latar arang, judul kuning (Poppins), baris berisi nama + keterangan kecil + garis titik + harga bold tabular. Di mobile, keterangan turun ke baris kedua.

### Cards / Containers
Kartu menu putih dengan sudut 16px, tanpa border; foto 208px di desktop dengan tag menu (tanpa emoji) dan chip.

### Navigation
Header sticky krem 95% dengan blur, logo di kiri, link teks dan satu tombol merah. Di mobile, menu dibuka lewat dialog dari atas.

## Do's and Don'ts

### Do:
- **Do** dahulukan katering (nasi box, besek, ayam/bebek utuh); ayam potong satuan tetap ditawarkan sebagai pilihan kedua.
- **Do** tampilkan harga asli dengan format "Rp 17.000".
- **Do** pakai foto asli dari lapak, dengan caption yang menyebut isinya.
- **Do** batasi gerak pada satu momen hero (foto terbuka dari bawah, teks muncul pelan, ease-out-expo), dan matikan semuanya saat `prefers-reduced-motion`.

### Don't:
- **Don't** pakai emoji sebagai ikon atau di dalam tag.
- **Don't** pakai eyebrow/kicker di atas judul.
- **Don't** susun kartu identik berisi ikon + judul + teks sebagai struktur section.
- **Don't** pakai easing yang memantul, animasi yang berulang terus, atau titik "live" yang statis.
- **Don't** tambahkan font ketiga.

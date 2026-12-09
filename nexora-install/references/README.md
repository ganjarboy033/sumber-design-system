# Nexora Theme Kit v2

Kit tema universal untuk Nexora: **39 tema**, preset yang bisa dipanggil dengan perintah `/`, dan satu sumber data yang
menghasilkan **Kotlin (Compose native)**, **CSS**, dan **JavaScript** sekaligus. Semua perintah di bawah bisa dijalankan manusia
maupun AI yang memasang tema ke proyek.

> Status pengujian (jujur): parser perintah, state, dan render JS diuji dengan Node (DOM tiruan). Kotlin hanya diperiksa
> secara statis (kurung seimbang, semua nama enum valid) **dan belum dikompilasi**; CSS belum dilihat di browser sungguhan.
> Jalankan build + `demo/index.html` / `ThemeGalleryScreen` lebih dulu, dan laporkan error nyata ke AI agar diperbaiki.

## Mulai cepat

| Target | Perintah AI | Yang dipasang |
|---|---|---|
| Android native (Compose) | `/install native` | `src/ui/**` + `lottie/*.json` ke assets |
| CSS murni | `/install css` | `css/nexora.css` + atribut `data-nx-*` |
| CSS-first (JS opsional) | `/install css-first` | CSS + `js/nexora*.js` |
| Semi / hybrid | `/install semi` | native + WebView ber-CSS lewat `NexoraWebBridge` |

Buka `demo/index.html` untuk mencoba semuanya di browser (klik chip atau ketik perintah).

## Perintah `/` (ringkas)

```
/theme kosmik dark        /surface 3d            /tab material you      /corner pill
/bg galaxy                /loader ig ring        /lottie confetti       /glass deep
/material tab you         /3d tab                /kosmik                /galaxy-night
/theme cute /tab island   (beberapa perintah sekaligus)
/accent #ff4081  /radius 28  /alpha 40%  /grid 4  /speed 120  /brightness 150  /textsize medium
/pack <nama>  /list [domain]  /random  /reset  /export css|kotlin|json  /install <target>
```
Detail dan aturan pencocokan: `docs/SLASH_COMMANDS.md`. Daftar lengkap otomatis: `docs/CATALOG.md`.

## Isi

- **Tema (39)** — 8 tema asli Nexora (nilai tidak diubah) + tema baru:
- **core** (8): Liquid Glass, Google Foto, Material 3, Aurora, Sakura, Midnight OLED, Forest, Sunset
- **galaxy** (8): Kosmik, Nebula, Andromeda, Supernova, Bima Sakti, Eklips, Stardust, Pulsar
- **cute** (4): Cute, Cuty Candy, Boba, Marshmallow
- **nusantara** (4): Nyi Roro Kidul, Nyi Blorong, Batik Sogan, Wayang Malam
- **fruit** (9): Stroberi, Mangga, Semangka, Lemon, Blueberry, Anggur, Jeruk, Alpukat, Buah Naga
- **transparent** (2): Transparan, Frosted
- **other** (3): Cyberpunk, Matcha, Samudra
- **mori** (1): Mori Ink
- **Surface (10)**: glass, material-you, flat, neumorph, 3d, outline, clay, transparent, solid, neon.
- **Level kaca (3)**: off, subtle, deep (dari Mori).
- **Gaya tab (12)**: glass-float, material-you, 3d, neumorph, underline, top-line, dock, island, segmented, neon, ink, classic.
- **Sudut (7)**: round, squircle, pill, cut, sharp, modern, soft.
- **Latar (19)**: auto, mesh, galaxy, petals, rain, snow, fireflies, orbs, hearts, bubbles, clouds, waves, scales, batik, embers, fruit, gradient, solid, **photo (upload foto)**.
- **Loader (16)**: gaya Google (dots/spinner), IG ring, FB skeleton, YT bar, WA typing, TG arc, Spotify EQ, TikTok dots, iOS ticks, pulse, orbit, galaxy swirl, heartbeat, fruit bounce, wave dots.
- **Animasi NxMotion (12)**: tiruan Lottie sederhana (`docs/NXMOTION_FORMAT.md`).
- **Paket satu perintah (13)**: galaxy-night, cute-pop, candy, laut-selatan, sisik-emas, fruit-market, material-you, 3d-toy, clear-photo, cyber-neon, minimal-oled, mori, social-feel.
- Font (8), density (3), motion (3), mode (3), warna aksen bebas, radius bebas, transparansi kartu, kecepatan & kecerahan partikel, ukuran teks.

## Struktur

```
registry/   sumber data (JSON) + manifest instal untuk AI
tools/      generate.py + data_*.py  <- edit di sini, lalu: python3 tools/generate.py
css/        nexora.css (bundel) | modules/ (terpisah) | src/ (template)
js/         nexora.js (perintah, state, loader, upload foto) | motion | particles | registry
lottie/     12 animasi NxMotion (.json)
src/ui/     Kotlin: theme, presets, components, background, loaders, motion, command, bridge, demo
demo/       playground web
docs/       SLASH_COMMANDS, NXMOTION_FORMAT, INTEGRATION_NATIVE, MORI_IMPORT, CATALOG, legacy/
```

## Menambah tema sendiri

1. Tambahkan satu entri `T(...)` di `tools/data_themes.py` (id, nama, aksen, warna tint, 3 warna mesh, radius, motif).
   Palet terang/gelap diturunkan otomatis dan **dicek kontrasnya** (teks ≥ 7:1, teks redup ≥ 4.5:1, aksen vs teks putih ≥ 4.5:1).
2. `python3 tools/generate.py` — memperbarui CSS, JS, Kotlin (`ThemeIds.kt`, `ThemesExtra.kt`, `NxRegistry.kt`), katalog, dan JSON.
3. Salin ulang berkas Kotlin yang berubah. Tema baru langsung bisa dipanggil: `/theme idbaru`.

Hal yang sama berlaku untuk surface, tab, loader, paket, dll di `tools/data_presets.py` — tetapi gaya baru
juga butuh implementasi tampilan (CSS di `css/src/*.css` dan composable Kotlin), generator hanya mengurus datanya.

## Batasan yang perlu diketahui

- **Glass native bukan blur sungguhan** (sengaja, sama seperti kit asli, demi performa). Versi web memakai `backdrop-filter` ringan.
- Font Inter/Plus Jakarta/Outfit **tidak dibundel**; muat sendiri (web) atau daftarkan lewat `NxFonts.register` (native).
- NxMotion **bukan** pemutar Lottie asli; ia memutar format JSON sederhana milik kit ini.
- Nyi Roro Kidul & Nyi Blorong dibuat sebagai tema warna/motif (samudra zamrud-emas; sisik emas-marun) tanpa gambar tokoh.
- Mori: hanya nilai desain yang diambil; kode Mori (GPL-3.0) **tidak disalin**. Lihat `docs/MORI_IMPORT.md`.
- Blur foto latar native memakai `Modifier.blur` (Android 12+). Di bawahnya foto tampil tanpa blur.

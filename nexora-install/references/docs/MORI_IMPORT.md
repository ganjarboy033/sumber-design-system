# Tema Mori → Nexora

Sumber: `Mori-main` (aplikasi downloader Capacitor, lisensi **GPL-3.0**). Yang diambil hanyalah **nilai desain** (angka warna, radius,
nama preset). **Tidak ada kode Mori yang disalin**; mesin partikel `js/nexora.particles.js` dan semua Kotlin ditulis ulang.
Jika Anda menyalin kode Mori ke proyek lain, proyek itu ikut terikat GPL-3.0; periksa itu sendiri.

## Dipetakan persis

| Mori | Nexora |
|---|---|
| light: bg `#fffbf2`, surface `#f7f3e9`, teks `#1a1917`, teks kedua `#6e6a64` | tema `mori` (light) |
| dark: bg `#141416`, surface `#1e1e22`, teks `#f8f8fa`, teks kedua `#94949e` | tema `mori` (dark) |
| aksen = warna teks utama (hitam krem / putih), `on-primary` = warna latar | `accent #1A1917`, `accentDark #F8F8FA`, on-accent krem/gelap |
| radius sharp 4px | tema radius 4, corner `sharp` |
| `glass-off/subtle/deep` (alpha 1/.92/.84, blur 0/8/14) | `/glass off\|subtle\|deep` |
| `corner-sharp/modern/round` (4/10/20px) | `/corner sharp\|modern\|soft` |
| font default/jakarta/serif/mono/display | `/font inter\|jakarta\|serif\|mono\|display` |
| anim speed off/slow/normal/fast, compact mode, text size small/medium/large | `/motion`, `/density compact`, `/textsize` |
| bottom-nav: garis atas, label kapital kecil, ikon aktif naik 2px | tab `ink` |
| latar animasi: stars, waves, bubbles, particles, sakura, rain, snow, fireflies | `galaxy waves bubbles orbs petals rain snow fireflies` |
| slider brightness (20-200) & speed (30-200), sentuhan menolak partikel | `/brightness`, `/speed`, `/engine canvas` |
| pewarna partikel: terang `40,36,30`, gelap `245,240,225` | partikel memakai warna teks tema (setara) |

## Diturunkan oleh kit ini (tidak ada di Mori)

`variant` (E9E3D3 / 26262B) dan tiga warna mesh (krem / abu gelap) dipilih agar serasi; ubah di `tools/data_themes.py` bila perlu.
Mesin partikel Nexora meniru *jenis dan karakter gerak* Mori, bukan algoritmanya baris demi baris.

## Pakai

`/mori` menerapkan paket lengkap (tema + tab ink + sudut sharp + kaca subtle + latar galaxy + font display, kecerahan 150).
Hanya warna: `/theme mori`. Font Outfit tidak dibundel.

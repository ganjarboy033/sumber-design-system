# Perintah slash Nexora

Perintah bisa diketik di `NxCommandBar` (native) / `NX.mountConsole` (web), atau diberikan AI sebagai instruksi.
Parser Kotlin (`NxCommand.kt`) dan JS (`js/nexora.js`) memakai aturan yang sama.

## Bentuk perintah

| Bentuk | Contoh | Arti |
|---|---|---|
| `/<domain> <nilai>` | `/tab material you` | set satu pilihan |
| kata kunci domain di mana saja | `/material tab you`, `/3d tab`, `/ig ring loader` | domain dicari di antara kata |
| nama paket / tema langsung | `/galaxy-night`, `/kosmik`, `/mori` | paket dicek lebih dulu, lalu tema |
| gabungan | `/theme cute /tab island /corner pill` | beberapa perintah sekaligus (juga per baris) |
| nilai bebas | `/accent #ff4081`, `/alpha 40%`, `/radius 28` | angka/warna |

Kata pengisi seperti *pakai, gaya, ganti, ke, jadi* diabaikan. Huruf besar/kecil dan aksen tidak berpengaruh.
Jika nama cocok ke beberapa jenis sekaligus (mis. `/glass float`), parser mencoba semua domain; bila tetap ambigu ia
menampilkan pilihan, tidak menebak.

## Domain (pilihan dari daftar)

`theme` `mode` `glass` `surface` `tab` `corner` `bg` `loader` `lottie` `motion` `target` `density` `font`
— lihat `/list <domain>` atau `docs/CATALOG.md`. Alias Indonesia ikut dikenali (`/tema`, `/kartu`, `/latar`, `/sudut`, `/huruf`).

- `/theme <nama> [dark|light|system]` — kata `gelap/terang/malam/siang` juga dikenali.
- `/glass off|subtle|deep` — mengatur alpha kartu (web juga blur). Preset dari Mori.
- `/bg photo` membuka pemilih foto bila belum ada foto; `/bg https://...jpg` (web) memakai URL.

## Nilai bebas

| Perintah | Rentang | Catatan |
|---|---|---|
| `/accent <hex\|nama\|off>` | `#RGB`/`#RRGGBB`, merah, biru, ungu, emas, ... | `off` kembali ke aksen tema |
| `/radius <n>` | 0-48 | |
| `/alpha <n>` | 0.05-0.96 atau `40%` | transparansi kartu; tema Transparan menyarankan 0.18 |
| `/grid <n>` | 2-6 | |
| `/labels on\|off` | | label tab |
| `/animbg on\|off` | | animasi latar |
| `/dim <n>` `/blur <n>` | 0-0.9, 0-40 | khusus foto latar |
| `/speed <n>` `/brightness <n>` | 30-200, 20-200 (%) | partikel latar |
| `/textsize small\|medium\|large` | | setara 14/16/18 px |
| `/engine css\|canvas` | | hanya web; `canvas` = partikel interaktif |

## Utilitas

`/pack <nama>` · `/list [domain|pack]` · `/random` · `/reset` · `/export json|css|kotlin` · `/install native|css|css-first|semi` · `/help`

## Untuk AI

Satu perintah panjang boleh dipakai untuk menerapkan tampilan penuh. `/export kotlin` dan `/export css` menghasilkan
kode/atribut dari state saat ini; `/install <target>` mencetak rencana instal dari `registry/manifest.json`.
Hasil `parse()` berupa daftar aksi terstruktur (`set`, `say`, `ui`, `export`, `install`, `reset`, `random`) sehingga mudah diuji.

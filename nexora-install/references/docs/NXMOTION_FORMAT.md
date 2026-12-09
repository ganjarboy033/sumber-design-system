# NxMotion v1 (tiruan Lottie sederhana)

Format JSON kecil untuk animasi vektor. **Bukan** format Lottie dan tidak bisa membuka file dari After Effects/LottieFiles.
Cocok untuk ikon status, konfeti, loader, dan umpan balik UI yang ringan (≈1-3 KB per animasi, tanpa dependency).
Butuh Lottie asli? Pakai library `lottie-compose` / `lottie-web` terpisah; kit ini tidak menggantikannya.

```json
{"nx":1,"name":"heart-pop","w":100,"h":100,"dur":900,"loop":false,"ease":"out",
 "layers":[{"shape":"heart","fill":"#FF4D79","x":50,"y":50,"size":34,
            "scale":[[0,0],[260,1.3],[420,0.92],[560,1]],"rotate":[[0,-14],[560,0]],"ease":"outBack"}]}
```

- Kanvas `w`×`h` satuan (bebas), dirender menyesuaikan ukuran view. `dur` milidetik. `loop` mengulang.
- `layers` digambar berurutan (yang akhir di atas). Properti per layer:
  - `shape`: `circle ring rect round star sparkle heart drop petal triangle check cross arrow`
  - `size` (diameter/sisi), `radius` & `aspect` (rect/round), `points` (star), `stroke` (tebal garis), `delay` (ms)
  - `fill` / `stroke_color`: `#hex`, atau token tema `accent text muted c1 c2 c3` (mengikuti tema aktif)
  - dapat dianimasi: `x y scale rotate(derajat) opacity trim(0..1, menggambar garis check/cross/arrow)`
    — angka tunggal = konstan; `[[ms,nilai],...]` = keyframe
  - `ease`: `linear in out inOut outBack outBounce` (per layer menimpa default animasi)
- Akses: web `NX.motion.play(canvas, 'heart-pop')`; native `NxMotionPlayer(NxMotion.fromAsset(ctx, "heart-pop"))`.
- Hormati "reduce motion": web & native menampilkan bingkai statis bila gerak dimatikan.
- Tambah animasi: edit `tools/data_lottie.py` lalu `python3 tools/generate.py`, atau tulis JSON manual di `lottie/`.

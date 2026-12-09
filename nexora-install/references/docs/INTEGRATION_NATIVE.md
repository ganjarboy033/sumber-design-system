# Integrasi native (Compose)

Package bawaan: `com.nexoracloud.app.ui.*`. Sesuaikan `package`/`import` bila proyek Anda berbeda (cari-ganti satu kali).
Butuh Kotlin 1.9+ (memakai `Enum.entries`; di Kotlin lama ganti dengan `values()`), Compose Material3, Material Icons Extended,
`androidx.activity:activity-compose` (Photo Picker). Tidak ada library Lottie/Coil yang dibutuhkan.

## Langkah

1. Salin `src/ui/**` dan `lottie/*.json` → `app/src/main/assets/lottie/`.
2. Jangan edit file bertanda GENERATED (`ThemeIds.kt`, `ThemesExtra.kt`, `PresetEnums.kt`, `NxRegistry.kt`); ubah sumbernya di `tools/` lalu generate ulang.
3. Pasang di root:
   ```kotlin
   val store = remember { NxThemeStore(applicationContext) }
   NexoraTheme(store) {
       Box(Modifier.fillMaxSize()) {
           NexoraBackground()          // pengganti MeshBackground(): ikut /bg dan motif tema
           AppContent()
       }
   }
   ```
4. Foto latar: `val pick = rememberBackgroundPhotoPicker(store)` lalu `NxCommandBar(store, onPickPhoto = pick)`.
5. Layar lama tidak perlu diubah: `GlassSurface`, `FloatingNav`, `PrimaryButton` memakai token yang sama dan otomatis mengikuti
   `/surface`, `/tab`, `/corner`, `/glass`. Komponen baru: `NxTabBar`, `NxLoader`, `NxMotionPlayer`, `ParticleLayer`.

## Jika sudah punya `SettingsStore`

`NexoraTheme` kini menerima `ThemeSettings` (bukan `SettingsStore`). Cukup:
```kotlin
class SettingsStore(...) : ThemeSettings {
    override var themeId by mutableStateOf(...); private set   // tambahkan "override" pada 7 properti lama
    ...
}
```
Properti v2 punya nilai bawaan, jadi tidak wajib diimplementasi. Atau pakai `NxThemeStore` langsung dan hapus yang lama.
Catatan: `UiThemeId` kini punya 39 entri; nilai tersimpan lama (nama enum) tetap valid.

## Mode semi (WebView)

Muat halaman dari `assets/web/` (WebViewAssetLoader) berisi `css/nexora.css`, lalu
`webView.webViewClient = NexoraWebBridge.client(store)` atau `NexoraWebBridgeEffect(webView, store)`.
Bridge hanya menyuntik slug enum dan angka. Jangan aktifkan akses `file://` atau `addJavascriptInterface` untuk URL tak tepercaya.

## Yang berbeda dari web

- Level kaca hanya mengatur alpha (tanpa blur sungguhan). `/engine` tidak berlaku (partikel native selalu Canvas).
- Teks di atas aksen memakai `onAccent` (otomatis gelap/terang). Kit asli memakai putih tetap, yang kurang terbaca pada aksen terang mode gelap.
- Font kustom: `NxFonts.register(FontStyleId.DISPLAY, FontFamily(Font(R.font.outfit)))`.

## Uji sebelum merilis

Buka `ThemeGalleryScreen(store)`: coba semua tema × terang/gelap, setiap surface/tab/loader, `/bg photo`, motion Off, font scale besar.

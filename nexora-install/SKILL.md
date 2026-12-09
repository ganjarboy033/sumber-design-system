---
name: nexora-install
description: Full integration of the Nexora Theme Kit (v2) into an Android Compose or web project so the complete slash-command system works inside the app. Handles install native, install css, install css-first, install semi. Use when the user says "install nexora", "pasang tema nexora", "integrasikan theme kit lengkap", "tambah NexoraTheme", "install theme kit", or wants the whole kit (not just one-off tokens). For single theme/tab/surface requests prefer nexora-theme.
---

# nexora-install

Install and wire the **Nexora Theme Kit v2** into the user's project.

The kit provides:
- 39 themes (core, galaxy, cute, nusantara, fruit, transparent, other, mori)
- Surfaces, tabs, corners, backgrounds, loaders, Lottie-style NxMotion
- Unified slash-command system (`/theme`, `/surface`, `/tab`, `/pack`, etc.)
- Single source of truth that generates Kotlin (Compose), CSS, and JS

## Sources of truth

- Kit root (user usually provides zip or folder) — `nexora-theme-kit-v2/`
- Key docs also live in this skill:
  - `references/README.md`
  - `references/docs/INTEGRATION_NATIVE.md`
  - `references/docs/SLASH_COMMANDS.md`
  - `references/docs/CATALOG.md`

If the user uploaded a zip, extract it first and work from the extracted folder.

## Supported install targets

| Target | Trigger | What gets installed |
|--------|---------|---------------------|
| Android native (Compose) | install native | `src/ui/**` + `lottie/*.json` → assets |
| CSS only | install css | `css/nexora.css` + data attributes |
| CSS-first (JS optional) | install css-first | CSS + `js/nexora*.js` |
| Semi / hybrid | install semi | Native + WebView bridge |

Always confirm the target with the user if ambiguous.

## Rules

1. Never invent theme data. All theme/preset IDs and values come from the kit's `registry/` or generated files.
2. Do not edit GENERATED files by hand. Files marked GENERATED (`ThemeIds.kt`, `ThemesExtra.kt`, `PresetEnums.kt`, `NxRegistry.kt`) must be regenerated via `python3 tools/generate.py`.
3. Package name. Default package is `com.nexoracloud.app.ui.*`. Search-and-replace once if the user's project uses a different package.
4. No extra heavy dependencies. The kit needs only Compose Material3 + Material Icons Extended + activity-compose (for photo picker). No Lottie or Coil required.
5. Keep the slash command surface. After install, the project should support the same `/theme`, `/surface`, `/tab`, `/pack`, `/list`, `/export`, `/reset` commands described in `SLASH_COMMANDS.md`.

## Workflow

### 1. Detect / extract the kit

- If the user gave a zip → extract it.
- Confirm the folder contains `src/ui/`, `registry/`, `tools/`, `lottie/`, `docs/`.

### 2. Choose install mode

Ask (or infer):
- Native Compose Android app?
- Pure web / static site?
- Hybrid (Compose + WebView)?

### 3. Native Compose install

Follow `references/docs/INTEGRATION_NATIVE.md` closely:

1. Copy `src/ui/**` into the app module (usually `app/src/main/java/.../ui/` or equivalent).
2. Copy `lottie/*.json` → `app/src/main/assets/lottie/`.
3. At the root of the Compose tree:

```kotlin
val store = remember { NxThemeStore(applicationContext) }
NexoraTheme(store) {
    Box(Modifier.fillMaxSize()) {
        NexoraBackground()          // respects /bg and theme motif
        AppContent()
    }
}
```

4. Photo background picker:

```kotlin
val pick = rememberBackgroundPhotoPicker(store)
NxCommandBar(store, onPickPhoto = pick)
```

5. Existing screens that already use `GlassSurface`, `FloatingNav`, `PrimaryButton` etc. will automatically follow `/surface`, `/tab`, `/corner`, `/glass` once the theme store is active.

6. If the project already has a `SettingsStore`, make it implement `ThemeSettings` (add `override` on the relevant properties) or migrate fully to `NxThemeStore`.

### 4. Web / CSS install

- install css → drop `css/nexora.css` and use the data attributes.
- install css-first → also include the JS modules from `js/`.
- Point the user to `demo/index.html` as the reference playground.

### 5. Verify

After install, tell the user to:
- Open `ThemeGalleryScreen(store)` (native) or `demo/index.html` (web).
- Try at least: `/theme kosmik dark`, `/surface 3d`, `/tab material you`, `/pack galaxy-night`, `/bg photo`.

### 6. Output

When finished, write a short `nexora/install-report.md` in the project (or just report in chat) listing:
- What was copied
- Package name used
- Any files the user still needs to edit manually
- Next recommended commands (`/theme ...`, `/pack ...`)

## Adding new themes later

Point the user to:

1. Edit `tools/data_themes.py` (add a `T(...)` entry).
2. Run `python3 tools/generate.py`.
3. Copy the regenerated Kotlin files.
4. New theme is immediately available as `/theme <id>`.

Same pattern for surfaces, tabs, loaders, packs via `tools/data_presets.py` (but new visual styles also need CSS/Kotlin implementation).

## Related future modules

This skill is the entry point. Later modules can be added as separate skills:
- nexora-theme — create / tweak / export themes
- nexora-pack — apply and author full packs
- nexora-component — deep integration of specific components (NxTabBar, loaders, particles…)

When the user asks for those capabilities, either use this skill or create the dedicated skill.

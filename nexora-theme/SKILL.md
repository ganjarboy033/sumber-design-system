---
name: nexora-theme
description: Pulls themes, surfaces, tabs, corners, loaders, backgrounds, packs and other design tokens from the Nexora Theme Kit into any project via slash commands. Use when the user says /theme, /pack, /surface, /tab, /corner, /loader, /bg, "ganti tema", "pakai tema kosmik", "ambil model tab", "pakai surface 3d", "butuh loader ig ring", "export theme", or wants any visual style from the Nexora kit applied to their current project.
---

# nexora-theme

This skill treats the **Nexora Theme Kit v2** as a reusable design system source.

When the user asks for a theme, tab style, surface, loader, pack, etc., pull the correct tokens / Compose code / CSS from the kit and integrate it into **whatever project is currently open**. This is not limited to building one specific APK.

## Source of truth

- Kit location (prefer the one the user uploaded or previously extracted): `nexora-theme-kit-v2/`
- Catalog & commands: `references/CATALOG.md`, `references/SLASH_COMMANDS.md`
- Registry JSON (for precise values): `registry/themes.json`, `registry/surface.json`, `registry/tab.json`, `registry/packs.json`, etc.

If the kit is not present in the workspace, ask the user for the zip or re-extract from `/home/workdir/attachments/nexora-theme-kit-v2.zip`.

## What can be pulled

| Domain | Example commands | What you deliver |
|--------|------------------|------------------|
| Theme | `/theme kosmik dark`, `/tema sakura` | Color tokens, Material 3 ColorScheme, Compose theme wrapper or CSS variables |
| Surface | `/surface 3d`, `/surface glass` | Card / surface styling (GlassSurface, elevation, border, etc.) |
| Tab | `/tab material you`, `/tab island` | Tab bar component style (NxTabBar variants) |
| Corner | `/corner pill` | Shape / radius tokens |
| Background | `/bg galaxy`, `/bg photo` | Background composable or CSS (mesh, particles, photo) |
| Loader | `/loader ig ring` | Loader component |
| Lottie / Motion | `/lottie confetti` | NxMotion player or animation JSON |
| Pack | `/pack galaxy-night`, `/pack cute-pop` | Full combination of the above |
| Free values | `/accent #ff4081`, `/radius 28`, `/alpha 40%` | Single token overrides |

Indonesian aliases are supported (`/tema`, `/kartu`, `/latar`, `/sudut`, `/huruf`).

Commands can be chained: `/theme cute /tab island /corner pill /surface clay`

## Rules

1. **Never invent values.** Always look up the real data from the kit's registry or generated files.
2. Deliver **ready-to-use code** for the target stack the user is working in (Compose Kotlin preferred, CSS/JS if they are on web).
3. If the kit is not yet integrated into the project, first offer a minimal install (see `nexora-install`) or just inject the needed tokens/components.
4. Prefer small, surgical integration: give only the tokens or components the user asked for, not the entire kit, unless they request full install.
5. Respect contrast rules already baked into the kit (text ≥ 7:1, muted ≥ 4.5:1).

## Workflow

### 1. Resolve the request

Parse the slash command or natural language request into one or more domains + values.

Examples:
- "pakai tema kosmik gelap" → `/theme kosmik dark`
- "butuh model tab material you" → `/tab material you`
- "ambil surface 3d dan corner pill" → `/surface 3d /corner pill`

### 2. Look up the data

- Read the relevant file under `registry/` or the catalog.
- For full packs, expand the pack definition into its individual settings.

### 3. Deliver integration code

Depending on the current project:

**Compose / Kotlin**
- ColorScheme / theme tokens
- Ready-to-paste composable (e.g. `NxTabBar` usage, `GlassSurface`, background)
- Or a small `NexoraTheme` + `NxThemeStore` snippet if they want the full runtime

**Web / CSS**
- CSS custom properties
- data-nx-* attributes
- Optional JS snippet

**Just tokens**
- JSON or a clean table of colors, radii, elevations, etc.

### 4. Optional full install

If the user later says they want the whole slash-command system inside the app, hand off to `nexora-install`.

## Creating new entries

If the user wants a brand-new theme that does not exist yet:

1. Add a `T(...)` entry in `tools/data_themes.py`.
2. Run `python3 tools/generate.py`.
3. Copy the regenerated files.
4. The new theme becomes available as `/theme <id>`.

Same idea for new surfaces / tabs / packs (data + visual implementation).

## Related

- `nexora-install` — full integration of the kit (native / css / semi) when the user wants the complete system, not just one-off tokens.

# Plan & Open Items

A working tracker for the Scootr Playnite desktop theme — what's still open, what order the remaining work goes in, and a log of completed passes. For user-facing information (installation, supported add-ons, fonts) see [`README.md`](./README.md).

---

## Open Items — Needs Jeremy's Input

Nothing here blocks the next build step. These are things only Jeremy can decide, supply, or see.

- [ ] **Confirm bundled fonts actually render.** Select Scootr in Playnite and check that body text is Instrument Sans, not Segoe UI. The `/Fonts/#Family` folder-form URI is standard WPF and Playnite's own file-scoped variant demonstrably works, but the folder form is unverified in Playnite's loading context. If type looks wrong this is a one-line fix — say so.
- [x] **Letter-spacing approach** — resolved, and not the way it was first proposed. An attached behaviour was recommended, but **themes cannot ship assemblies** (see *Design constraints*), so behaviours, code-behind, and custom converters are all unavailable. Pre-spaced literal strings are the only dependency-free option. This turns out to be sufficient rather than merely tolerable: every tracked label in the design is a static authored string (`THE BLUEPRINT`, `OVERALL SCORE`, section headings), and no bound/dynamic text carries tracking. Nothing is lost.
- [ ] **Steam Reviews Viewer source name.** Helium refers to this add-on as "Review Viewer"; the extension collection calls it "Steam Reviews Viewer". The `SourceName_ElementName` prefix must match exactly. Easiest confirmation is from a Playnite install with it enabled.
- [ ] **Grain overlay tile.** `.grain-overlay` uses an SVG `fractalNoise` filter with `mix-blend-mode: overlay`, neither of which WPF has. Plan is a pre-rendered seamless noise PNG applied as a tiled `ImageBrush` at low opacity. It will read flatter than the web version — worth a look before it goes everywhere.

---

## Environment

Playnite **10.56**, desktop `ThemeApiVersion` **2.9.0**, SDK **6.16.0**. Confirmed on Jeremy's machine, not inferred.

Development happens on Windows; the repo is junctioned into Playnite's theme directory so Blend sees the canonical path and git sees the repo:

```
C:\Users\<user>\AppData\Local\Playnite\Themes\Desktop\Scootr
  -> junction -> C:\dev\scootr-playnite\theme
```

Note this install keeps its data under `LOCALAPPDATA`, not `APPDATA\Roaming`.

**Removing that junction:** use `cmd /c rmdir "<path>"`, which deletes the link only. `Remove-Item -Recurse` recurses *through* a junction in Windows PowerShell 5.1 and will delete the repo's contents.

**Verification is Windows-only.** No automated tests exist — WPF themes are verified by looking at them. Nothing about rendering, fonts, or contrast can be confirmed from a Linux session.

---

## Design constraints

The substance of the work is translating scootr.ca's CSS design system into WPF. Six features have no WPF equivalent:

| scootr feature | WPF reality | Approach |
|---|---|---|
| OKLCH colours | sRGB hex only | Pre-converted in `Constants.xaml` |
| Variable fonts | Renders default instance only | Static instances bundled in `theme/Fonts/` |
| `letter-spacing: 0.28em` | No such property | Pre-spaced literal strings — every tracked label is static |
| `.grain-overlay` (SVG filter + blend mode) | Neither exists | Tiled noise PNG; will read flatter |
| `.btn-shard` `clip-path` | No clip-path | `ControlTemplate` over a stretched `PathGeometry` |
| `backdrop-blur-md` | Unavailable to themes | Dropped; flat opaque `base-100` |

Translating cleanly: `.text-gradient` → `LinearGradientBrush` as `Foreground`; `.glow-*` → `DropShadowEffect` with `ShadowDepth="0"` (sparingly — real render cost); `.card-glow` → `Border` with a 2px left `BorderBrush` on `IsMouseOver`.

**Contrast floor.** Muted text sits at `#818384`. That is a computed WCAG AA threshold against this theme's near-black surfaces, not a preference — `STYLE.md` documents a previously shipped sitewide failure here. Nothing readable goes below it.

**Typography split.** Mono for anything machine-stated (numerals, units, eyebrow labels, metadata labels); sans for anything human-written; display for headline moments only. Mono earns its place on stat rows specifically — tabular figures keep GameActivity, HowLongToBeat, and Steam player counts aligned.

> ⚠️ **Themes cannot ship assemblies.** Playnite's docs are explicit that third-party assemblies can't be distributed inside a `.pthm`. That rules out code-behind, attached behaviours, and custom `IValueConverter`s — **everything must be pure XAML**. Where logic seems unavoidable, the options are a static-markup workaround, a converter borrowed from an installed add-on such as ThemeExtras (which makes that add-on a hard dependency), or dropping the effect. `Theme.csproj`/`Theme.sln` in the scaffold are for Blend design-time only and compile nothing into the theme.

**Never rename `PART_`-prefixed elements.** That prefix is how the theme engine identifies a control's function; renaming silently disables wired-up behaviour.

**Ship only overridden files.** Playnite falls back to its built-in defaults for files a theme doesn't provide, so users keep receiving upstream fixes to everything untouched.

> ⚠️ **`Constants.xaml` is the exception to that rule.** Fallback is per *file*, not per *key* — every key present in the stock file must be redefined or it is lost theme-wide. Currently all 54, plus 27 theme-specific additions.

---

## Build order

### 1. Core theme — next up

`DerivedStyles/` and `DefaultControls/` before `Views/`, since views consume them.

1. `TextBlockGameScore.xaml` ← the Blueprint block. Gold ★/☆, gradient overall score, mono row labels. Near-direct port from an existing component.
2. `PlayButton.xaml` ← `.btn-shard`. Beveled clip, shimmer sweep. The signature shape.
3. `GridViewItemTemplate.xaml` ← `.card-glow` + `.card-contained`.
4. `SidebarItem.xaml` ← active-nav `bg-primary/10` tint.
5. `TopPanel.xaml` ← sticky header, minus `backdrop-blur`.
6. `DetailsViewGameOverview.xaml` ← lab-post-page pattern: header band → featured image → prose → metadata.
7. `DescriptionView.html` + `HtmlTextView.xaml` ← real CSS; `.prose` rules port ~1:1.
8. `FilterPanelView.xaml` ← lab category-filter pills.
9. Scrollbars, tooltips, progress bars — thin scrollbars, `base-200` fill + `base-300` border, green progress.

`DefaultControls/` changes have wide blast radius; a scrollbar tweak surfaces in places you didn't intend. Sweep grid/list/details, sidebar, filter panel, settings dialogs, and the description pane after each round.

### 2. Add-on integration

Only after the core theme reads correctly on its own.

**Mechanism.** Add-ons expose controls the theme embeds as `<ContentControl x:Name="SourceName_ElementName" />`; Playnite resolves them at runtime and they resolve to nothing when the add-on is absent. Install state is conditioned with `{PluginStatus Plugin=<AddonId>, Status=Installed}`, which auto-converts on a `Visibility` property.

Put `PluginStatus` on the *wrapper* around each section so authored chrome — headers, dividers, eyebrow labels, padding — collapses with the control rather than leaving an orphaned heading. Size containing panels `Auto` so nothing leaves a gap.

`PluginStatus` does **not** cover installed-but-empty (fresh import, unscanned achievements, a non-Steam game in a Steam panel). That needs a `DataTrigger` on a null/zero-count binding. **Every section has three states, not two.**

**Order** — each step lands before anything depending on its layout:

1. **ThemeExtras** — support library others draw converters and elements from; carries its own `themeExtras.yaml`.
2. **ExtraMetadataLoader** — changes card layout, so it precedes finalizing cards.
3. **DuplicateHider** + **LibraryManagement** — both icon rows on the same card surfaces; building them apart yields two glyph vocabularies.
4. **Achievements panel**, then **GameActivity** + **HowLongToBeat** together (one shared stat-row idiom).
5. **Steam News and Players Viewer** + **Steam Reviews Viewer** — one Steam-conditional band, so a GOG or emulated game drops all three cleanly.
6. **ThemeModifier** key audit — confirm its keys still resolve after our overrides.
7. **ThemeOptions presets** last, once the palette has stopped moving.

**LibraryManagement** (source name `LibraryManagement`) — both controls **require an explicit `Height`**:

```xml
<ContentControl x:Name="LibraryManagement_PluginFeaturesIconList" Height="..." />
<ContentControl x:Name="LibraryManagement_PluginAgeRating" Height="..." />
```

It also exposes `DataList` (`IconBitmapImage`, `NameAssociated`) if the stock icon list doesn't fit the card layout.

**DuplicateHider** — up to 10 `DuplicateHider_SourceSelector0–9` / `DuplicateHider_ContentControl0–9`; theme supplies `DuplicateHider_IconContentControlStyle`, `DuplicateHider_IconStackPanelStyle`, per-source icons keyed `DuplicateHider_SOURCENAME_Icon`, and `DuplicateHider_MaxNumberOfIcons`.

### 3. Achievements — one panel, two add-ons

Authored against **SuccessStory's** element names, which is also how **PlayniteAchievements** users are served: PA's Theme Migration converts a SuccessStory-supporting theme to consume PA's data. It only runs in that direction, so SuccessStory's naming is the correct target even though Jeremy runs PA. Confirmed working — PA's import already succeeded against FusionX on the same machine.

Consequences:

- **Stay migration-legible.** PA's migrator pattern-matches SuccessStory's standard element names. Keep `ContentControl` names and structure stock; push custom styling into styles and resources rather than restructuring markup.
- **Migration edits installed theme files** (backed up, revertable). Since a theme update replaces the directory wholesale, a migrated user loses it on every update and must re-run — documented in `README.md`.
- **Design for *limited* migration**, treating full-migration-only tooltip/click behaviour as a bonus.

SuccessStory's tracker carries real Steam problems ([crash with Steam Library Integration](https://github.com/Lacro59/playnite-successstory-plugin/issues/649), [sync breakage](https://github.com/Lacro59/playnite-successstory-plugin/issues/695)) — but only its *naming convention* is borrowed, never its runtime. It does not need to be installed.

### 4. Package

`Toolbox.exe pack <ThemeDirectory> <TargetFolder>` → `.pthm`. Install into a clean Playnite profile and confirm fonts and images still resolve. Submission to `PlayniteAddonDatabase` is a separate later decision, out of scope.

---

## Verification

Themes are verified by looking at them, on Windows.

1. **Load check** — Settings → Appearance → Scootr. A malformed `theme.yaml` means the theme never appears at all.
2. **Iterate** — edit XAML, restart Playnite. Or use Blend for Visual Studio **2019 or 2017** for live preview; 2022 is not supported.
3. **Contrast** — muted text at or above `#818384`.
4. **Regression sweep** — grid, list, details, sidebar, filter panel, settings dialogs, description pane.
5. **Fallback** — rename an overridden file, confirm Playnite falls back cleanly.
6. **Add-on tri-state** — installed+populated, not installed, installed+empty. Don't test eleven add-ons one at a time: check the details view once with everything installed and once with nothing, then isolate only what looks wrong. Force the empty state with a fresh import, an unscanned achievement set, and a non-Steam game.
7. **Achievements** — needs its own pass, since this machine runs PA against a SuccessStory-named theme. (a) PA installed, pre-migration: panel cleanly absent, not half-rendered. (b) Run migration: panel populates, styling survived. (c) Revert from PA settings: returns to (a). Step (c) proves the theme stays revertable for anyone switching trackers.
8. **Typography** — mono stat rows align vertically across GameActivity / HowLongToBeat / players-online; small tracked mono eyebrow labels clear the contrast floor.
9. **Package** — pack, install to a clean profile, confirm fonts and logo resolve.

---

## Completed

### Bundled fonts (`b28204e`, 2026-08)

The Toolbox scaffold revealed Playnite's own theme shipping `Fonts/icofont.ttf` and referencing it as `/Fonts/icofont.ttf#icofont` — theme-relative font URIs work, contrary to the docs' claim that custom fonts must be installed system-wide. Scootr now carries its own type; users install nothing.

Six static instances (~550KB, against icofont's 1MB): Instrument Sans 400/500, JetBrains Mono 400/700, Bricolage Grotesque 700/800. All SIL OFL, licenses included.

Generated from the Google Fonts variable sources with `fontTools`, since WPF renders only a variable font's default instance. Bricolage pinned at `opsz=24` for 20–30px headings rather than its 96pt poster-scale default. Name tables were normalised afterwards — instancing leaked the optical size into Bricolage's family and subfamily records (`"Bricolage Grotesque 24pt"`, subfamily `"24pt ExtraBold"`), which WPF cannot parse as a weight.

Also removed `Constants.toolbox.xaml` and moved `.gitignore` to the repo root, where its `theme/`-prefixed patterns actually match.

### Toolbox bootstrap (`f43740e`, 2026-08)

Scaffold generated on Windows with `Toolbox.exe new desktoptheme Scootr` and merged into `theme/`, preserving the hand-written `Constants.xaml`. 91 XAML files. Theme loads and is selectable in Playnite.

Toolbox's own `Constants.xaml` was kept temporarily for comparison: **the diff was empty** — 2.9.0 generates the same 54 keys the theme was authored against, none added or removed. The anticipated version churn did not materialise.

`theme.yaml` keeps Toolbox's GUID-suffixed `Id` (`Scootr_eff8ff8b-…`), which guarantees uniqueness and is the key Playnite uses to track per-theme state.

### Resource layer (`f996f0c`, 2026-08)

`theme/Constants.xaml` — full override of Playnite's defaults; all 54 upstream keys plus 27 additions (brand palette, surface ladder, gradient brushes, display font). Colours are sRGB conversions of the OKLCH design system; text tiers pre-blended against `base-100` since Playnite's constants are opaque.

Three deliberate deviations from the original mapping, commented in place:

- `GlyphColor`/`HoverColor` keep upstream's bright/dark pairing rather than collapsing to one green, which would flatten hover feedback.
- `BackgroundToneColor` uses `base-300` — it drives `TooltipBackgroundBrush`, and forest green tooltips looked wrong against monochrome surfaces.
- `PanelSeparatorColor` is opaque; upstream's 40% alpha over near-black is invisible.

`theme/options.yaml` + `theme/Presets/Accent/` — ThemeOptions presets for green (default), gold, mint. Presets shift the interactive accent role only; brand colours and semantic rating brushes stay fixed, so a positive rating stays green under every preset. Gold and mint fills are darkened from brand values so light text on them still passes contrast.

`Variables` are deliberately absent — a settings control no view reads yet would appear broken. They arrive with the views that consume them.

---

## Reference

- Playnite docs: [Themes intro](https://api.playnite.link/docs/tutorials/themes/introduction.html) · [Manual editing](https://api.playnite.link/docs/tutorials/themes/manualEditing.html) · [Referencing theme files](https://api.playnite.link/docs/tutorials/themes/various.html) · [Extension elements in themes](https://api.playnite.link/docs/tutorials/themes/extensionIntegration.html) · [Custom UI integration](https://api.playnite.link/docs/tutorials/extensions/customUiIntegration.html)
- [Playnite default desktop theme source](https://github.com/JosefNemec/Playnite/tree/master/source/Playnite.DesktopApp/Themes/Desktop/Default)
- Reference themes shipping add-on integration: [Helium](https://github.com/darklinkpower/Helium) (closest — supports nearly this exact set) · [Harmony](https://github.com/darklinkpower/Harmony) · [DefaultExtend](https://github.com/Lacro59/playnite-defaultextend-theme) · [eMixedNite](https://github.com/eminaguil/eMixedNite)
- Brand source: `scootr-astro` — `STYLE.md`, `src/styles/global.css` (read-only input; nothing writes back)

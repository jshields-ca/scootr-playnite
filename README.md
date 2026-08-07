# Scootr

A [Playnite](https://playnite.link/) **Desktop mode** theme carrying the [scootr.ca](https://scootr.ca) design system — near-black surfaces, a green/gold/mint accent palette, and a deliberate sans/mono split — into your game library.

> **Status: pre-alpha. Not installable yet.**
> The theme manifest and view XAML have not been generated. What exists today is the
> resource layer (`theme/Constants.xaml`), the ThemeOptions presets, and this document.
> Playnite will not list this theme until `theme/theme.yaml` exists.

## Requirements

- **Playnite 10.x, Desktop mode.** Fullscreen mode is a separate theme and is not covered here.
- No add-on is required. Every integration listed below degrades to nothing when its add-on is absent.

## Fonts

**Nothing to install.** The theme bundles its own fonts in `theme/Fonts/` and references them by theme-relative URI — the same mechanism Playnite's default theme uses for its `icofont.ttf`.

| Role | Family | Bundled cuts |
|---|---|---|
| UI / body | [Instrument Sans](https://fonts.google.com/specimen/Instrument+Sans) | Regular (400), Medium (500) |
| Numerals, labels, metadata | [JetBrains Mono](https://www.jetbrains.com/lp/mono/) | Regular (400), Bold (700) |
| Display headings | [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque) | Bold (700), ExtraBold (800) |

All three are [SIL Open Font License](https://openfontlicense.org/) — redistribution is permitted, and each license ships alongside its font in `theme/Fonts/`.

WPF ignores OpenType variable axes, rendering only a variable font's default instance, so these are **static instances** generated from the variable sources with `fontTools`. Bricolage Grotesque was instanced at `opsz=24` to match the 20–30px heading range rather than its 96pt poster-scale default.

Every family also declares a fallback chain (installed copy → system face), so the theme stays legible even if the bundled files fail to resolve.

### The sans/mono split

Type assignment is a rule, not decoration:

- **Mono** — anything machine-stated: numerals and units (playtime, completion times, player counts, achievement counts, dates, percentages), section/eyebrow labels, metadata field labels. Tabular figures are what keep the stat rows vertically aligned.
- **Sans** — anything human-written: titles, descriptions, reviews, news bodies, menus, buttons, settings.
- **Display** — headline moments only: the details-view game title, empty-state headings, the sidebar wordmark.

## Installation

Once packaged: download the `.pthm` and open it with Playnite, or drop it into
`%AppData%\Playnite\Themes\Desktop\`. Then **Settings → Appearance → Theme → Scootr**.

## Supported add-ons

All optional. Sections whose add-on is not installed collapse completely — no orphaned headers, labels, or gaps.

| Add-on | Author | What it adds |
|---|---|---|
| [Extra Metadata Loader](https://github.com/darklinkpower/PlayniteExtensionsCollection) | darklinkpower | Clear logos on cards, video backgrounds |
| [ThemeExtras](https://github.com/felixkmh/ThemeExtras-for-Playnite) | felixkmh | Support library: extra controls, converters, cover banners |
| [SuccessStory](https://github.com/Lacro59/playnite-successstory-plugin) *or* [PlayniteAchievements](https://github.com/justin-delano/PlayniteAchievements) | Lacro59 / justin-delano | Achievements panel — see below |
| [GameActivity](https://github.com/Lacro59/playnite-gameactivity-plugin) | Lacro59 | Playtime and session statistics |
| [HowLongToBeat](https://github.com/Lacro59/playnite-howlongtobeat-plugin) | Lacro59 | Completion-time estimates |
| [DuplicateHider](https://github.com/felixkmh/DuplicateHider) | felixkmh | Per-source icons for duplicate copies |
| [Library Management](https://github.com/Lacro59/playnite-librarymanagement-plugin) | Lacro59 | Feature and age-rating icons |
| [Steam News and Players Viewer](https://github.com/darklinkpower/PlayniteExtensionsCollection) | darklinkpower | Steam news list, live players-online counter |
| [Steam Reviews Viewer](https://github.com/darklinkpower/PlayniteExtensionsCollection) | darklinkpower | Steam reviews, trailers, review video |
| [ThemeOptions](https://github.com/ashpynov/ThemeOptions) | ashpynov | Accent presets — see below |
| [ThemeModifier](https://github.com/Lacro59/playnite-thememodifier-plugin) | Lacro59 | Per-key colour overrides — see below |

The three Steam surfaces share one conditional band, so a GOG or emulated game drops all of them together rather than leaving ragged spacing.

## Customization

### Accent presets (ThemeOptions)

Install ThemeOptions and pick **Green** (default), **Gold**, or **Mint**. Each shifts the interactive accent role only — brand colours and semantic ratings stay fixed, so a positive rating stays green under every preset.

Presets live in `theme/options.yaml` and `theme/Presets/Accent/`.

### Per-key overrides (ThemeModifier)

ThemeModifier writes the same resource keys ThemeOptions does. They are meant to **layer**, in this order:

1. **ThemeOptions preset** — the curated starting point.
2. **ThemeModifier** — your per-key adjustments on top.

Applying them in the other order, or expecting a preset change to survive a ThemeModifier override, will produce results that look like a bug. Pick a preset first, then adjust.

### A note on contrast

Muted text sits at `#818384`. That is a computed WCAG AA floor against this theme's near-black surfaces, not a stylistic preference — if you darken text via ThemeModifier, going below it will fail AA.

## Achievements: SuccessStory and PlayniteAchievements

The achievements panel is authored against **SuccessStory's** element names. That is also how **PlayniteAchievements** users are served, because PA ships a **Theme Migration** that converts a SuccessStory-supporting theme to consume PA's data. The conversion only runs in that direction, which is why SuccessStory's naming is the target.

**If you use PlayniteAchievements:** install PA, then run its Theme Migration against Scootr. You do not need SuccessStory installed at all.

> **⚠️ Re-run the migration after every theme update.**
> A Playnite theme update replaces the theme directory wholesale, which discards
> the migration's edits. The achievements panel going blank after an update is
> expected — re-run Theme Migration from PA's settings to restore it. PA keeps a
> backup and the migration is revertable.

The panel is designed to be correct under PA's *limited* migration and merely better under *full* migration, so nothing depends on full-migration-only behaviour.

## Development

Playnite themes are WPF/XAML — no compiled code. The design system is translated from `scootr-astro` (`STYLE.md`, `src/styles/global.css`); several CSS features have no WPF equivalent (OKLCH, `letter-spacing`, `clip-path`, blend modes, backdrop blur) and are approximated or dropped.

`theme/Constants.xaml` is the highest-leverage file — colours, fonts, and radii that everything downstream references. Note that Playnite falls back to its built-in defaults **per file, not per key**, so every key in the stock `Constants.xaml` must be redefined there or it is lost.

Building and packaging require Windows:

```cmd
Toolbox.exe new desktoptheme Scootr
Toolbox.exe pack <ThemeDirectory> <TargetFolder>
```

Blend for Visual Studio **2019 or 2017** gives live preview; 2022 is not supported.

## Credits

Add-on integrations follow conventions established by [Harmony](https://github.com/darklinkpower/Harmony), [Helium](https://github.com/darklinkpower/Helium), [DefaultExtend](https://github.com/Lacro59/playnite-defaultextend-theme), and [eMixedNite](https://github.com/eminaguil/eMixedNite).

## License

MIT — see [LICENSE](LICENSE).

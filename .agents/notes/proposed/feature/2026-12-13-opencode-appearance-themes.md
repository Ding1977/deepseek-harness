# Agent Note: OpenCode-compatible appearance settings and color themes for DSH

Status: proposed

English | [中文](2026-12-13-opencode-appearance-themes.zh.md)

## Problem

DSH's Web client exposes light/dark/system, three font roles, and per-role font sizes, but no palette theme. OpenCode exposes 47 named color themes and an Appearance page that combines scheme, theme, fonts, zoom, and reduced motion. Users who move between the products expect the same theme choices.

The current [`ui-theme`](../../../../packages/client/ui-theme/README.md) model conflates two axes. `preference` is both the light/dark/system choice and, for third-party themes, a theme id; `setTheme` writes only built-in preferences, and third-party theme ids do not cross the Host settings schema. A selected third-party theme therefore cannot survive a restart, cannot be known by the Host when it renders the index, and cannot agree across browser windows. Adding a palette picker on top would either lose persistence or introduce a second, competing theme store.

DSH's color system also differs from OpenCode's. DSH owns 135 semantic aliases over a static palette scale, documented in [Web styling](../../../../docs/web-styling.md); many aliases carry literal rgba values for borders, hovers, menus, syntax, JSON trees, and diffs. OpenCode themes provide eleven palette seeds plus per-token overrides and expect OpenCode's own derivation engine. Copying the seeds into DSH without a bridge would leave large parts of the interface on DSH blue.

The feature therefore needs a first-class palette axis, a documented OpenCode-to-DSH bridge, and a first-paint path that uses the same materialized tokens as the running client, while keeping the DSH default palette byte-for-byte unchanged.

## Proposal

Add a **theme family** dimension to `@deepseek-ai/dsh-client-ui-theme`:

- `preference` keeps its current meaning: `light | dark | system`.
- A new Host-backed `theme` setting stores a theme family id, default `dsh`.
- Built-in `dsh` is a family built from the existing `light` and `dark` definitions with empty token maps; selecting it changes nothing.
- Each OpenCode theme registers as two `ThemeDefinition`s sharing one `family`; the picker shows one row, and the runtime picks the variant for the resolved scheme.
- OpenCode theme data is vendored as JSON, materialized through one shared bridge, and used by both the Host index injection and the Client runtime.
- The first UI stage adds a Theme row to the existing Appearance group. A dedicated Appearance settings section, app-wide zoom, reduced-motion control, and custom theme import are separate stages.

The proposal is deliberately not a full OpenCode port. DSH keeps its component structure, typography, elevation, icons, and interaction; only color tokens change.

## Settings model and runtime

`ThemeSettings` gains `theme: string`, default `'dsh'`, bounded to 64 characters and persisted in the existing `ui-theme` namespace. The Host `Config` gains `theme: Volatile<string>`. Existing settings documents without the field remain valid because the schema default applies.

`ThemeDefinition` gains optional `name` and `family` metadata:

```ts
interface ThemeDefinition {
  id: string
  name?: string
  family?: string
  colorScheme: 'light' | 'dark'
  tokens: ThemeTokens
  icons?: IconReplacements
}
```

A missing `family` means the definition's own id, so all current third-party `register()` calls keep working. The runtime resolves the active definition in three steps:

1. Resolve `preference` to `light` or `dark`, using `prefers-color-scheme` for `system`.
2. Collect definitions whose `family ?? id` equals `themeId`.
3. Prefer the definition whose `colorScheme` matches the resolved scheme. If the family has only one definition, use it and let `active.colorScheme` follow that definition. If the family is absent, use the built-in `dsh` variant.

`ThemeSnapshot` gains `themeId: string`; `active`, `themes`, fonts, and revision keep their current shape. `themeId` reports the stored selection while `active` reports the effective definition, so a missing family leaves the stored id visible to the picker while rendering falls back to `dsh`. The picker derives families from `themes` by `family ?? id`, so no second registry is introduced.

The runtime exposes two writes:

```ts
setColorScheme(preference: ThemePreference): void
setTheme(themeId: string): void
```

`setColorScheme` writes `preference`; `setTheme` writes `theme` and rejects an id with no registered family, matching the current unknown-id behavior. For one release, `setTheme('light' | 'dark' | 'system')` routes to `setColorScheme` so existing callers and the current Appearance row keep working; new code uses the explicit methods. The upgrade guide records the split.

Writing either field shares the existing pending-write and adoption guard: a Host echo cannot revert a newer local choice, and the durable section is adopted once writes settle.

## Theme catalog and vendoring

The catalog lives in `ui-theme` because that package owns the color tokens. It has two parts:

- `themes/opencode/*.json`: the vendored OpenCode theme files with provenance and license.
- `src/theme-catalog.ts`: typed metadata and the `dsh` family, generated or checked from the vendored files.

The initial source is OpenCode Desktop 2.5.1: 46 theme JSON files plus the built-in `oc-2` default captured as a vendored JSON. A sync script records the source version or commit, validates every file against the accepted schema, and writes a generated catalog with a content hash per theme. A repository check fails when the vendored JSON and the generated catalog diverge. Theme ids are `opencode:<file.id>`, display names keep the OpenCode names, and `dsh` is always first. OpenCode's default `oc-2` theme is available as `opencode:oc-2`, not as the DSH default.

OpenCode distributes the theme definitions under its MIT license; the vendoring review records per-theme provenance where a theme derives from an upstream project, and the package's third-party notices name OpenCode and the pinned source. The feature does not fetch themes at runtime.

## OpenCode to DSH bridge

The bridge is one pure function:

```ts
materializeOpenCodeTheme(theme: OpenCodeThemeFile, scheme: 'light' | 'dark'): ThemeTokens
```

It merges three layers, later layers overriding earlier ones.

### Palette seeds to DSH static scales

The first layer rebuilds the DSH static palette from the OpenCode seeds. DSH aliases that reference `--dsw-static-*` then follow automatically.

| OpenCode seed | DSH static family | Intended use |
|---|---|---|
| `neutral` | `neutral-bluish-*`, `neutral-*` | background, layers, cards, menus, scrollbars |
| `ink` | neutral ramp endpoints, text and border anchors | primary text, inverse surfaces, borders |
| `interactive` | `deepseek-*`, `blue-*` | primary action, links, focus, selection |
| `primary` | accent and highlight steps | headings, emphasis, brand accents |
| `accent` | `violet-*` | done states, charts, decorative accents |
| `success` | `green-*` | success states and diff additions |
| `warning` | `amber-*` | warning states |
| `error` | `red-*` | error states and diff deletions |
| `info` | blue or cyan direction | informational states |
| `diffAdd`, `diffDelete` | diff fill, gutter, and marker aliases | code diffs |

The ramp uses DSH's existing step anchors and `color-mix(in oklab, ...)` expressions rather than adding a new color engine. Light and dark ramps anchor `neutral` at the background step and `ink` at the foreground step, so the existing `bg-base`/`label-primary` relationships hold. Alpha variants such as `green-500-a08` are generated from the same seed so literal alpha tokens do not remain on DSH green. Absolute anchors stay absolute: the presentation stage remains black and on-color labels remain white, re-pinned by the second layer rather than inherited from a themed neutral endpoint.

The bridge must not map OpenCode `primary` directly to `--dsw-alias-brand-primary`: DSH's `brand-primary` is a monochrome black/white brand token. OpenCode's action color is `interactive`; that seed maps to `brand-primary-new-color`, `link`, `state-business-*`, and primary button tokens.

### DSH literal alias patches

The second layer covers aliases that do not reference the static scale. These include `border-l1` through `border-l4`, interactive hover and active fills, masks, menu surfaces, hovercard, toast and tooltip surfaces, scrollbar colors, JSON tree colors, file diff fills, chart colors, and appearance-selected fills. It also re-pins `--dsw-alias-bg-presentation-stage` and `--dsw-alias-label-on-color` to their absolute black/white contract. Each patch is a named entry in the bridge, not an open-ended token pass, so a missing alias is a visible review item.

Menu material keeps the existing opacity and backdrop-filter contract; the theme changes its color, not its blur or elevation. Toast, tooltip, and hovercard surfaces stay dark in both palettes unless the theme's own override says otherwise.

### OpenCode overrides

The third layer maps explicit author intent:

- `text-strong`, `text-base`, `text-weak`, `text-weaker` to primary, secondary, tertiary, and caption labels.
- `border-weak-base`, `border-weaker-base` to the two weakest borders.
- `surface-base`, `surface-raised-base` to base and layer-1 backgrounds.
- `syntax-comment`, `syntax-keyword`, `syntax-string`, `syntax-primitive`, `syntax-property`, `syntax-type`, `syntax-constant` to the corresponding `--shiki-token-*` variables.
- `syntax-diff-add`, `syntax-diff-delete` to code diff aliases.

`v2Overrides` are not a second public token vocabulary. The bridge consumes only the few keys with a direct DSH counterpart, such as a contrast surface color; all other `v2-*` entries are ignored. Unknown override names are ignored, not injected as arbitrary CSS variables.

### Default identity and contrast

`materializeOpenCodeTheme` is never called for `dsh`; the `dsh` family uses empty token maps. A snapshot test asserts that selecting `dsh` produces no token overrides.

Every materialized light/dark pair passes contrast checks before it enters the catalog: primary and secondary labels on base and layer-1 backgrounds, state colors on their surfaces, and syntax colors on the code background. A theme that fails is excluded or its bridge entry is corrected; the check is not waived per theme.

## First paint and persistence

The Host knows the selected `theme` from its live settings. At index render time it looks up the family, materializes the variant for the current `preference`, and injects the token declarations into the head style:

- fixed `light` or `dark`: one `body { ... }` block for that variant;
- `system`: the light block plus a `@media (prefers-color-scheme: dark)` block for the dark variant.

The body bootstrap script writes `data-ds-theme-id` and toggles `data-ds-dark-theme` before the application module runs. The Client runtime reads `data-ds-theme-id`, initializes `themeId` from it, and materializes the same tokens; the first applied snapshot therefore matches the first paint instead of flashing the DSH palette.

Only the selected theme's tokens enter the index, not all 47. The Host caches materialized CSS by `(themeId, preference)`. An unknown or removed theme id falls back to `dsh`; the next accepted settings write replaces the stale id so the index and the Client converge.

Theme selection remains per authenticated browser, following the existing [Host-backed preference policy](../../implemented/bug-fix/2026-09-15-authenticated-browser-host-preferences.md). No new cross-device sync is introduced.

## Appearance settings UI

The first stage adds a `settings.general.item` row after the existing Appearance cards:

```text
Theme
Choose a color theme; the DSH default palette stays unchanged    ● ● ●  Dune  v
```

The row uses the theme store and the same locale seat as the other Appearance rows. Clicking it opens a `MenuSurface` with a search field and two groups: DSH and OpenCode. Each option shows a three-color swatch (background, foreground, accent) and the theme name. Selection applies immediately, writes `theme`, and closes the menu. Keyboard behavior includes arrow navigation, Enter, Escape, and type-ahead; the trigger exposes `aria-expanded` and the list exposes the active option.

The swatch for `system` uses the currently resolved scheme. The picker never reads `active.colorScheme` to choose the persisted value; it reads `themeId`. Empty search results show a short empty state. At viewport widths up to 767 CSS px the row stacks its title, description, and control vertically, matching the existing font rows.

A dedicated Appearance settings section, hover preview, and app-wide zoom are not part of the first stage. Hover preview can later reuse `ctx.theme.overrideTokens('theme-preview', { light, dark })`: the same materialized variants stack over the active theme, dispose on leave, and commit with `setTheme` on click. The existing overlay contract already supports this without a second preview state.

## Custom theme import

Custom OpenCode theme JSON is a follow-up, not part of the first release. The accepted path is a Host-owned directory or an explicit import action that normalizes, validates, and registers `user:<id>` families. Validation rejects files over 64 KiB, more than 256 token entries, non-color values, unresolved `var()` references, control characters, and CSS-injection sequences. Imported themes must also pass the same contrast gate. The bridge and catalog are designed so import adds a data source, not a second renderer.

## Compatibility and migration

- Existing `ui-theme` documents gain `theme = 'dsh'` through the schema default; no write is required at load.
- `setTheme('light' | 'dark' | 'system')` keeps working through the compatibility route; `setTheme(familyId)` selects a palette.
- Existing third-party `register()` definitions remain single-scheme families with empty optional metadata; their behavior is unchanged except that a selected id can now persist.
- No Session, tool, or wire format changes. The setting lives in the existing Host user-settings document.
- The implementation updates the package README, generated [config catalog](../../../../docs/config-catalog.md), and an upgrade guide entry for the `setTheme` split and the `theme` field.
- DSH default tokens are not edited. The default selection stays first in the picker and is the fallback for unknown ids.

## Alternatives considered

**A separate plugin with localStorage.** A new client plugin could register the OpenCode definitions and remember the selection in `localStorage`. This loses the Host settings boundary: two windows can disagree, a restart has no durable truth for index injection, and the first paint cannot know the theme. Rejected.

**Port OpenCode's full theme engine.** Copying the derivation engine would produce OpenCode's exact token values. It still needs a DSH mapping layer, adds a large block of third-party code to maintain, and makes DSH colors depend on an algorithm designed for another token system. The bridge keeps the seeds and author overrides but makes DSH's semantics explicit. Rejected.

**Map only the core aliases.** Changing background, text, primary, and state aliases is much smaller, but menus, hovers, code highlighting, JSON trees, and diffs would stay on DSH colors. A theme would look partially applied. Rejected as the target shape; it remains a possible fallback if the full bridge slips.

**Make OpenCode's default theme the DSH default.** This would satisfy the OpenCode look immediately but violates the requirement to keep the DSH palette and changes every existing user's first paint. Rejected.

**Theme CSS classes instead of token snapshots.** Per-theme stylesheets keyed by a body attribute are easy to author but bypass `ThemeSnapshot`, create a second color authority, and leave canvas, chart, and JavaScript consumers without a theme value. Rejected.

**A dedicated Appearance section in the first stage.** Moving the existing Appearance and font rows into a new section would match OpenCode's page sooner, but it is an information-architecture change independent of color themes. The first stage keeps the existing General group; the section move can ship with zoom and reduced motion. Rejected for this stage, not for the product.

## Acceptance criteria

- With no stored `theme`, the client renders the current DSH palette with zero token differences.
- Selecting `opencode:dune` changes backgrounds, text, borders, menus, hovers, code highlighting, JSON trees, and diffs in both schemes; the choice survives restart and a second window.
- In `system` mode, the same family switches between its light and dark variants when the OS scheme changes.
- The Host index contains the selected theme's tokens before the app script runs, and no first-paint flash of the DSH palette is observable.
- The picker lists `dsh` plus every OpenCode theme admitted by the contrast gate (up to 47), supports search and keyboard selection, and stacks correctly at narrow widths.
- Unknown or removed theme ids fall back to `dsh` without an exception.
- Every shipped theme passes the contrast checks; every materialized value passes the color and injection validator; a coverage test reports each `--dsw-alias-*` as static-backed, explicitly patched, or intentionally inherited, so a new alias cannot silently escape theming.
- The existing Appearance cards, font rows, and `setTheme` legacy calls keep working.
- `pnpm run verify-agent-note-format`, `pnpm run verify-translation-pairing`, the package's unit and Web snapshot tests, and the relevant documentation gates pass; the package README, config catalog, and upgrade guide are updated.

## Risks

**Fidelity.** DSH's semantic aliases and OpenCode's derived tokens cannot be made pixel-identical. The goal is recognizable theme identity under DSH's structure; representative themes need design review, and the proposal does not promise OpenCode screenshots.

**Token coverage.** A missed literal alias leaves one component on the DSH palette. The bridge keeps literal patches in one named table, and the default-theme snapshot prevents accidental global drift.

**Contrast.** Some palettes have low-contrast accent or state colors. The contrast gate can exclude a theme or force a bridge adjustment; shipping all 47 is conditional on passing it.

**First-paint payload.** The selected theme adds several kilobytes to each index response. Only one variant is serialized, the Host caches it, and no theme data is sent to clients that do not use it.

**Security.** User-imported themes are untrusted CSS input. The follow-up import path uses a strict color grammar, fixed token names, length and count limits, and no `url()`, `var()`, or declaration-breaking characters. The first release ships only vendored, reviewed JSON.

**Maintenance.** OpenCode can change its theme schema or theme set. Vendoring pins a version, the sync script validates and regenerates the catalog, and the repository check fails on unrecorded drift.

**API churn.** Separating `preference` from `theme` changes the meaning of `setTheme` for external callers. The compatibility route covers scheme ids for one release, and the upgrade guide names the new methods.

**Bundle and startup cost.** Eagerly materializing 47 families would add avoidable work. The catalog materializes the selected family on demand and caches by family and scheme; the picker needs only metadata and swatches.

## Delivery stages

1. **Model and runtime:** `theme` setting, family metadata, resolution, persistence, first-paint argument, compatibility route, default-identity test.
2. **Bridge and catalog:** vendored OpenCode 2.5.1 themes, sync and check script, materializer, contrast and injection tests, the `dsh` identity.
3. **Picker and first paint:** Theme row, search, swatches, locale keys, Host index injection, snapshot and visual coverage for a small representative set.
4. **Full catalog:** all 47 themes, search polish, design review, upgrade guide.
5. **Deferred appearance work:** app-wide zoom, explicit reduced-motion control, dedicated Appearance section, custom theme import.

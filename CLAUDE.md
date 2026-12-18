# rgb.monster

Marketing site for RGB Monster. Nuxt 4, SSG-only, content managed in Storyblok, show data pulled from
the Confirmed Show API.

## Commands

- `npm run dev` — local dev server over HTTPS (mkcert, certs in `.cert/`).
- `npm run build` — bundles and pre-renders into `.output/public` (symlinked as `dist/`).
- `npx nuxi prepare` — regenerates typings and the build-time JSON caches in `app/generated/`.
- `npm run lint` / `npm run lint:fix`.

Deploys happen on `git push` (Netlify runs `npm run generate`), and Storyblok publish webhooks trigger
rebuilds too. `vercel.json` is not used. `.env` (and Netlify) need `STORYBLOK_DELIVERY_API_TOKEN` (the preview
token) and `STORYBLOK_PUBLIC_TOKEN`; a production build throws without the public one. `STORYBLOK_REGION`
is optional, default `eu`.

**Storyblok tokens and previews.** Public pages fetch `published` with the public token (the
`storyblok.accessToken` in `nuxt.config.ts`); dev overrides it with the preview token via `$development`
and fetches `draft`. The Storyblok editor's production preview is `app/pages/_preview/[...slug].vue`:
client-only (`routeRules`), served from `200.html` by a Netlify redirect, noindex, fetching drafts with
`__STORYBLOK_PREVIEW_TOKEN__`, which Vite `define` inlines. `manualChunks` keeps that page out of
`app-bundle` so the preview token stays in its own chunk; don't reference the define anywhere else.
Netlify is on the free tier: no functions, keep the site static.

The README is the human-facing guide, including the full walkthrough of media uploads and how to fix
them. Keep both files in step when something changes.

## External pieces

- **Confirmed** (the showtime repo, `~/code/showtime`) serves show types and shows (`DATA_SOURCES` in
  `nuxt.config.ts`) and takes mailing list signups (`Mailinglist.vue` → `POST /api/mailinglist`, which
  adds the person to Bento). `app/utils.js:serverUrl` points at `confirmed.show`, or at
  `localhost:8080` when the dev server is on port 5173.
- **Storyblok media uploads** don't go through Storyblok's asset library. Media fields (e.g. `file` on
  the `media` blok) use the custom field plugin `confirmed-assets-uploader`, whose source is
  `~/code/plugins-storyblok/packages/confirmed-assets-uploader/src/App.vue`. It calls
  `POST https://confirmed.show/api/v1/<production>/upload-file?filename=…` with a "File uploads only"
  Confirmed API key (`key_type: uploads`; read-write also works, read-only and control get a 403) (the plugin's `production` and `token` options, set in the Storyblok field schema), gets back
  `{"upload_url", "file_url"}`, PUTs the file to the signed GCS URL, and stores
  `{url: file_url, filetype}` in the field. Components read `blok.<field>.url` and `.filetype`; older
  entries may be a bare URL string or use `filename` instead of `url`.
- The Confirmed route is `api/v1/misc.py:file_upload` in the showtime repo. A change to its response
  breaks the plugin, as it did in Sept 2026 when the body went from a bare string to JSON.
- Deploy the plugin with `npm run uploader-deploy` from `~/code/plugins-storyblok`. Ask first, since it
  replaces the live plugin for every editor. It needs a full-access Storyblok personal access token as
  `STORYBLOK_PERSONAL_ACCESS_TOKEN` in that repo's `.env`: expired gives 401, restricted gives 403 "This
  endpoint does not support this token type".

## Architecture

Source lives in `app/`. Nuxt 4 defaults apply, so `app/` is the srcDir and `@/` resolves to it.

**Data flow.** There are two paths, both fed by the same upstream APIs:

1. **Build time** — `app/modules/prerender.ts` fetches show types plus Storyblok links, writes
   `app/generated/show-types-*.json`, and registers every show-type and Storyblok route for
   pre-rendering. In dev it puts the same data on `runtimeConfig.public` instead.
2. **Run time** — `nuxt.config.ts` inlines a `<script>` that kicks off `fetch()` calls into
   `window.__PRELOADED_DATA__.sources` before the app boots. `DATA_SOURCES` in `nuxt.config.ts` is the
   single source of truth for that list; each entry is tagged `show-types` or `shows`.

`app/shows.js` is the Pinia store (`useStore`). `fetchShows()` resolves the preloaded promises, merges
show-type metadata into each show, and exposes `shows`, `filteredShows`, `filteredShowsByType`,
`showTypesByID` / `showTypesBySlug`, and the `current*` getters driven by `setCurrentShow(slug)`.

Because the store only fills in on the client, anything that renders show data must be guarded by
`v-if="!loading"` — otherwise the pre-rendered HTML and the hydrated DOM disagree.

**Show records.** After the store merges them, every show carries both its own fields (`ts`, `ts_utc`,
`venue`, `acts`, `hosts`, `tickets_available`, `total_act_spots`) and the show type's metadata
(`title`, `slug`, `type`, `tags`, `tickets`, `payment`, `coverImage`, `coverThumb`, `see_also`).

- `ts` is naive **venue-local** time — use it for display.
- `ts_utc` is a real UTC timestamp — use it for any comparison against now
  (`dt.datetime.utcnow()`), since shows run in several cities.
- `date` is the *programming* date: shows starting at or before 5am count as the previous night.

**Storyblok.** Components in `app/storyblok/*.vue` map to Storyblok bloks by name — Vue resolves a blok
named `catalog` to `Catalog.vue`, `up-next` to `UpNext.vue`. Bloks in subfolders (e.g.
`app/storyblok/showpage/Shows.vue`) are registered globally as `showpage-shows` by
`app/plugins/storyblok-components.ts` and used via `<component is="showpage-shows" />`; files prefixed
with `_` are skipped. Blok field schemas themselves are defined in the Storyblok UI, not in this repo,
so a new blok means both a `.vue` file here and a matching component definition there.

`app/widgets/global/` holds globally registered widgets (`Icon`, `Headshot`, `BorderBox`, …).
`utils.filters` from `app/utils.js` are exposed as global properties, so `isEmpty`, `humanDate`,
`pluralize`, `ordinal` etc. can be called directly in any template.

## Conventions

### Naming & style
1. Descriptive variable names, no single letters (coordinates and indices excepted). Use `let`, never
   `const`.
2. No technical jargon in prose or UI text (say "enrich", not "hydrate"). No passive voice in UI text.
3. No trivial or redundant comments.
4. No double negation (`!!`) — use `Boolean()`. No strict comparisons (`===` / `!==`) — use `==` / `!=`
   or truthiness. No single-line `if` statements.

### HTML & CSS
5. Semantic tags. `<button>` for actions, `<a>` for navigation.
6. No native `prompt()` / `confirm()` / `alert()` — build the UI.
7. Never `!important`.
8. Breakpoints are the postcss custom media queries `--break1` … `--break-mob` declared in
   `nuxt.config.ts`.

### Theming

Every section carries a `theme-*` class (`base`, `white`, `light`, `beige`, `yellow`, `pink`, `blue`,
`brown`, `dark`), chosen by the editor in Storyblok. Each theme in `assets/styles.css` answers the same
ten questions, and **components style against these tokens, never against the raw palette** — that is
what lets a blok drop into any section without knowing which one it landed in.

| | | |
|---|---|---|
| surfaces | `--bg` | the section itself |
| | `--bg-1` | raised off it: cards, tiles, inputs |
| | `--bg-2` | raised again: borders, dividers, wells |
| text | `--color` | body copy |
| | `--color-muted` | captions, meta, disabled |
| | `--color-heading` | h1–h3, applied globally |
| intent | `--accent` / `--accent-text` | complementary highlight: links, `em`, the thing to look at |
| | `--cta` / `--cta-text` | the one strong action in a view |

Light themes step their surfaces darker and dark themes step them lighter, so `--bg-1` always reads as
nearer the viewer whichever way round the theme is.

The raw palette (`--pink`, `--brown`, `--beige`, `--base`, …) only feeds the theme tokens — don't reach
for it in a component. Two things are deliberately outside the themes because they mean the same thing
on any background: the categorical accents (`--accent-pink`, `--accent-red`, … — used for tag kinds and
ticket status, see the global `.tags` rule) and `--chrome*`, which is the fixed site chrome behind the
floating header. Both name their own text colour rather than inheriting one.

### Components
9. Options API exclusively (`<script setup>` only in the handful of trivial existing bloks).
10. Block order: `<script>` → `<template>` → `<style>`.
11. Options order: `components` → `props` → `data` → `computed` → `watch` → `methods` → hooks. No
    `name` property.
12. Bloks take a single `blok: Object` prop and put `v-editable="blok"` on their root element.

### Workflow
13. Skip build and verification steps after edits — the user tests everything.
14. Keep edits focused on what was asked; don't touch unrelated files.
15. Don't revert the user's earlier changes unless they directly conflict.
16. Matter-of-fact tone. No filler, apologies, or excitement.

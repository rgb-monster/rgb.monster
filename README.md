# rgb.monster

The public website for RGB Monster. A static Nuxt 4 site: page content is edited in Storyblok, and show
listings come from Confirmed's public API.

## Quick start

1. Create `.env` at the root:
    ```bash
    STORYBLOK_DELIVERY_API_TOKEN=…   # Storyblok space → Settings → Access tokens: the *preview* token
    STORYBLOK_PUBLIC_TOKEN=…         # the same page: the *public* token; `npm run build` refuses to run without it
    STORYBLOK_REGION=eu              # optional, defaults to "eu"
    ```
    Netlify needs the same variables under Site configuration → Environment variables.
2. Install and run:
    ```bash
    npm install
    npm run dev                      # https://localhost:3000, certificates from mkcert in .cert/
    ```

## Commands

- `npm run dev`: local HTTPS dev server.
- `npm run build`: bundles and pre-renders into `.output/public` (symlinked as `dist/`).
- `npm run generate`: what Netlify runs, the same static output.
- `npx nuxi prepare`: regenerates typings and the build-time JSON caches in `app/generated/`.
- `npm run lint` / `npm run lint:fix`.

## Deploying

Netlify builds the site on every `git push` to `main` (see `netlify.toml`). A Storyblok publish webhook
also triggers a rebuild, so content edits go live without touching the repo. Show data is fetched in the
visitor's browser, so new shows in Confirmed appear without a rebuild. A new *show type* needs a rebuild,
because its page is pre-rendered.

`vercel.json` is not used by the live deploy.

## Previewing drafts in Storyblok

The public pages only ever show published content, built in advance. The Storyblok editor shows drafts
through a separate page, `/_preview/<slug>`:

- It's rendered in the browser and fetches the draft of the story every time it opens, so unpublished
  pages work and a save shows up straight away. Netlify serves `200.html` for any path under
  `/_preview/` (see `netlify.toml`).
- It's marked noindex, in the page and with an `X-Robots-Tag` header.
- It uses the **preview** token, which the build puts into that page's own JavaScript file only. The
  public pages use the **public** token, which can't read drafts. Anyone who opens the preview page's
  code can find the preview token and read drafts with it, which is acceptable for this site.

In Storyblok (space settings → Visual Editor), the default preview URL is
`https://rgb.monster/_preview/`, and the "Dev" one is `https://localhost:3000/`. On localhost every
page shows drafts, so the dev URL needs no `/_preview/`.

## Where things come from

| What | Where it's edited | How the site gets it |
|---|---|---|
| Pages, sections, copy, images | Storyblok (space for rgb.monster) | Delivery API, at build time |
| Show types (title, slug, cover, tickets…) | Confirmed → show types | `st.confirmed.show/api/rgb-monster/show-types.json`, at build time and in the browser |
| Shows (dates, venues, lineups) | Confirmed | `confirmed.show/api/v1/<handle>/shows.json` for `rgb-monster`, `rgb-presents` and `bowtie`, in the browser |
| Mailing list signups | — | `POST confirmed.show/api/mailinglist`, which adds the person to Bento |

The list of show feeds is `DATA_SOURCES` in `nuxt.config.ts`.

## Uploading images and videos in Storyblok

Media fields in Storyblok (for example the `file` field on the `media` blok) don't use Storyblok's own
asset library. They use a custom field plugin, **confirmed-assets-uploader**, which stores files in
Confirmed's Google Cloud Storage.

The plugin's code lives in a separate repo: `~/code/plugins-storyblok/packages/confirmed-assets-uploader`.

### How an upload works

1. You pick a file in the Storyblok editor. Images other than WebP and SVG are converted to WebP in the
   browser, and the file is renamed after the story's slug.
2. The plugin calls `POST https://confirmed.show/api/v1/<production>/upload-file?filename=<name>` with
   `Authorization: Bearer <token>`. Confirmed answers with JSON: `{"upload_url", "file_url"}`.
3. The plugin uploads the file to `upload_url` with a `PUT` (a signed GCS URL, valid for 15 minutes).
4. It saves `{url: file_url, filetype}` into the Storyblok field. Files are served from
   `https://st.confirmed.show/uploads/…`.

`production` and `token` are options on the field plugin, set where the field is defined in the
Storyblok block schema. The token is a Confirmed API key for that production of the type **File uploads only** (Confirmed →
Data & API → API Keys, admins only). It can't do anything else, which matters because anyone with access
to the Storyblok block library can see it. A read-write key works too but reaches all the bookings. A
read-only or control key gets a 403, and the plugin shows "Failed to get upload URL: 403".

On the Confirmed side the route is `api/v1/misc.py:file_upload` in the showtime repo. The public docs
are `src/website/api-docs/file-upload.md` there.

### Changing and deploying the plugin

From `~/code/plugins-storyblok`:

- `npm run uploader-preview`: runs it locally. Open the Storyblok field plugin sandbox to try it.
- `npm run uploader-deploy`: builds it and pushes it to Storyblok ("My Plugins"). Everyone using the
  field gets the new version.

The deploy needs `STORYBLOK_PERSONAL_ACCESS_TOKEN` in `~/code/plugins-storyblok/.env`. It's a personal
access token from Storyblok → My Account → Personal access tokens, and needs full account access: a
restricted token can read spaces, but the field-plugin endpoints refuse it with 403 "This endpoint does
not support this token type". Tokens expire, and an expired one gives 401.

### When uploads break

- "Failed to get upload URL: 401": the Confirmed token in the field options is unknown or deleted.
- "Failed to get upload URL: 403": the token is read-only or a control key. Swap in a File uploads only key.
- "Failed to get upload URL: 400": the `production` option or the file name is missing.
- "Failed to upload to GCS": the signed URL was refused. Check the bucket's CORS settings and that the
  `Content-Type` matches.
- Something else, after a change in Confirmed: check that `upload-file` still returns
  `{"upload_url", "file_url"}`. The plugin broke once (Sept 2026) when that response changed from a bare
  string to JSON.

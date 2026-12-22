# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A TRMNL e-ink plugin that displays transit arrival times for any Swiftly
agency + route. The agency, route id, and Swiftly API key are all TRMNL
plugin form fields — there is no backend to deploy; TRMNL runs the plugin's
serverless transform on its own infrastructure. It was built for SF Bay
Ferry's Alameda Seaplane route (agency `sfbay-ferry`, route id `19417`),
still the default smoketest target. Data originates from the Swiftly transit
API.

## Architecture

The TRMNL plugin lives at the **repo root** (it's the one real deployable
here) as a [trmnlp](https://github.com/usetrmnl/trmnlp) plugin project;
`scripts/explore-routes.mjs` and friends are throwaway tooling used to
discover route/stop ids:

```
Swiftly API  →  TRMNL polling + serverless transform (root)  →  Liquid templates (root)
```

**Why a transform exists** — TRMNL's "Polling" strategy fetches one or more URLs and
hands the raw JSON to a **serverless transform** (a script TRMNL runs
server-side — locally via `trmnlp` in dev, on TRMNL's hosted microVM daemon
in production) before Liquid ever sees it. The Swiftly `gtfs-rt-trip-updates`
feed is agency-wide and large, so polling hits it directly along with the
agency-info and verbose-route-info endpoints. The three responses arrive at
the transform as `IDX_0`, `IDX_1`, and `IDX_2`; the transform performs only
filtering + bucketing into a small sculpted JSON payload Liquid can render
directly. Keeping all network requests in polling prevents Swiftly latency
from consuming the transform's five-second runtime limit. This replaced an
earlier self-hosted Cloudflare Worker (see git history) once TRMNL added
serverless transforms and multi-URL polling, so there's no need for a
separately-hosted backend anymore. The plugin also used to live in a `trmnl/`
subdirectory (see git history) — it was collapsed into the repo root once the
Worker's removal left it as the only real deployable.

- `src/` holds one Liquid template per TRMNL layout (`full`,
  `half_horizontal`, `half_vertical`, `quadrant`), `settings.yml` (plugin
  config — polling URLs/headers, form fields, `serverless_language: node`),
  `transform.ts` (the type-safe transform source — edit this), and
  `transform.js` (**generated** from `transform.ts`, see below — don't edit
  directly). `.trmnlp.yml` is the dev-server config and carries a static
  sample payload for offline preview.
- `src/transform.ts` is compiled to `src/transform.js` via
  `npm run build:transform` (plain `tsc`, no bundler, emitting in place via
  `src/tsconfig.json`; the file has no imports so tsc's output stays a
  global-scope script, which is required since the transform runs standalone
  with no npm install step). It reads
  `input.trmnl.plugin_settings.custom_fields_values` for
  `agency`/`route`, reads the three already-polled Swiftly responses
  (`input.IDX_0` trip updates, `input.IDX_1` agency info, `input.IDX_2`
  verbose route info), buckets trip updates by the trip's `directionId`, and
  returns one `section` per route direction. It performs no network requests
  and never reads the API key; the key is used only by `polling_headers`.
  The response types model Swiftly's live `format=json` payloads, which use
  camelCase protobuf JSON names and string-encoded `int64` timestamps; this
  intentionally differs from a few stale snake_case/plural names in
  `docs/apis/swiftly-oapi.yml`. `transform.ts` used to live in a separate
  top-level `transform-src/` directory (see git history) — colocated into
  `src/` since trmnlp forces the executed file to be literally named `src/transform.js`
  regardless (its subprocess wrapper always writes a `.js` tempfile and
  invokes plain `node` on it — no path exists for it to run a `.ts` file
  directly, even with Node's own native type-stripping support), so keeping
  the two files apart in different directories bought nothing.
- The transform's top-level JSON keys (`route_name`, `updated_at`,
  `sections`) become Liquid variables directly; templates iterate
  `sections`. Sorting and capping happen in the transform. `trmnlp serve`
  renders the templates locally; editing `transform.ts` triggers its
  live-reload (it's inside the watched `src/`) but that reload still uses
  whatever `transform.js` was last built, so rebuild manually
  (`npm run build:transform`) after editing `transform.ts` before the change
  actually shows up. `trmnlp push` deploys `src/` to TRMNL — this uploads
  every file in `src/` unfiltered (including `transform.ts`/`tsconfig.json`,
  harmlessly — TRMNL only looks for `transform.{js,py,rb,php}`).
- `custom_fields` entries support a `group: "Name"` key (clusters fields into
  a collapsible section on the install form) and `field_type: author_bio` (a
  README-like block rendered below the plugin's preview image, with its own
  `category`/`email_address`/`github_url`/`learn_more_url`/`youtube_url`
  keys) — see [TRMNL's form builder
  docs](https://help.trmnl.com/en/articles/10513740-custom-plugin-form-builder)
  for the full field-type/category reference. The plugin **icon/preview
  image** itself is uploaded in the TRMNL dashboard UI, not via
  `settings.yml`/`trmnlp`.
- **`scripts/*.mjs`** — Node scripts (no npm deps, Node builtins only) for
  poking the Swiftly API. `swiftly.mjs` is the shared client (`getJson()`,
  `pick()`); the rest are standalone. Originally used to find stop ids, but
  `explore-routes.mjs` is now also the documented way for anyone installing
  the plugin to find their agency's route id (see the root README's Quick
  Start); `trip-updates.mjs` / `vehicle-positions.mjs` remain useful for
  debugging the live feed. These used to be Python (`uv`) scripts in an
  `explore/` directory (see git history) — ported to Node so the repo needs
  only one non-Ruby runtime.

This is a Node repo apart from `trmnlp` itself (a Ruby gem) — there is no
build shared across the transform compile step and the explore scripts
beyond both being plain Node. `mise` provides Node and Ruby, so a single
`mise install` bootstraps the whole repo.

## Toolchain: mise

**`mise` is the version/tool manager for the whole repo** — it provides Node
(npm, npx, tsc — for the transform build and the explore scripts) and Ruby
(for `trmnlp`). Neither is assumed to be on the system PATH; both are pinned
in `mise.toml` at the repo root. Do not install Node or Ruby globally or via
another manager; use mise.

- First time / after cloning: `mise install` at the repo root (run `mise trust`
  if prompted about the untrusted config). `trmnlp` comes from the
  `gem:trmnl_preview` entry in `mise.toml`'s `[tools]` — mise's `gem:` backend
  installs the gem and puts `trmnlp` on PATH, so `mise install` bootstraps it
  along with Node and Ruby.
- Ruby is pinned to `4.0` (not `3.x`) because `trmnl_preview >= 0.8.0`
  (needed for serverless transform support) depends on `trmnl-liquid ~> 0.7`,
  which requires Ruby >= 4.0. Don't downgrade either pin without checking that
  dependency chain again.
- If mise is activated in the shell, `node`/`npm`/`npx`/`trmnlp` resolve
  automatically anywhere in the repo.
- If it is not activated, prefix every command with `mise exec -- `
  (e.g. `mise exec -- npm run build:transform`).
- `mise.toml` also defines `[tasks]` — `build-transform`, `typecheck-transform`,
  `screenshots`, `lint`, `build`, `serve`, `deploy` — run via `mise run <name>`.
  This is the preferred entry point over the raw commands below: every task
  that touches the transform depends on `build-transform` (so it's always
  fresh), and `[env] _.file = ".env"` at the top of `mise.toml` applies to
  every task automatically, which is specifically what lets `mise run deploy`
  push with just a `TRMNL_API_KEY` in `.env` — no separate `trmnlp login`.

## Commands

### Explore scripts (run from repo root)

Node builtins only, no npm deps. Credentials come from the gitignored root
`.env` (`SWIFTLY_API_KEY`, `AGENCY_KEY`) — mise loads it for every command
(see `.env.example`).

- `node scripts/explore-routes.mjs [--route ID]` — list routes, or dump a route's stops
- `node scripts/trip-updates.mjs [--route ID] [--stops a,b,c]` — upcoming arrivals
- `node scripts/vehicle-positions.mjs [--route ID]` — live vehicle positions

### The plugin (run from repo root)

`trmnlp` comes from `mise` — see the Toolchain section above. Node/npm are
only needed for the transform build (`npm install` once, first time). Prefer
the `mise run` tasks (see Toolchain section) over invoking these directly —
they're thin wrappers (`mise run X` → `npm run X` or `trmnlp X`) that also
chain in `build-transform` as a dependency where it matters, so the
underlying commands below still apply 1:1, just without needing to remember
to rebuild the transform first.

- `mise run build-transform` (`npm run build:transform`) — compiles
  `src/transform.ts` to `src/transform.js` in place. Needed after every edit
  to the `.ts` source and before `trmnlp serve`/`build`/`push` — none of them
  know about the `.ts` file, they only read `src/transform.js`.
- `mise run typecheck-transform` (`npm run typecheck:transform`) — same
  compile, `--noEmit`, for a fast type check without touching
  `src/transform.js`.
- `mise run serve` (`trmnlp serve`) — dev server with live reload at
  `localhost:4567`
- `mise run build` (`trmnlp build`) — render all layouts to static HTML in
  `_build/`
- `mise run lint` (`trmnlp lint`) — checks the plugin against TRMNL best
  practices (also a CI step)
- `mise run deploy` (`trmnlp push`) — deploy `src/` to TRMNL; needs an `id:`
  in `src/settings.yml` and auth (`TRMNL_API_KEY` in `.env`, or a stored
  `trmnlp login` session)
- `trmnlp pull` — overwrite `src/settings.yml` from the server (no transform
  step involved, so there's no `mise run` wrapper for this one)
- `mise run screenshots` (`npm run screenshots`) — render all four layouts,
  across a device/orientation matrix (TRMNL X landscape + portrait, TRMNL OG
  Plus landscape), to `docs/screenshots/<device>/<orientation>/*.png` via
  headless Chromium against `trmnlp serve` (the script spawns it if not
  running). **This is the visual feedback loop when editing `src/*.liquid`:
  edit a template, run this, then Read the PNG to see the change.** Routing
  through the dev server (not `trmnlp build`) is intentional — the static
  `_build/` HTML is missing the `<div class="trmnl">` design-system scope and
  the `screen_classes` CSS scoping, so it renders incorrectly. See the
  `DEVICES` array in `scripts/screenshots.mjs` for the class/viewport
  constants (sourced from `usetrmnl.com/api/models`) if you need to add or
  check a different device.

Preview uses the static sample in `.trmnlp.yml`'s `variables:` block by
default; comment it out to poll live data, which needs `SWIFTLY_API_KEY` in
the environment — mise loads it from a gitignored root `.env` (see
`.env.example`). trmnlp resolves `.trmnlp.yml`'s `{{ env.X }}` templating for
`polling_url`/`polling_headers`, but hands the transform the *raw* templated
string for `custom_fields_values` — a harmless local-only quirk because the
transform does not perform network requests with the key. Real installs pass
the transform the plain value installers type into the form field, not a
template. `.github/workflows/trmnl.yml` builds the transform and runs
`trmnlp lint`/`build` on every PR; the `push` job is present but commented
out (enable by uncommenting + setting the `TRMNL_API_KEY` repo secret).

All four templates are verified against TRMNL X (landscape + portrait) and
TRMNL OG/OG Plus (landscape) — see the [Layouts](README.md#layouts) section
of the README for renders of each, and the responsive-scoping notes under
Key facts below for which framework `portrait:`/`lg:`/`hidden` utilities do
the work. `half_vertical.liquid` only shows a second trip per direction on
`screen--lg` (TRMNL X) — TRMNL OG/OG Plus (`screen--md`) don't have the
vertical room for it. Other TRMNL models (Kindle, Inkplate, Kobo, etc. — full
list at `usetrmnl.com/api/models`) have not been checked.

## Key facts

- **Never put a literal Liquid opening delimiter in `src/transform.ts`,
  including inside comments or JavaScript strings.** TRMNL's hosted UI parses
  uploaded transform source as Liquid before executing it, so those two
  adjacent opening braces cause a Liquid syntax error even though they are
  valid JavaScript. Construct the delimiter at runtime instead (for example,
  `"{" + "{"`). Local `trmnlp build` and `trmnlp lint` do not catch this:
  trmnlp sends the transform directly to a Node subprocess and only
  Liquid-parses the layout files, while the incompatible parsing happens
  after upload on TRMNL's backend.
- `DEFAULT_TZ` in `src/transform.ts` is intentionally hardcoded, not a config
  gap: Swiftly's spec marks agency `timezone` as required, so the default is
  an unreachable-in-practice fallback. Don't add a form field for it.
- The transform groups sailings by the route's **direction** (from verbose
  route info), not by stop — so multi-gate terminals (e.g. the SF Ferry
  Building's gates E/F/G) and multi-stop routes need no special handling.
- Swiftly endpoints all support `format=json`; the code never parses protobuf.
- Swiftly auth is an `Authorization: <api-key>` header (raw key, no scheme).
  Keys are account-scoped to specific agencies.
- The `swiftly_base_url` form field lets an install poll through a proxy that
  holds the real Swiftly key. The default is in `polling_url`'s Liquid
  (`| default:`) as well as the field's `default:`, because TRMNL doesn't
  document whether installs that predate a field receive its default.
- There's no caching layer in front of Swiftly (the old Worker had one) —
  each poll cycle costs three Swiftly calls per installed plugin instance.
  Fine at the default 15-minute `refresh_interval`; revisit if Swiftly ever
  pushes back on request volume.
- TRMNL's responsive/portrait CSS scoping, confirmed directly against the
  shipped framework assets (`usetrmnl.com/api/models`, `plugins.css`,
  `trmnl-picker.js`) rather than assumed from docs:
  - Device/size classes come from each model's `css.classes` in the
    `/api/models` response (TRMNL X → `screen--v2 screen--lg`, TRMNL OG Plus
    → `screen--ogv2 screen--md`); bit-depth palette class follows the
    model's `bit_depth` (4-bit for TRMNL X, 2-bit for OG Plus).
  - Portrait is **not** a separate device/model — the dev-server picker just
    appends a `screen--portrait` class, which swaps the framework's
    `--screen-w`/`--screen-h` CSS custom properties. Any device class can be
    combined with it.
  - Responsive utilities compile to ordinary descendant selectors scoped to
    the screen class (e.g.
    `.trmnl .screen--portrait .portrait\:flex--col{...}`) — there's no real
    media query, since the render is already per-device. Breakpoints
    (`sm:`/`md:`/`lg:`) are mobile-first: an unprefixed utility applies at
    every size unless a larger breakpoint overrides it.
  - `trmnlp`'s render route (`web/views/render_html.erb`) does no layout math
    itself — it wraps the template in `<div class="{screen_classes}">` and
    `<div class="view view--{layout}">`; all sizing comes from the framework
    CSS's `calc()` chain off `--screen-w`/`--screen-h`.

# CLAUDE.md

Guidance for Claude Code working in this repository.

## Project

**MASSIF Media** is a standalone REDAXO 5 addon for responsive image and video rendering.

- REDAXO package: `massif_media`
- PHP namespace: `Ynamite\Media\` → `lib/`
- Baseline: PHP 8.2+
- Origin: split out from the old `redaxo-massif` kitchen-sink addon
- Coexists with `redaxo-massif`; there is **no migration shim**
  - legacy projects keep using `Ynamite\Massif\Media\...`
  - new code uses `Ynamite\Media\...`

Design spec, if needed: `/Users/yvestorres/.claude/plans/this-directory-is-a-luminous-candy.md`.

## Core invariants

Do not casually change these. They are load-bearing.

### Public API

- `Image::picture()` returns `<picture>` markup.
- `Image::url()` returns a single generated image URL for posters, OG tags, CSS backgrounds, etc.
- `Video::render()` returns `<video>` markup.
- The image and video APIs are intentionally asymmetric:
  - `Image::picture(..., preload: bool)` controls head preload injection.
  - `Video::render(..., preload: 'none|metadata|auto', linkPreload: bool)` separates the HTML `preload` attribute from `<link rel="preload">`.
- Do not unify these names or parameter shapes for aesthetics; that would break call sites and semantics.

### Source model

All image input flows through `SourceInterface`:

```php
key(): string
absolutePath(): string
cacheBust(): string
isExternal(): bool
```

Every cache key, URL, placeholder, colour, endpoint, and metadata read must be based on `source.key()` plus `source.cacheBust()`. Do not reintroduce filename/mtime-only logic.

Supported source types:

- mediapool file / `rex_media` → `MediapoolSource`
- HTTPS URL → `ExternalSource`

### Cache routing

Cache URL routing is self-contained.

- Runtime cache path: `rex_path::addonAssets('massif_media', 'cache/')`
- Cache misses are handled by `Glide\RequestHandler` via `PACKAGES_INCLUDED` with `rex_extension::EARLY`.
- The addon must work without `.htaccess` or nginx config.
- Apache/nginx snippets are optional fastpaths for cache hits only.
- When adding support for another web server, prefer the PHP hook. Only add server config for proven cache-hit performance wins.

Request-handler pattern:

1. return immediately in backend
2. cheaply check URI prefix first
3. clean output buffers
4. `session_abort()`
5. handle response
6. `exit`

#### Endpoint serving: disk fastpath + per-variant lock

`Endpoint` serves and generates around one invariant: **the URL cache path IS
the on-disk path relative to `cache/`** (mediapool via `cachePathCallable` →
`{src}/{spec}.{ext}`; external via the per-bucket server rooted at
`cache/_external/<hash>/`). Three consequences, all load-bearing:

- **Cache hits stream from disk** (`is_file` + `readfile`), no Glide/Flysystem
  instantiation, ETag from mtime+size with `If-None-Match` → `304`. Files with
  size 0 are not servable (refuses the broken-AVIF 0-byte shape).
- **Cache misses take a blocking `flock` on `<variant>.lock`** before encoding,
  and re-check servability after acquiring it — N concurrent requests for the
  same uncached variant collapse into one encode. Without this, a cache clear
  on a busy site produces an encode stampede that saturates the FPM pool.
- After a successful `makeImage`, the file MUST exist at the expected path; if
  not, the endpoint 404s loudly and logs — a silent byte-fallback would mask
  URL-side/Glide-side cache-path drift as "re-encode on every request".

Every PHP-served response carries `X-Massif-Media: php`. Diagnostic value:
cache-hit URLs returning this header mean the static fastpath (`.htaccess` /
nginx snippet) is not active and every image request pays a full REDAXO boot —
check with `curl -sI <variant-url>` when a site reports slow responses on
image-heavy pages.

#### `_img/.bootstrap.php` is generated, not shipped

`assets/_img/index.php` is the cache-miss entry point when `.htaccess` rewrites missing files into PHP. It `require`s `_img/.bootstrap.php`, which `install.php` regenerates on every install/reinstall via the live path provider. All paths in the generated file MUST be emitted as `__DIR__`-relative expressions via `Install\PortablePath::export()` — the file gets deployed to hosts where the absolute prefix differs (Deployer `releases/N`, other vhost roots) but the relative layout is identical; `var_export`'d absolute paths break there and trip `open_basedir` with the build machine's paths. Also: the live path provider is only reachable via reflection on `rex_path::$pathprovider` — core never stores it as a rex property, so `rex::getProperty('path_provider')` silently returns null and the provider block would never be emitted. The generated bootstrap MUST set:

- `$REX['REDAXO']` (false for frontend)
- `$REX['HTDOCS_PATH']`, `$REX['BACKEND_FOLDER']`
- `$REX['PATH_PROVIDER']` if a custom provider is in use (Viterex `app_path_provider`, etc.) — REQUIRED, not optional, on those layouts
- `$REX['LOAD_PAGE'] = true` — without this, `core/boot.php` finishes framework setup at line 134 and returns; the `frontend.php` → `packages.php` chain that registers and boots addons never runs, and `rex_addon::get('massif_media')` returns the null-stub. Calling `->boot()` on the null-stub fatals (`Call to undefined method rex_null_addon::boot()`).

`RequestHandler` registered on `PACKAGES_INCLUDED` with `EARLY` priority intercepts the request during the dispatch inside `packages.php` and `exit`s before `frontend.php` continues to its sendPage path. The defensive checks in `_img/index.php` (after the bootstrap require) are unreachable in the success path but stay as a diagnostic safety net.

#### `&g=<cache_gen>` browser-cache-busting token

`Endpoint::handle` serves variants with `Cache-Control: public, max-age=31536000, immutable`. That's correct for content-addressable URLs, but our URLs aren't fully content-addressable: they encode source identity (`&v=<source_mtime>`) and transform (cache path), but not "which generation of the server cache this came from". Without an extra signal, a server-side cache wipe is invisible at the URL layer — the browser keeps serving its locally-cached variant on every subsequent visit, the request never reaches the server, and the server can't regenerate.

Solution: a `&g=<cache_gen>` query segment, sourced from `Config::cacheGeneration()` (a unix timestamp stored in `rex_config` under `KEY_CACHE_GENERATION`). Bumped on every cache-clearing event:

- `CACHE_DELETED` extension (REDAXO "Cache leeren") — `boot.php`
- The addon's "Addon Cache jetzt leeren" button — `pages/settings.security.php`
- A content-affecting setting save — `\Ynamite\Media\Backend\ConfigForm::save()` via `Config::CACHE_INVALIDATING_KEYS`

`&g` is **outside** the HMAC payload — `Signature::sign()` covers `path` (and optional filter blob), not `g`. Two consequences:
- The on-disk cache path is independent of `g`, so Glide's `cacheFileExists` fastpath still hits the same file regardless of `&g=` value. Bumping `g` doesn't trigger spurious re-encoding, only browser-cache invalidation.
- An attacker can't "force regen" via `&g=` manipulation — the existing signature still has to verify, and a verified signature with any `&g` value resolves to the same file on disk.

Symptom of regression: clear cache, refresh frontend, no new cache files appear. Cause: `&g` is being stripped, frozen, or mismatched between sign-side (UrlBuilder) and the rendered HTML.

### Cache path shapes

Animated sources use their own shapes, `{src}/animated.webp` and `{src}/animated-{w}.webp` (see Animated images).

Endpoint parsing must keep supporting all four shapes:

```text
{src}/{fmt}-{w}-{q}.{ext}
{src}/{fmt}-{w}-{h}-{fitToken}-{q}.{ext}
{src}/{fmt}-{w}-{q}-f{hash}.{ext}
{src}/{fmt}-{w}-{h}-{fitToken}-{q}-f{hash}.{ext}
```

Rules:

- `{src}` is the asset key / directory part.
- `fitToken` is `cover-{X}-{Y}`, `contain`, or `stretch`.
- filter hash comes from `CacheKeyBuilder::hashFilterParams()`.
- filter blob for `&f=` comes from `CacheKeyBuilder::encodeFilterBlob()`.
- fit/focal token logic comes from `FitTokenBuilder`.
- Do not duplicate these formulas elsewhere.

### External URLs

External images are cached under:

```text
cache/_external/<urlHash>/
```

- `_external/` is reserved and structurally safe: REDAXO mediapool filenames cannot start with `_`.
- External sources bypass the CDN branch; the upstream may already be a CDN.
- Use a per-bucket Glide server via `Server::createForExternal($source)`.
- `ExternalManifest` is the source of truth for URL, ETag, Last-Modified, fetchedAt, and TTL.
- `ExternalSourceFactory::resolveByHash()` is the endpoint read path and must not perform network IO.
- Conditional GET `304` must still bump `fetchedAt`.
- External fetch is synchronous on first render / expired TTL. Keep this trade-off unless a queue/placeholder system is introduced.
- **Failed fetches are negative-cached.** A fetch failure writes `failedAt` into the manifest; within `Config::sentinelTtlSeconds()` (shared with the metadata failed-read sentinel, default 60s) no re-fetch happens — a stale `_origin.bin` on disk is served as-is (stale-on-error, logged), otherwise the resolve fails fast from the cached failure. A successful fetch clears `failedAt`. Without this, one dead external URL blocks every page render for the full transport timeout.

#### Remote mediapool fallback (local dev)

When `MediapoolSourceFactory` throws because the file is missing on disk, `ImageResolver::resolveRemote()` retries via `ExternalSourceFactory` with `Source\RemoteMedia::url($filename)` = `<rex::getServer()>/media/<rawurlencode(file)>`. Local sites don't sync `media/`, but they do sync the DB.

- `RemoteMedia::base()` returns null, meaning no fallback, when the `server:` host equals the request host (`www.`/port/case-insensitive), when there's no `HTTP_HOST` (CLI), or when the host is `.test`, `localhost` or REDAXO's install default `redaxo.org`. Prod/staging therefore keep the current behaviour. Don't drop the same-host check: on prod, every missing file would fetch from itself.
- `resolve(..., bypassAllowlist: true)`: the host comes from config.yml rather than editor input, so `external_host_allowlist` doesn't apply. `SsrfGuard`'s IP check still runs.
- The source is an `ExternalSource`, so `MetadataReader` sees no `rex_media`. The resolver reads `med_focuspoint` from the local row (`ResolvedImage::withFocal()`). Without this, the focal point is lost silently.
- If the remote also fails, the resolver throws `ImageNotFoundException` with the original message plus the remote reason, and `ImageBuilder` emits the usual missing-src marker. Negative caching (above) keeps a dead remote from stalling renders.
- `VideoBuilder` doesn't go through the resolver. A missing local video points `<source>` straight at the `RemoteMedia::url()`.

### Rendering order

For `<picture>` output:

- art-direction `<source media="...">` entries must come **before** default format sources
- the fallback `<img>` always uses the default variant
- builder-level filters do **not** cascade into art-direction variants; each art variant owns its own `filterParams`
- when no explicit `sizes` is given, every `<source>` and the `<img>` emit `sizes="auto, <configured-sizes>"` on lazy images. `auto` (WHATWG) lets browsers size lazy images by their rendered width; per spec it must be the first entry and is only valid on lazy-loaded images, so the configured `sizes` string stays as the fallback for `loading="eager"` images. An **explicitly provided** `sizes` is emitted verbatim — no `auto,` prefix. In `sizes=auto`-capable browsers the auto entry overrides the rest of the list, which would silently discard the author's value; callers who want the hybrid write `sizes="auto, 100vw"` themselves. The `<link rel="preload">` path (`Preloader`) deliberately omits `auto` — preloaded images are eager.

## Development conventions

- Use PHP 8.2+ features: `readonly`, enums, named args.
- Run `composer dump-autoload` after adding classes.
- `vendor/` is committed so REDAXO Connect ZIP installs work without `composer install`.
- Before committing release vendor changes, run `composer install --no-dev` and `bin/check-vendor`.
- User-facing strings are German.
- Code identifiers are English.
- Defaults should be good enough that most installs do not touch settings.
- Keep `README.md`, `CHANGELOG.md`, and `CLAUDE.md` in sync with code/convention changes.

## Tests

Commands:

```bash
composer test              # full suite
composer test:unit         # fast, no Glide / FS
composer test:integration  # Glide + temp FS, slower
```

Expectations:

- new pure logic → unit test under `tests/Unit/`, mirroring source layout
- new public API entry point → at least one integration test
- Glide/cache-path/filter/focal logic needs regression coverage
- REDAXO frontend boot path is manually verified, not unit-tested

Manual verification target:

```text
~/Herd/viterex-installer-default/
```

Manually check:

- `RequestHandler::handle`
- `OUTPUT_FILTER` preload injection
- backend Documentation tab
- article-cache-bound `rex_var` behaviour after changing `getOutput()`

## REDAXO rules and gotchas

### Backend pages

- If `package.yml` declares `subpages:`, `pages/index.php` must exist.
- `pages/index.php` should echo the title and call `rex_be_controller::includeCurrentPageSubPath()`.
- Nested settings pages use the same dispatcher pattern in `pages/settings.php`.
- Settings subpages are named `pages/settings.{name}.php`.
- `subPath: README.md` in `package.yml` can render Markdown directly as a backend page.

### Requests and config forms

- `rex_request::isPost()` does not exist. Use `rex_request_method() === 'post'`.
- Use `\Ynamite\Media\Backend\ConfigForm::factory($addon)` for our settings (NOT `rex_config_form::factory`). The subclass overrides `save()` to snapshot `Config::CACHE_INVALIDATING_KEYS` before/after, and on any change calls `CacheInvalidator::clear(keepSourceDerived: true)` (variants go, `_meta/`, `_color/`, `_lqip/` and external origins stay; bumps `Config::cacheGeneration()`). `rex_config_form::save()` itself does not fire `REX_FORM_SAVED` (`rex_form` does, but `rex_config_form` extends `rex_form_base` and writes through `rex_config::set` directly), so a pure extension-point hook isn't possible — the subclass is the only clean intercept point.
- The HMAC sign key (`KEY_SIGN_KEY`) is intentionally NOT in `CACHE_INVALIDATING_KEYS`. Its dedicated regen button on the security tab stays user-triggered; auto-bumping it on a settings save would invalidate every browser-cached URL plus any third-party hotlink for content that's still semantically valid.
- Store complex config as scalars and parse through typed accessors in `Config.php`.
- `addTextField()` adds `form-control`; `addInputField('number', ...)` does not.
- For number inputs, add:
  - `class="form-control"`
  - narrow inline width, e.g. `width: 100px` or `140px`
  - placeholder from `Config::DEFAULTS[...]`

### Namespaces

In namespaced files:

- import REDAXO classes explicitly: `use rex_url;`, `use rex_path;`, `use rex_media;`, etc.
- global functions such as `rex_post`, `rex_get`, `rex_request_method` do not need imports

### File/cache helpers

- `rex_dir::delete($path, false)` deletes contents but keeps the directory.
- Use this for cache-clearing hooks so the cache dir remains writable.
- `installAssets()` silently drops files starting with `.git`.
- Runtime `.gitignore` files under addon assets must be written from `install.php` via `rex_file::put()`.

### Composer autoloader

We ship `vendor/` so Connect-installs work without `composer install`. The crucial gotcha:

- **REDAXO scans every addon's `vendor/` recursively and indexes every class it finds.** `rex_addon::enlist()` calls `rex_autoload::addDirectory($addon . 'vendor')` (REDAXO core `lib/packages/package.php:392`), which walks the tree and populates `rex_autoload::$classes` with `class-name => file-path` entries. First write wins (`if (!isset(self::$classes[$class]))`).
- `rex_autoload::autoload()` consults that index **before** falling back to REDAXO core's bundled Composer loader. SPL chain priority on our own `ClassLoader` therefore does **not** decide which file resolves a class shared with REDAXO core — REDAXO's class index does, and it was populated as soon as our `vendor/` was enlisted.
- Practical consequence: **any package version we ship that overlaps with REDAXO core's `composer.json` must match the signature REDAXO core was authored against**, or PHP fatals when REDAXO's class index points at our file. The canonical failure is `psr/log`: `rex_logger extends AbstractLogger`, so the indexed `Psr\Log\AbstractLogger` must agree with what `rex_logger::log()` declares. REDAXO 5.18+ ships `psr/log: ^3.0.2` (verified on tags `5.18.0` through `5.21.0` of `redaxo/redaxo` `redaxo/src/core/composer.json`), so we pin `psr/log: ^3.0` in our `composer.json` to ship the matching v3 signature (`string|\Stringable $message`, `: void`). When REDAXO core's pin moves, bump ours in lockstep — this is also why the addon's minimum REDAXO version is `^5.18.0` and not lower, since REDAXO 5.13–5.17 ships v1 and the two signatures are LSP-incompatible.
- Overlap list with REDAXO core (currently: `psr/log`, `symfony/console`, `symfony/yaml`, `symfony/var-dumper`, `symfony/http-foundation`, `voku/portable-utf8`, `enshrined/svg-sanitize`, `erusev/parsedown`, `composer/ca-bundle`). Avoid adding new requirements from this list. If you must, pin to the version REDAXO core declares — there's no SPL-priority workaround that makes a mismatched signature safe under `rex_autoload`.
- `boot.php` can therefore use a plain `require __DIR__ . '/vendor/autoload.php';` — Composer's default prepended SPL registration is fine because the conflict was never resolved at the SPL layer.

### Install / activate cache invalidation

REDAXO's `package_manager::install()` and `activate()` do **not** call `rex_delete_cache()` — only `uninstall()`, `deactivate()`, and `delete()` do.

- Slices and templates cached **before** the addon was active still contain `REX_PIC[…]` / `REX_VIDEO[…]` as literal text (the var wasn't registered when `rex_var::parse` ran).
- `install.php` must call `rex_delete_cache()` at the end so the article cache regenerates with our vars active on next render.
- This also fires on reinstall / update, which is the right behaviour when `getOutput()` semantics drift between releases (existing baked-in PHP would otherwise call into the new `Image::picture()` signature with stale arg shape).

### `rex_var`

Native `REX_PIC` / `REX_VIDEO` substitution is article-cache-bound.

- `getOutput()` returns PHP code baked into REDAXO's article cache.
- Changing `getOutput()` requires clearing the REDAXO cache for stored slices to pick up changes.
- Use `getParsedArg()` for string passthrough that may contain nested REX_VARs.
- Use `getArg()` for mode flags / raw values that must be inspected first.

Important examples:

- `as="url"` must use `getArg('as')`, not `getParsedArg('as')`.
- `preload` mode flags must use `getArg()`.
- `REX_PIC art='{...}'` JSON must use `getArg('art')`, then `json_decode(..., JSON_THROW_ON_ERROR)`. The slice-content shape is a JSON **object** (`{"sm": {...}, "md": {...}}`), not a list — REDAXO's `rex_var` tokenizer regex (`var.php::getMatches`) bars unescaped `[`/`]` inside the tag, so a list-shape `art='[...]'` would prevent the entire `REX_PIC[...]` from being recognised. `buildArtArg` accepts both shapes (it `array_values()`s the decoded value before per-entry validation), so direct PHP callers of `Image::picture(art: [...])` keep the natural list form.
- Bad art JSON should log a warning and render without art direction, not 500.
- Nested poster recipe:

```text
REX_VIDEO[poster="REX_PIC[src='hero.jpg' width='1280' as='url']"]
```

#### Two parse paths, not one

`REX_PIC[…]` / `REX_VIDEO[…]` reach output through two different mechanisms — they look identical to the editor but behave differently in edge cases:

1. **Cache-build path** (`Var/RexPic`, `Var/RexVideo`): runs when REDAXO calls `rex_var::parse()` on a module/article template. `getOutput()` returns PHP code baked into the article cache; the rendering happens at request time but the parsing happened at slice-save / cache-build. Supports nested REX_VARs (`REX_VIDEO[poster="REX_PIC[…]"]`) because REDAXO's tokenizer recurses.

2. **Post-render scan** (`View/EditorContentScanner`): runs in the `OUTPUT_FILTER` extension point in `boot.php`. Scans the final rendered HTML, regex-matches each `REX_PIC[…]` / `REX_VIDEO[…]` substring, and replaces with `<picture>` / `<video>` markup. Necessary because `rex_var::parse()` is never called on slice values, MetaInfo text, or YForm rich-text fields — only on module/article templates (`article_content_base.php:523`, `cache_template.php:29`). Without this pass, a tag typed into a rich-text editor stays literal in the rendered page.

   **Frontend only** (`!rex::isBackend()` in `boot.php`). Backend pages render tags as *source* — module edit textareas, slice edit forms — HTML-escaped (`REX_PIC[src=&quot;…&quot;]`). Scanning there logs bogus `ImageNotFoundException`s per page view (the regex stops at the first `]`, e.g. inside `REX_MEDIA[1]`) and, for unquoted `src`, injects `<picture>` markup into the textarea, which a save then persists over the tag. Backend slice previews that need rendering go through `BLOCK_PEEK_OUTPUT`. Don't remove the gate; if a backend page ever needs the scan, whitelist that page.

The post-render scan does NOT support:
- Nested REX_VARs inside attribute values (template-level vars have already resolved by output-filter time, so any nested REX_VAR in editor input never went through the cache-build pass either).
- `[` or `]` inside attribute values (same constraint as REDAXO's tokenizer).

Behavior on edge cases (post-render scan):
- Missing `src` → log warning, leave literal in place.
- `Image::picture` / `Video::render` throws → log via `rex_logger::logException`, leave literal in place.
- Empty render result (resolver couldn't load source, no usable widths) → leave literal in place. Different from the cache-build path, where empty silently emits empty — editor-input context favours visible failure so the editor can spot the typo.

The scanner cheap-skips with two `stripos` calls when neither marker substring is present, so pages without editor REX_VARs cost effectively zero. Pre-built `<picture>` markup from the cache-build path no longer matches the regex, so the two paths don't conflict.

#### `OUTPUT_FILTER` ordering

`boot.php` registers a single `OUTPUT_FILTER` closure that does three things in sequence:

1. `EditorContentScanner::scan($subject)` — frontend only (see "Post-render scan" above). Replaces editor REX_PIC/REX_VIDEO literals.
2. `TinymceImageScanner::scan($subject)` — frontend only, also gated by `Config::tinymcePictureEnabled()` (default off). Swaps `<img src="/media/<type>/<file>">` (tinymce's upload markup) for `Image::picture()`. `<type>` is `tiny` (hardcoded in tinymce's `assets/scripts/base.js` for mediapool-picked raster images) plus the upload type from tinymce's `media_upload_settings.upload_media_manager_type` config if set; neither is duplicated in our settings. Carries over `alt`, `class`, and tiny's display width (`width` attr, else `width:Npx` in `style`, px only) as `Image::picture(width:)`; the rest of `style` is dropped. **Height is deliberately ignored**: with both `width` and `height`, `RenderContext` derives a ratio and cover-crops when it differs from intrinsic by > `RATIO_EQUAL_EPSILON` (0.001) — tiny rounds the height, so passing it would push most tiny images into the crop path with ~1px crops and extra cache variants. `sizes` resolves `TinymceImageScanner::setSizes()` override → width-derived `auto, (max-width: Wpx) 100vw, Wpx` (`auto,` spelled out, since the renderer only prefixes it when `sizes` is absent) → `Config::tinymceSizes()` → addon default. Also runs on `BLOCK_PEEK_OUTPUT`.
3. `Preloader::drain()` + `</head>` injection.

Order matters: a `REX_PIC[..., preload="true"]` in editor content invokes `Image::picture(..., preload: true)` during the scan, which queues a preload `<link>` via `Preloader::queue()`. That queue MUST drain before the `</head>` injection runs — keep steps 1–2 before step 3.

## Glide and media gotchas

### Cache filesystem permissions

Three things have to align for cache files to be readable by Apache on shared hosting (Plesk, cPanel — PHP-FPM and Apache run as different users):

1. **Flysystem visibility = PUBLIC.** `LocalFilesystemAdapter`'s default `PortableVisibilityConverter` uses `Visibility::PRIVATE` for new directories (mode 0700) and 0644 for files but only if explicitly set in the write config. We pass `PortableVisibilityConverter::fromArray([], Visibility::PUBLIC)` via `Server::publicVisibility()` to set the *intent* to 0755 dirs / 0644 files. Source filesystems stay on the default — REDAXO's mediapool perms aren't ours to set.
2. **`umask(0022)` for the request body.** `LocalFilesystemAdapter::ensureDirectoryExists` calls `mkdir($path, 0755, true)` and `LocalFilesystemAdapter::writeToFile` calls `file_put_contents` without an explicit chmod after — so the process umask masks both. With umask 027 (Plesk default), the `mkdir(0755)` actually creates 0750 and Apache (different user) cannot traverse. `Endpoint::handle` wraps its body with `umask(0022)` / restore-in-finally so visibility intent and actual mkdir mode align.
3. **`install.php` migration.** The two above only affect *new* writes. Existing variant directories created before the fix shipped (currently 0700 on vincafilm.ch) need a one-shot recursive `chmod` to 0755 dirs / 0644 files. Migration runs on every install/reinstall, silently skips unfixable subtrees (`@chmod`).

Symptom of breakage: `[core:crit] (13)Permission denied: AH00529: ... pcfg_openfile: unable to check htaccess file, ensure it is readable and that ... is executable` in the Apache error log, plus 403s on cache hits. Apache walks up the directory tree on every request looking for .htaccess at every level; if any directory along the way is mode 0700, it 403s preemptively even though no `.htaccess` exists there.

### AVIF minimum dimension

libavif's encoder (the AV1 codec backing both Imagick's libheif binding and GD's `imageavif()`) rejects inputs below 16×16 with empty output, no exception. Default `image_sizes` `16,32,…` combined with `ratio="16:9"` produces h=9 at w=16 — the encoder returns nothing, Glide writes a 0-byte cache file, the browser sees a broken image when its `<picture>` source-picking logic lands on the 16w slot.

`RenderContext::buildSrcset()` filters AVIF variants where computed `h < 16` or `w < 16`. WebP / JPG / PNG / GIF have no such floor (libwebp / libjpeg-turbo / libpng accept arbitrarily small inputs) so their srcset keeps the full width pool. Browser falls through to WebP for slots where AVIF is filtered out.

The 16×16 floor is in the AV1 spec, not specific to a codec build. Don't unwind the filter as an "over-cautious heuristic" — it's a hard codec floor.

### AVIF encoding override

`Glide\SafeAvifEncoder` routes AVIF through GD's `imageavif()` on Imagick hosts, because some Imagick/libheif builds emit 0-byte AVIF. Don't remove it without re-verifying on the Plesk reference build — full rationale in `lib/Glide/CLAUDE.md`.

### Encoder capability detection

`Config::canServerEncode()` decides whether AVIF / WebP `<source>` elements are emitted. It mirrors **Glide's own driver selection** — Imagick when the extension is loaded, GD otherwise (`Glide\Server::create` line 94 / 155, matching `intervention/image` v3's two-driver universe). Detection per driver:

- **Imagick path**: `Imagick::queryFormats()`, cached request-scope via `imagickQueryFormatsCached()` (single instance per request, mirrors `media_negotiator/lib/Helper.php:216-228`).
- **Imagick AVIF alpha check**: without GD's `imageavif()`, AVIF also needs `imagickAvifKeepsAlpha()`. ImageMagick 6.9 (seen on Infomaniak, 6.9.11-60) lists AVIF but drops the alpha channel, so transparent images end up on black. The check encodes one transparent 64×64 image and looks for the AVIF alpha marker. The result is stored in the addon cache under a key made from the PHP and ImageMagick versions, because the encode takes 20–120 ms.
- **GD path**: `function_exists('imageavif' / 'imagewebp')` plus `gd_info()['AVIF Support']` / `['WebP Support']`.
- **Baseline (jpg/jpeg/png/gif)**: unconditionally true — short-circuits before either driver branch. Any sane host ships these via GD; an Imagick build that somehow lacks them would also break half of REDAXO.

`renderableFormats()` filters `Config::formats()` through `canServerEncode()`. Three consumers read it: `View\PictureRenderer`, `Pipeline\Preloader`, `Builder\ImageBuilder::resolveDefaultFormat`.

**Why there is no general encode probe.** 1.0.4 added a 1×1 pixel encode probe on top of `queryFormats()` to defend against the *theoretical* case of a registered-but-broken codec library. In practice that case never materialised — the AVIF failures originally blamed on it traced to directory permissions and umask handling (see "Cache filesystem permissions" above), not `queryFormats()` over-reporting. The probe itself produces real false negatives on libheif builds that reject sub-minimum dimensions: an Imagick-loaded server with working AVIF would have its `<picture>` output silently downgraded to WebP. Apart from the AVIF alpha check above, trust the metadata APIs; if a future encoder turns out to genuinely over-report, add a `try { (new Imagick())->setImageFormat($fmt)->getImageBlob(...) }` guard with a *real-sized* fixture image (e.g. 64×64), not 1×1.

### Glide closures

`setCachePathCallable()` requires a non-static closure and must not reference `self::` or `static::` inside the closure body.

Use:

```php
Server::cachePath(...)
// or
\Ynamite\Media\Glide\Server::cachePath(...)
```

Reason: Glide binds the closure to `League\Glide\Server`, which breaks static closures and rescopes `self::` / `static::`.

### Fit and focal points

- Glide accepts `fit=crop-X-Y`, but X/Y must be integers.
- Always use `FitTokenBuilder::build()`.
- Do not emit decimal focal coordinates.
- `fit=contain` does not letterbox; it only scales proportionally inside the requested box.

### Filter state

`Glide\Server::$activeFilterParams` is request-scoped static state.

- `Endpoint::handle()` sets it before `makeImage()`.
- `clearActiveFilters()` must run in `finally`.
- Tests that touch filtered Glide paths should reset it in `tearDown()`.

### Watermark manipulator (`Glide\Watermark`)

The in-place swap of Glide's stock watermark needs BOTH the `getApiParams()` override (adds `marks`) AND `$api->setApiParams()` after `setManipulators()`, or `marks` silently vanishes. Details in `lib/Glide/CLAUDE.md`.

### Animated images

Glide encodes only the first frame of animated GIFs; animated GIF/WebP sources never go through Glide.

- Animated WebP must use `AnimatedWebpEncoder` (`coalesceImages()` + `writeImages($path, true)`, atomic writes).
- Widths: 640, 1280, intrinsic (never upscaled). Cache paths: `{src}/animated.webp` = intrinsic width (legacy name, keeps 1.0.18 HTML valid), `{src}/animated-{w}.webp` for smaller ones. Not one of the four Glide shapes; the Endpoint serves cached files first and encodes only when encodable and the width is canonical and in the pool.
- Budget `animated_max_megapixels` (default 40; frames × w × h; 0 = never encode); above it the original is delivered as plain `<img>`. Cost ≈ 28 MB RAM / ≈ 0.14 s per source Mpx per width.
- Pre-warm on `MEDIA_ADDED` and `MEDIA_UPDATED` (only if file replaced), runs in any SAPI (failures are logged, never thrown), `set_time_limit(120)`.
- Preload: encodable animated sources preload the WebP via `imagesrcset`/`imagesizes`; other passthrough sources (SVG, GIF, over-budget/CDN animations) preload the original `?v=` URL; raster images unchanged (Glide variants).
- Passthrough (SVG/GIF/animated WebP) URLs carry `?v=<cacheBust>`; no LQIP for passthrough sources; dominant colour for GIF and animated WebP comes from the first frame (none for SVG); `art:` ignored for animated sources.
- Animated output is mediapool-only; external sources short-circuit.

### Colour handling

- Use `Imagick::COLORSPACE_SRGB` for user-visible colour extraction.
- Do not use `COLORSPACE_RGB`; it produces linear-light values that look too dark.
- Use `ImagickPixel::getColor(2)` to get 0–255 channel values.

### Focal-point metadata

The optional `focuspoint` addon stores focal points in `rex_media.med_focuspoint`; changing it does not touch file mtime.

Therefore:

- metadata/focal caches must not rely only on filename+mtime
- `MEDIA_UPDATED` and `MEDIA_DELETED` must call `CacheInvalidator::invalidate($filename)`
- old tiny sidecar orphans after file replacement or deletion are accepted; only the addon's own full clear (`CacheInvalidator::clear(keepSourceDerived: false)`) removes them

#### `_meta` sidecar TTL + failed-read sentinel

`MetadataReader::loadCachedMeta()` expires a `_meta` sidecar by age, on top of the
event-driven invalidation above. Two TTLs, both via `Config` accessors (`0` =
disabled), backing the two settings on the security tab:

- **Good entries** expire after `Config::metadataTtlSeconds()` (default 90 days) — a
  backstop, since `MEDIA_UPDATED`/`MEDIA_DELETED` already invalidate immediately.
  The sidecar holds only what follows from the file's bytes. The focal point is
  NOT in it: `MetadataReader::focalOf()` reads it from the loaded `rex_media` on
  every read. Keep it that way — `_meta/` survives keep-mode clears (the frame
  count of a 249 MB GIF costs ~4 s), so anything database-derived in it would
  go stale after a DB sync or import until the 90-day TTL.
- **Failed reads** expire after `Config::sentinelTtlSeconds()` (default 60s).
  `computeMeta()` marks a sidecar `failed: true` when `getimagesize()` fails and no
  format can be identified. Within the sentinel TTL the failure is reused without
  re-probing (no per-request hammering of a broken asset); after it, the asset is
  retried instead of staying stuck at `0×0` forever.

**The failure discriminator is `width===0 && height===0 && source_format==='unknown'`,
NOT just `0×0`.** SVG also reads as `0×0` (no raster dimensions) but resolves to
format `svg` via `mime_content_type`, so it stays a *good* entry on the long
metadata TTL. Do not simplify the check to `0×0` — that would put valid SVGs on the
60s sentinel TTL and re-probe them constantly. The `failed` flag rides in the
existing JSON sidecar; pre-existing sidecars without it read as good (backward
compatible). Regression guard: `MetadataReaderTest::testSvgIsNotTreatedAsFailed`.

### Video

- Preload MIME map:
  - `mp4`, `m4v` → `video/mp4`
  - `webm` → `video/webm`
  - `ogv`, `ogg` → `video/ogg`
  - `mov` → `video/quicktime`
- Unknown video extensions should omit the `type` attribute instead of guessing.
- Broken `<video poster>` URLs can collapse layout in WebKit/Blink.
- `VideoBuilder::validatePoster()` should drop definitely missing bare mediapool filenames.
- Existing bare filenames that do exist are still emitted as-is; symmetric poster resolution is out of scope for now.
- Recommended poster recipe: pass a generated URL via `Image::url(...)` or nested `REX_PIC[..., as='url']`.

## Config gotchas

### Checkboxes

`rex_config_form::addCheckboxField()` has three important storage states:

1. ticked → pipe-delimited string, e.g. `|1|`
2. unticked → `null`
3. never written → missing key, should fall back to defaults

Do not cast checkbox values with `(bool) (int)`. Use `Config::checkboxBool($key)`.

`rex_config::has()` cannot distinguish explicit `null` from a missing key. Use `array_key_exists($key, rex_config::get(ADDON))` when that distinction matters.

### Cache invalidation

- `CacheInvalidator::invalidate($filename)` deletes the variant directory and the current `_meta` sidecar.
- `CacheInvalidator::invalidateUrl($url)` drops the full external URL bucket.
- Variant directories are path-keyed and are the bulky part.
- Tiny old sidecar orphans after file replacement are accepted.
- `CacheInvalidator::invalidate($filename, fileReplaced: false)` does NOT delete `_color` / `_lqip` sidecars: neither depends on media metadata (focal point). With `fileReplaced: true` (`MEDIA_UPDATED` with a `filetype` param) it does — covers a replacement that keeps the mtime. `clear()` never follows symlinks.
- `CacheInvalidator::clear(bool $keepSourceDerived)` is the only whole-cache wipe; it also bumps the cache generation. Keep mode (`CACHE_DELETED` hook in `boot.php`, `ConfigForm` settings save) additionally preserves each external bucket's `_origin.bin` + `_manifest.json` (TTL/ETag handle staleness; manifests are not rewritten, so a fetch-failure sentinel survives). Full mode is the addon's clear button.
- Placeholder cache misses run through `Pipeline\RenderBudget` (200 ms per request, shared by colour and LQIP): past the budget a miss returns `''` and a later request fills it. It bounds when a generation may start, not its duration. CLI processes are unlimited unless `RenderBudget::reset()` is called. A generation that fails after ≥ 50 ms leaves a marker under `cache/_failed/` (`RenderBudget::failedMarkerFor()`) and is not retried for an hour; every clear removes the markers and `CacheInvalidator::invalidate()` / `invalidateUrl()` forget them per asset (otherwise it would eat the budget on every request). The `MEDIA_ADDED` / file-replacing `MEDIA_UPDATED` hook writes both placeholders up front via `RenderBudget::unlimited()`. Tests reset the static budget through `tests/Helpers/ResetRenderBudgetExtension`.
- The generic `CACHE_DELETED` hook (`boot.php`) wipes cache contents **except `_color/`, `_lqip/`, `_meta/` and the external origins** (see `clear()` above) — `_color/` and `_lqip/` are pure functions of the image bytes plus, for LQIP, config values that are part of its cache key since `Placeholder` CACHE_VERSION v3 (`lqip_width`/`lqip_quality`/`lqip_blur` in the hash). No config/DB staleness exists for a generic clear to cure, and regenerating either costs a synchronous per-image decode (LQIP additionally a webp encode) during the next HTML render. `_meta/` holds only byte-derived values (the focal point is read live), so it stays too. The addon's own clear-cache button (`pages/settings.security.php`) still deletes everything including `_color/`, `_lqip/` and `_meta/` — keep it that way as the escape hatch.
- `DominantColor` reads `<path>[0]` (first frame only; an animation would otherwise decode every frame) and writes the sidecar value `transparent` for images with transparent areas, which `generate()` maps to no colour. The alpha minimum is measured on the 50 px working copy with a 0.95 threshold, deliberately not at full resolution: real exports carry stray semi-transparent edge rows (`karte.png` on girodgruendisch: one row of 3000 px) that must keep their colour. Decode exceptions call `RenderBudget::rememberFailure()` so they are logged once per hour, not per render. A `background-color` stays visible behind transparent pixels, so don't drop the guard. The value is valid CSS on purpose: an older addon version reading the sidecar emits a harmless `background-color:transparent`.
- `Placeholder` applies the same transparency rule to the decoded LQIP (Imagick, else GD, so GD-only hosts are covered) and stores `data:,` as the "no LQIP" sidecar. Behind a transparent logo the LQIP shows as a blurred halo. `data:,` is deliberate: an older version reading it emits a harmless empty data URI instead of requesting a URL.
- `DominantColor` sets `jpeg:size` before `readImage()` so libjpeg does a DCT-scaled decode near thumbnail size instead of full resolution. Don't remove it as "redundant with `scaleImage`" — the full-res decode is the expensive part, not the scale.

## External fetch rules

- SSRF guard uses IPv4 `gethostbynamel()` and rejects loopback/private/link-local/CGNAT/multicast/broadcast ranges.
- The resolved IPv4 is passed through Symfony's `resolve` option to pin the connection and reduce DNS-rebinding risk.
- IPv6-only hosts currently fail validation. Add proper IPv6 block-listing before supporting them; do not disable SSRF protection.
- Enforce max body size in Symfony HTTP Client through `on_progress` throwing `TransportException`.
- Do not read-then-truncate large responses.
- Symfony request headers may appear either associative or as `Name: value` strings in tests; assertions must tolerate both shapes.
- `$response->getHeaders(false)` returns `array<string, list<string>>`.

## Common operations

### Add public API

- add method to `lib/Image.php` or `lib/Video.php`
- add matching builder method under `lib/Builder/`
- add integration test
- update README / CHANGELOG / CLAUDE if behaviour or conventions change

### Change default config

- update `Config::DEFAULTS`
- update typed accessor if needed
- update settings form field if user-editable
- add/adjust tests for parsing behaviour

### Add settings field

- add key constant in `Config.php`
- add default
- add typed accessor
- add field to the right `pages/settings.{tab}.php`
- use `rex_config_form`

### Add settings tab

- declare under `settings:` → `subpages:` in `package.yml`
- create `pages/settings.{name}.php`
- follow the existing form + `rex_fragment('core/page/section.php')` pattern

### Add Glide manipulator

- add class under `lib/Glide/`
- register in both `Server::create()` and `Server::createForExternal()`
- add tests for mediapool and external paths if behaviour differs

### Add source type

- implement `SourceInterface`
- add factory under `lib/Source/`
- route in `ImageResolver::resolve()`
- update `Server::for()` and `Server::glideSourcePath()`
- if the filesystem root differs from the mediapool root, add a per-bucket server factory like `createForExternal()`

### Add extension point

- register in `boot.php`
- keep frontend hooks extremely cheap on non-matching requests

### Cut a release

Use the `release` skill (`.claude/skills/release/SKILL.md`).

## Out of scope / v2 candidates

- boot-free cache-miss endpoint: a miss only truly needs the HMAC sign key
  (rex_config → DB) plus the media/cache dir paths — the transform is encoded
  in the signed path, filters in the `&f=` blob, the focal point in the fit
  token, and Imagick/Glide ship in our `vendor/`. `install.php` could emit a
  snapshot of those few values next to `_img/.bootstrap.php` (same
  `PortablePath` technique) and `_img/index.php` could verify + encode + serve
  without `core/boot.php`. Parked because the payoff is small (boot ~50–150ms
  vs 100ms–seconds encode; hits already bypass boot via the static fastpath
  and the endpoint's disk fastpath, and the per-variant lock bounds each
  distinct variant to one boot+encode ever) while the drift risk is total —
  a stale sign-key snapshot 403s every image on the site, and it must be
  regenerated on install, key rotation, AND every relevant settings save.
  Revisit only if profiling shows boot dominating (pages of many tiny
  variants where encode is ~10ms).
- symmetric mediapool resolution for existing bare-filename video posters
- IPv6 support in `SsrfGuard`
- shared default filters for all art-direction variants
- subtitle support for videos
- support for vidstack or similar custom video players (requires being able to emit attributes such as `id`, `data-poster` instead of native `poster`, and possibly emitting a non-standard wrapper instead of `<video>`)

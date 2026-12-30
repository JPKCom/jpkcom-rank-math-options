# JPKCom Rank Math Options – Developer Reference

## Plugin Overview

Small companion plugin that applies opinionated tweaks to [Rank Math SEO](https://wordpress.org/plugins/seo-by-rank-math/): it re-enables the robots.txt / .htaccess editors, strips Rank Math's credit lines from the front end, the sitemap and `llms.txt`, forces the anonymous usage tracking off, and removes the SEO node from the admin bar.

- **Text Domain:** `jpkcom-rank-math-options` (declared and loaded, but the plugin currently has **no** translatable strings)
- **Min PHP:** 8.3 | **Min WP:** 6.9
- **Required Plugin:** `seo-by-rank-math`
- **Network:** `true` (can be network-activated)

> **Verified against Rank Math 1.0.285** (2026-12-22, WordPress 7.2: every consumer below re-read in the source; live, the four `can_edit_file` cases, the opt-in event and the deletion of a stored opt-in). Before that 1.0.283 (2026-12-08 on WordPress 7.2-RC6: every consumer below still exists, two had moved by a few lines; live, all four filters return `true`, `Optin::can_track()` is `false` and the front end carries no credit comment; first verified against 1.0.275). Every hook below carries the Rank Math file and line that consumes it — check those first when a Rank Math update lands, because two of them had silently drifted before 1.0.10.
>
> Header: this plugin declares `Tested up to: 7.2` since 1.0.14, measured against WordPress 7.2-RC6 with WP-CLI 3.0.1 and Rank Math 1.0.283. Rank Math itself — a hard dependency via `Requires Plugins` — declares `Tested up to: 7.1` in 1.0.283.

---

## Architecture

Intentionally minimal: a flat list of filter and action registrations, plus the shared JPKCom GitHub updater class (downstream copy of upstream `jpkcom-post-filter`; do not edit per-plugin). SHA256 checksum verification is **mandatory** — a missing or unfetchable `checksum_sha256` aborts the update — and the verified temp file is returned from `upgrader_pre_download`, so WordPress installs exactly the bytes that were hashed.

```
Main file (jpkcom-rank-math-options.php)
├── Plugin header (incl. Requires Plugins: seo-by-rank-math, Network: true)
├── Constants (JPKCOM_RANK_MATH_OPTIONS_*)
├── plugins_loaded  → load_plugin_textdomain()
├── rank_math/can_edit_file                → __return_true
├── rank_math/frontend/remove_credit_notice → __return_true
├── rank_math/sitemap/remove_credit         → __return_true
├── rank_math/llms_txt/remove_credit        → __return_true
├── option_rank_math_mixpanel_optin         → __return_false  (PHP_INT_MAX)
├── default_option_rank_math_mixpanel_optin → __return_false  (PHP_INT_MAX)
├── pre_update_option_rank_math_mixpanel_optin → __return_false (PHP_INT_MAX)
├── rank_math_mixpanel_optin_changed (PHP_INT_MIN) → removes all listeners, so that the opt-in is not reported
├── admin_init      → delete a stored opt-in
├── deactivation    → delete it, on network deactivation for every site
├── admin_bar_menu  → remove_node( 'rank-math' ) (prio 999)
└── init @ priority 5: boot JPKComGitPluginUpdater
```

Rank Math writes its own hooks through `do_filter( 'frontend/remove_credit_notice' )` and friends; `Hooker::do_filter()` (`includes/traits/class-hooker.php:103`) prefixes `rank_math/`. Grepping the Rank Math source for the full filter name therefore finds nothing — search for the suffix.

---

## Constants

| Constant | Default | Purpose |
|----------|---------|---------|
| `JPKCOM_RANK_MATH_OPTIONS_VERSION` | matches the header `Version:` | Plugin version |
| `JPKCOM_RANK_MATH_OPTIONS_BASENAME` | `plugin_basename(__FILE__)` | Plugin basename |
| `JPKCOM_RANK_MATH_OPTIONS_PLUGIN_PATH` | `plugin_dir_path(__FILE__)` | Absolute path |
| `JPKCOM_RANK_MATH_OPTIONS_PLUGIN_URL` | `plugin_dir_url(__FILE__)` | URL |

---

## File Structure

```
jpkcom-rank-math-options/
├── jpkcom-rank-math-options.php    ← Main: header, constants, filters, updater bootstrap
├── includes/
│   └── class-plugin-updater.php    ← GitHub auto-updater (namespace: JPKComRankMathOptionsGitUpdate)
├── .github/
│   └── workflows/
│       └── release.yml             ← Build ZIP, generate manifest, deploy to gh-pages
├── phpdoc.xml                      ← phpDocumentor config
├── README.md                       ← Public-facing readme (also source for WP plugin modal)
├── CLAUDE.md                       ← This file
├── LICENSE                         ← GPL-2.0-or-later
└── .gitignore
```

---

## Plugin Updater

### Namespace
`JPKComRankMathOptionsGitUpdate\JPKComGitPluginUpdater`

### Manifest URL
`https://jpkcom.github.io/jpkcom-rank-math-options/plugin_jpkcom-rank-math-options.json`

### Features
- SHA256 checksum verification of downloaded ZIP (via `upgrader_pre_download`)
- Every remote URL is checked by pattern before use; the resolved address is checked by `wp_safe_remote_get()` and `download_url()` when something is requested
- Race-condition lock on manifest fetch (`*_lock` transient, 30 s)
- 24-hour transient cache of decoded manifest
- Comprehensive error logging when `WP_DEBUG` is on
- **Fail closed:** a missing `checksum_sha256`, or a manifest that cannot be fetched, aborts the update with a `WP_Error`. There is deliberately no "skip verification" fallback — that would let anyone able to alter the manifest disable the integrity check by dropping one field
- The verified temp file is returned from `upgrader_pre_download`, so WordPress installs exactly the bytes that were hashed (no second download)
- Failed manifest fetches are negatively cached for 1 h

### Hooks registered
| Hook | Purpose |
|------|---------|
| `plugins_api` | Supplies the "View Details" modal with remote plugin info |
| `site_transient_update_plugins` | Injects available update into WP's update transient |
| `upgrader_process_complete` | Clears manifest transient after a successful update |
| `upgrader_pre_download` | SHA256 checksum verification before installation (priority `PHP_INT_MAX - 100`) |
| `pre_set_site_transient_update_plugins` | Removes package URLs before the update transient is stored |
| `deleted_plugin` | Drops the per-request plugin scan |

**Family updates (updater 1.5.0).** WordPress only runs the code of active plugins, so the updater copy inside an inactive JPKCom plugin never runs and that plugin was never offered an update. Since 1.5.0 every copy registers in a shared registry (`$GLOBALS['jpkcom_git_updater_registry']`); the copy with the highest `UPDATER_VERSION` is elected leader (ties: the first registered) and serves every installed JPKCom plugin, active or inactive. A plugin counts as JPKCom when its Plugin URI is `https://github.com/JPKCom/<slug>` and it sits in the canonical `<slug>/<slug>.php` layout. The leader provides the update rows with icons, "View details" and the SHA-256 gate (`upgrader_pre_download` at priority `PHP_INT_MAX - 100`, which also hashes a package an earlier filter supplied instead of trusting it). All other 1.5+ copies stay passive; a plugin whose pre-1.5 copy is loaded keeps serving itself and the leader leaves it alone.
- Package URLs are removed before the update transient is stored (`pre_set_site_transient_update_plugins`) and re-injected on read. A request in which no 1.5+ copy is loaded therefore finds an empty package and core refuses the update ("Update package not available") instead of installing an unverified ZIP.
- Version-control checkouts (`.git`, `.svn`, `.hg`, `.bzr` as a directory **or a file** - in a Git worktree or submodule `.git` is a file; since updater 1.5.1, like WordPress 7.2's automatic updater; only the plugin's own directory, not its parents; core's `automatic_updates_is_vcs_checkout` filter applies) and renamed folders (e.g. `<slug>-main`) are told about a new release but never get a package (core shows "Automatic update is unavailable for this plugin", and the gate refuses an update through a stale row with core's `no_package` error): an update would wipe the working tree, or unpack into `<slug>/` and orphan the active plugin.
- Installs without a plugin name (`wp plugin install <url>`, the details modal) are claimed by the asset's file name `<slug>.zip`, as in 1.4, so every URL GitHub serves for a release asset (`releases/latest/download/`, any case, `www.`, `http`, a query string) must match the manifest checksum.
- Manifests are fetched while rendering update data only for users with `update_plugins`, in cron and in WP-CLI; an interactive request fetches at most 5 uncached manifests, and a host breaker (`jpk_git_update_host_fail`, 15 min) stops further reads after a transport error, a 429/5xx or a fetch slower than 3 s. Installs, updates and the details modal always may fetch: since 1.5.2 also within the hour after a failed fetch (`…_fail` holds back reads only), and an unreachable manifest is reported neutrally, not as a security problem. Core deletes the stored update data after a failed update, too, so a second click would find no row and answer "The plugin is at the latest version", and `wp plugin update <plugin>` "already updated"; for the plugin an update request or that command names (`is_update_requested()`; not `--all`, `--dry-run`, `--version`) the read may therefore ask like an action, and without an answer it adds a row without package for this request only. After an action got no answer from the host, the rest of that request does not ask again. The manifest cache (`jpk_git_update_<md5(slug)>`, shared with older copies) lives 24–30 h, spread per plugin.
- Multisite: at least one JPKCom plugin with updater 1.5+ must be network-active or active on the main site. A plugin that is active only on a subsite cannot serve updates (nothing is offered; nothing unverified is installed).
- **No DNS lookup outside a real request (1.5.2).** `wp_http_validate_url()` calls `gethostbyname()`, which PHP does not cache; the constructor used it in every request, so ten plugins cost ten lookups per page view and about 10 s each with a dead resolver, and then no copy registered - no checksum gate either. The constructor compares the manifest URL with `https://jpkcom.github.io/<slug>/plugin_<slug>.json` as text; package, banner and icon URLs are checked by pattern. The resolved address is still checked by `wp_safe_remote_get()` and `download_url()` at the moment of the request. Do not bring `wp_http_validate_url()` back into the class.
- **"Check again" (1.5.2)** (`load-update-core.php` with `force-check=1`, `update_plugins`, at most once a minute because the link has no nonce) lifts the failure markers and replaces every member's cached manifest in that request, starts no fetch after 12 s and stops at the host breaker. Slugs not reached stay in the site transient `jpk_git_update_recheck` (`at`, `due`); normal reads and cron fetch them under their usual limits, and the next click starts with them. A cached manifest is replaced, never deleted: a known update stays on offer when the host is down. A plugin whose loaded copy is older than 1.5 is not covered.
- Covered by `tests/test-updater-family.php`, identical in every JPKCom plugin (272 checks, red against 1.4.0; the three Git-worktree checks are red against 1.5.0, the sections marked 1.5.2 against 1.5.1; `UPDATER_OLD_FILE=<older updater>` also runs a real older copy beside it, in both load orders). Measured live on WordPress 7.1.3, single site and multisite.

---

## Release Workflow

**Actions are pinned to commit SHAs.** Every `uses:` line in `.github/workflows/` references a 40-character commit SHA instead of a tag (`@v4`), with the version as a trailing comment. A tag is a movable pointer and can be repointed; a SHA cannot. Since the release workflow builds the plugin ZIP **and** the SHA256 checksum the auto-updater trusts, a compromised action would ship a tampered ZIP together with a matching checksum — the checksum secures the transport, the pinning secures the build. `.github/dependabot.yml` keeps the pins current weekly in one combined PR; when updating, always change the SHA *and* the version comment together.

**CI** (`.github/workflows/ci.yml`) runs on every pull request *and* on every push to `main` — a required status check only covers pull requests, so a direct push with bypass rights would otherwise skip the checks entirely. It runs `php -l` over all PHP files; flags invalid named arguments to internal PHP functions (catches `sprintf(format:, values:)` → `ArgumentCountError`, which `php -l` does not see); validates the YAML of every `.github` file; asserts every action is pinned to a 40-character commit SHA; and executes `tests/test-*.php` where present. It also checks that the version is the same everywhere (`.github/check-versions.sh`, identical in every JPKCom plugin). **A tag is built only after these checks:** `release.yml` calls this workflow first (`workflow_call`), and its build stops before anything is published unless the tag equals all version places and the changelog has no "unreleased" heading left. **Everything is built and checked before anything is published:** `.github/release-manifest.py` reads the metadata only above the first `## ` heading of `README.md`, writes all JSON with `json.dumps()` and compares the finished manifest with the tag and the ZIP; only the upload and the deployment follow. Until December 2026 the manifest was put together as text after the release was public, and one double quote in a `**Word:** text` line anywhere in the README would have left a public version that no site is ever offered. If the upload or the deployment fails, "Re-run failed jobs" on that run completes the release, no new version needed: the same commit gives the same ZIP and checksum. Do that only for the newest tag; the run of an older one would deploy the older manifest. Covered by `tests/test-release-checks.php`, identical in every JPKCom plugin.

**Dependabot auto-merge** (`.github/workflows/dependabot-auto-merge.yml`) merges only `semver-patch` and `semver-minor`, and only PRs from `dependabot[bot]` in this repo — never from forks. Major updates get a comment and stay manual. Two repo settings are prerequisites, otherwise this is useless or outright dangerous: "Allow auto-merge" must be enabled, and branch protection must list `CI / Lint & Guards` as a **required status check** — without it `gh pr merge --auto` merges *immediately*, since there is nothing left to wait for. Together with `cooldown: default-days: 7` no action release is adopted during its first week.

Triggered by **pushing a `v*` tag** — that tag push is the only trigger, and the workflow creates the GitHub release itself. Do **not** create the release by hand first. Pipeline:

1. Checkout + setup PHP 8.3, Python 3, Pandoc, jq, GraphViz
2. Extract metadata/sections from `README.md` into `gh-pages-json/`
3. Build plugin ZIP via `rsync` into a staging dir named after the repo slug (so WordPress recognises the update directory), then `zip` in a fixed order and with the time of the commit, so the same commit gives the same ZIP
4. Generate SHA256 of ZIP
5. Generate `plugin_<slug>.json` manifest (`.github/release-manifest.py`) with `download_url`, `checksum_sha256`, sections, contributors, banners, icons
6. Generate PHPDoc via `phpDocumentor.phar` using `phpdoc.xml`
7. Check the finished manifest against the tag and the ZIP
8. Upload ZIP + `.sha256` to the GitHub release
9. Publish `gh-pages-deploy/` (manifest + html + docs + assets) to the `gh-pages` branch. The documentation page (`index.html` there) is README.md through `.github/docs-page.html` and `.github/docs-page.lua`, styled by [JPKCSS](https://jpkcom.github.io/jpkcss/); both files are identical in every JPKCom plugin.

### Manifest fields consumed by the updater
`name`, `display_name`, `slug`, `version`, `download_url`, `checksum_sha256`, `requires`, `tested`, `requires_php`, `author`, `author_profile`, `contributors`, `tags`, `license`, `license_uri`, `text_domain`, `domain_path`, `network`, `requires_plugins`, `homepage`, `last_updated`, `sections.{description,installation,changelog,faq}`, `readme_html`, `banners.{low,high}`, `icons.{1x,2x,default}`.

---

## Filters & actions applied to Rank Math

| Hook | Value | Consumed by (Rank Math 1.0.285) | Effect |
|------|-------|--------------------------------|--------|
| `rank_math/can_edit_file` | `__return_true` | `Helper::is_edit_allowed()`, `includes/helpers/class-conditional.php:160` | Keeps the robots.txt / .htaccess editors usable — see the caveat below |
| `rank_math/frontend/remove_credit_notice` | `__return_true` | `Head::credits()`, `includes/frontend/class-head.php:415` | Removes the "Search Engine Optimization by Rank Math" HTML comment |
| `rank_math/sitemap/remove_credit` | `__return_true` | `class-sitemap-xml.php:113`, `sitemap-xsl.php:126` and `:214` | Removes the generator credit from the sitemap XML and its stylesheet |
| `rank_math/llms_txt/remove_credit` | `__return_true` | `LLMS_Txt::add_header_content()`, `includes/modules/llms/class-llms-txt.php:162` | Drops the intro line + blank line so `llms.txt` opens with the site H1, as the format expects |
| `option_rank_math_mixpanel_optin` `default_option_…` `pre_update_option_…` | `__return_false` (`PHP_INT_MAX`) | `Optin::can_track()` / `::is_enabled()`, `vendor/wp-media/wp-mixpanel/src/Optin.php:56` and `:37` | Forces the anonymous usage tracking off, and keeps the stored value from ever becoming true |
| `rank_math_mixpanel_optin_changed` (`PHP_INT_MIN`) | `remove_all_actions()` | fired by `Optin::enable()`, `Optin.php:77`; listener `Tracking::track_optin_change()`, `includes/class-tracking.php:81` | The opt-in click sends no consent event |
| `admin_bar_menu` (prio 999) | `remove_node( 'rank-math' )` | `Admin_Bar_Menu::MENU_IDENTIFIER`, registered at prio 100 | Removes Rank Math's top-level admin bar node |

### `can_edit_file` overrides a hardening constant — read this before changing it

Rank Math's default is not "hidden on multisite", as this file claimed until 1.0.10. In 1.0.283 and 1.0.285 it is (1.0.275 still read `DISALLOW_FILE_MODS` directly):

```php
( ! defined( 'DISALLOW_FILE_EDIT' ) || ! DISALLOW_FILE_EDIT ) &&
wp_is_file_mod_allowed( 'rank_math_can_edit_file' )
```

`wp_is_file_mod_allowed()` is false with `DISALLOW_FILE_MODS` and whenever the `file_mod_allowed` filter says so (hosts use it to lock sites). Without any of these the result is already `true`, so **the filter's only possible effect is to override an explicit lock**, the host's included (measured: `is_edit_allowed()` is `true` with the plugin and `false` without it in all three cases). On such a site this plugin re-opens Rank Math's `.htaccess` editor for anyone holding Rank Math's own capability — and on Apache, `.htaccess` is effectively server configuration. That is the deliberate purpose of the plugin, but it is a trade, not a convenience. If it should ever be narrowed, the obvious line is to keep overriding `DISALLOW_FILE_EDIT` while respecting the stronger `DISALLOW_FILE_MODS`.

Multisite has rules of its own, which this plugin does not touch: `Option_Center::remove_unwanted_general_tabs()` always removes the robots.txt tab there, and the .htaccess tab for users without `edit_htaccess`.

### Two hooks that can look broken but are not

Neither could be demonstrated through output on the `posts.ddev.site` test instance, for reasons outside this plugin. Verify them at the filter level before concluding they are dead:

- **Frontend credit:** `speed-booster-pack` runs an HTML minifier (`includes/classes/class-sbp-html-minifier.php`) that strips HTML comments, so the credit is absent with or without this plugin.
- **Admin bar node:** Rank Math's own setting `general.admin_bar_menu` was already `false` there, so `Admin_Bar_Menu::add_menu` registers nothing and there is no node left to remove.

### Telemetry: why the option name matters

Up to 1.0.9 this plugin rewrote a `usage_tracking` key inside `rank-math-options-general`. That was inert. The settings field is declared `'save_field' => false` (`includes/settings/general/others.php:104` in 1.0.283), is never written to that option — the raw database value has no such key — and its displayed state comes from `escape_cb` reading `get_option( 'rank_math_mixpanel_optin' )`. Nothing consults `rank-math-options-general` for the tracking decision.

Measured against 1.0.275 before the fix: with tracking opted in, `Optin::can_track()` returned `true` while this plugin was active. Filtering the read of `rank_math_mixpanel_optin` covers both `can_track()` and `is_enabled()`; `pre_update_option_*` additionally means an opt-in never lands in the database.

**The opt-in event (since 1.1.0).** `Optin::enable()` calls `update_option()`, does not look at the result and fires `rank_math_mixpanel_optin_changed`; Rank Math's listener sends "WordPress Plugin Data Consent Changed" to Mixpanel without checking the stored state. All other events go through `track_event()`, which does check it. Our callback runs first (`PHP_INT_MIN`) and removes all listeners at that moment, so it does not matter when Rank Math registers its own, and the analytics host does not either (it changed twice between 1.0.260 and 1.0.285). Measured with an HTTP interceptor against 1.0.260, 1.0.275, 1.0.283 and 1.0.285, through the REST route `setupWizard/updateTrackingOptin` and the settings' `rank_math/settings/before_save`: 2 and 1 requests with 1.0.14, none now. To test on a fresh site, set the option `rank_math_registration_skip`; without it Rank Math does not load its tracking at all and the test proves nothing.

**An opt-in from before (since 1.1.0).** Read filters only hide a stored `1`; Rank Math cannot delete it (`disable()` returns early on a value that already reads false), and it counted again after deactivation. It is deleted on `admin_init` and on deactivation. No activation hook: it does not run on updates. No "done" flag: it would be a database row of its own and would miss a value that an import brings back; `delete_option()` without a row is one indexed query. Residue, named in the README: files removed without deactivation before anybody opened the admin area.

---

## Security Checklist

- `declare(strict_types=1)` in every PHP file
- Typed function signatures throughout
- All remote URLs are checked by pattern before use; the resolved address is checked by `wp_safe_remote_get()` and `download_url()` when something is requested
- Remote manifest values sanitized (`sanitize_text_field`, `esc_url_raw`, `wp_kses_post`, `sanitize_key`, `sanitize_title`)
- SHA256 checksum verification on plugin update packages
- Plugin header declares `Requires Plugins: seo-by-rank-math` so WP enforces the dependency

---

## Tests

`tests/test-hooks.php` runs standalone — no WordPress and no Rank Math. It stubs the WordPress functions the main file touches at load time, requires the plugin, then asserts hook names and priorities and invokes every callback: the three telemetry filters (including that a stored `true` still reads as `false`), the four Rank Math filters, the admin bar node removal, the updater bootstrap priority, the text domain path, and that the version constant matches the header. It also asserts the *absence* of the two constructs 1.0.9 relied on — `template_redirect` buffering and the `option_rank-math-options-general` filter. It also fires `rank_math_mixpanel_optin_changed` with a listener registered after ours, and runs the deletion of a stored opt-in for one site and for a network of 150. 22 cases; 4 of them fail against 1.0.14. CI runs it on every pull request and push to `main`.

```bash
php tests/test-hooks.php   # exit 0 = green
```

What the suite cannot cover is whether Rank Math still fires these hooks. That is the part that drifts, and it needs a real instance — see the file/line references in the hook table above.

---

## Release checklist

1. Bump the version in five places:
   - Plugin header `Version:`
   - Plugin header `Stable tag:`
   - Constant `JPKCOM_RANK_MATH_OPTIONS_VERSION`
   - `phpdoc.xml` `<version number="…">`
   - `README.md` — `**Version:**` and `**Stable tag:**`
2. Add a `### x.y.z` section to `## Changelog` in `README.md`
3. Run `php tests/test-hooks.php`
4. Commit, then push the tag `vx.y.z` — the workflow builds the ZIP, manifest and docs, creates the release and deploys to `gh-pages`

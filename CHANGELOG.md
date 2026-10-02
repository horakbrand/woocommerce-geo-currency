# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

> **Note on version numbers:** this file tracks the *repository's* release version (also what the release badge in [README.md](README.md) shows). The two plugin files each carry their own, independent `Version:` header in their file docblock, since they can be updated on different schedules — see [README → Versioning](README.md#-versioning).

## [Unreleased]

### Changed

- **`plugin-cz/`: the visitor's country is now cached in a `crx_geo_country` cookie (24 h), bumped to 2.1.0.** Previously `crx_geo_country()` called `WC_Geolocation::geolocate_ip()` on every page load, which without a local MaxMind database means an external HTTP request on every request. Now:
  - `crx_geo_country()` first reads the `crx_geo_country` cookie and only falls back to `WC_Geolocation::geolocate_ip()` when it's missing.
  - After a successful lookup, the `wp` hook schedules a new `crx_cache_geo_country_cookie()` helper that writes the cookie via JS in `wp_footer` (priority 4, i.e. before the currency cookies at priority 5).
  - The cache lifetime comes from a new `crx_geo_country_cache_ttl()` config function (default `HOUR_IN_SECONDS * 24`), deliberately separate from — and much shorter than — the 30-day `crx_geo_cookie_ttl()` for currency/language cookies, so a visitor who travels gets re-geolocated within a day.
  - Currency mapping, the cart-safe `wcml_client_currency` filter, and language switching are unchanged. `plugin-cz/cx-geo-lang-currency-clone.code-snippets.json` regenerated to match.

### Fixed

- **`plugin/cx-geo-currency.code-snippets.json` shipped stale, buggy code.** Its embedded `code` field still called `crx_glc_set_wcml_runtime_currency()` directly from `crx_glc_force_geo_currency()` — the exact call the `3.0.1` fix removed because it re-triggers WCML's currency-change handling mid-request and empties the cart. Anyone who installed the universal variant via Code Snippets import (rather than the plugin file) was getting the pre-`3.0.1` behavior. Regenerated the `code` field from the current, fixed `plugin/cx-geo-currency.php` so the two stay in sync.
- **`plugin-cz/cx-geo-lang-currency-clone.code-snippets.json` wasn't valid JSON at all** — it was the plugin's raw PHP body saved with a `.json` extension, so importing it into Code Snippets would fail outright. It wasn't referenced anywhere in the README (the CZ install instructions have you paste the `.php` file's code directly), so this had no live impact, but it's now a proper Code Snippets export, matching the universal variant's file format, with `code` generated from the current `plugin-cz/cx-geo-lang-currency.php` — logic and comments untouched.

### Added

- `.github/workflows/ci.yml` — CI that lints both plugin PHP files (`php -l`) across PHP 7.4–8.3 on every push and pull request.
- Standard community-health files: `CONTRIBUTING.md`, `SECURITY.md`, `.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE.md`, `.github/CODEOWNERS`, `.editorconfig`.
- A "Versioning" section in the README explaining the repo-level vs. per-plugin version numbers.

### Changed

- README overhauled: live GitHub badges (release, CI, license, issues) instead of static text, clearer structure.
- Fixed the `Plugin URI` in `plugin/cx-geo-currency.php`, which pointed at a stale org/repo name (`Braska-CX/woocommerce-geo-lang-currency`); now points at the actual repo, `Braska-botmaker/woocommerce-geo-currency`. Bumped to **1.0.2** (no logic changes).
- Renamed the `Plugin Name` in both plugin headers (and everywhere it's echoed in README.md / `plugin/cx-geo-currency.code-snippets.json`) from **CRX** Geo Currency / Geo Lang Currency to **CX** Geo Currency / Geo Lang Currency. Purely a display-name correction — the internal `crx_glc_*`/`crx_geo_*` function and filter names are unchanged, so no existing `crx_glc_config` customization breaks.
- Fixed the same stale repo name in this changelog's issue #1 link.
- Standardized author metadata across both plugin headers and the README to **Matěj Horák (Horabrand)**, [horakbrand.cz](https://www.horakbrand.cz), [@Braska-botmaker](https://github.com/Braska-botmaker) — `plugin-cz/`'s header previously just said `Author: CRX`.

## [3.0.1] - Universal plugin + legacy CZ plugin

### Fixed

- **Critical: added products were immediately removed from the cart.** The `add_action('wp', ...)` safety-net hook ran on every frontend request, including `wc-ajax=add_to_cart` (WooCommerce defines `DOING_AJAX` for these too, but the hook never checked for it). It called WCML's `set_client_currency()` a second time in the middle of the add-to-cart request; WCML treats that as a currency change and empties the cart to avoid mixing prices from different currencies — deleting the item that had just been added. Fixed in both `plugin/cx-geo-currency.php` (v1.0.1) and `plugin-cz/cx-geo-lang-currency.php` (v2.0.1) by skipping the hook entirely on `wp_doing_ajax()`. The primary fix (the `wcml_client_currency` filter) already sets the currency correctly during `init`, before the cart is touched, so nothing is lost by skipping the safety net on AJAX requests. See [issue #1](https://github.com/Braska-botmaker/woocommerce-geo-currency/issues/1).

### Changed

- `plugin-cz/` is no longer guaranteed byte-for-byte identical to the original snippet — this bug affected the live production deployment of that variant, so it received the same fix as the universal plugin. No other logic, naming, or comments were touched.

## [3.0.0] - Universal currency plugin + repo restructure

### Added

- Repository restructured into `plugin/` (universal, English, currency-only) and `plugin-cz/` (legacy, Czech, currency + language) variants.
- New **universal** plugin (`plugin/cx-geo-currency.php`): fully in English, and configurable for any country/currency combination through a single `crx_glc_config` filter instead of hardcoded values. Scope is intentionally currency-only.
- Currency mapping, default currency, cookie TTL, and the bot-detection pattern are all filterable — no code edits required for typical setups.
- Valid, importable Code Snippets JSON export for the universal plugin (`plugin/cx-geo-currency.code-snippets.json`).
- MIT `LICENSE`, `.gitignore`, and this `CHANGELOG.md`.
- Credited the original author, Matěj Horák, and noted that the original snippet was built for Crystalex (crystalexcz.com).

## [2.0.0] - Legacy CZ plugin

- Fix for currency not being applied correctly on a visitor's very first pageview (see `plugin-cz/`).

## [1.0.0] - Legacy CZ plugin

- Initial release: geolocation-based currency switching (CZ→CZK, else EUR) and browser-language-based language switching (cs/sk→cs, else en) for WooCommerce + WPML/WCML.

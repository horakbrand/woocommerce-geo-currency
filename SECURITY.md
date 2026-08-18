# Security Policy

## Supported versions

This repository ships two independent plugin variants, each with its own version number (see [README → Versioning](README.md#-versioning)). Only the **latest commit on `main`** of each variant is supported — there are no maintained older branches.

| Variant | Supported |
|---|---|
| `plugin/cx-geo-currency.php` (universal) | ✅ latest on `main` |
| `plugin-cz/cx-geo-lang-currency.php` (legacy CZ) | ✅ latest on `main` |

## Reporting a vulnerability

Please **do not** open a public issue for security vulnerabilities.

Instead, use GitHub's private reporting:

1. Go to the [Security tab](https://github.com/Braska-botmaker/woocommerce-geo-currency/security) of this repository
2. Click **"Report a vulnerability"**

You should get an initial response within a few days. If the issue is confirmed, a fix will be released and credited to you (unless you'd prefer to stay anonymous).

## Scope

This is a small WordPress/WooCommerce snippet, not a network service — realistic concerns are things like:

- Cookie handling (`crx_glc_output_js_cookie_helpers`, `crx_glc_get_cookie`) and any injection/XSS vector through them
- The bot-detection regex (`bot_pattern`) being bypassed to manipulate pricing logic
- Any way visitor-controlled input (IP, User-Agent, cookies) could influence server-side behavior beyond currency selection

General WordPress core, WooCommerce, or WPML/WCML vulnerabilities are out of scope here — please report those upstream.

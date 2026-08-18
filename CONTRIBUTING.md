# Contributing

Thanks for considering a contribution! This is a small, focused repository — two PHP snippets, no build step — so the process is intentionally light.

## Before you start

- For anything beyond a typo fix, please [open an issue](https://github.com/Braska-botmaker/woocommerce-geo-currency/issues) first to discuss the change. It avoids wasted work if the approach needs adjusting.
- Read [README → Code structure](README.md#-code-structure) to see how the universal plugin is organized.

## Which variant to touch

- **`plugin/` (universal)** — the actively developed variant. Most contributions should target this one.
- **`plugin-cz/` (legacy)** — kept intentionally frozen for existing installs that depend on its exact, hardcoded behavior. Only touch it for a genuine bug that also affects production use (see [CHANGELOG](CHANGELOG.md) for precedent); don't refactor it or "improve" it stylistically.

## Making a change

1. Fork the repo and create a branch off `main`
2. Make your change
3. Lint it: `php -l plugin/cx-geo-currency.php` (and/or the `plugin-cz/` file if that's what you touched) — the same check CI runs
4. Update `README.md` if you changed behavior, and add an entry under `## [Unreleased]` in `CHANGELOG.md`
5. If you changed a plugin file's logic, bump its `Version:` header in that file's docblock
6. Open a pull request describing the change and, if it fixes a bug, how to reproduce the original issue

## Code style

- Match the existing style in the file you're editing (4-space indent, `snake_case` functions prefixed `crx_glc_`/`crx_geo_`)
- Keep the universal plugin's behavior filterable via `crx_glc_config` rather than hardcoding new values
- No external dependencies, no build step — the plugin files must keep working as a single, copy-pasteable PHP file

## Reporting bugs

See [README → Reporting bugs](README.md#-reporting-bugs) for what to include. For security issues, see [SECURITY.md](SECURITY.md) instead of opening a public issue.

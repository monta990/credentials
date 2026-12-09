# HANDOFF — Credentials 1.0.3 (GLPI CSP compatibility)

## Current state

- Plugin version: 1.0.3
- GLPI compatibility: 12.0.4 or newer within the 12.0.x series (CSP and `csp_nonce()` are available from GLPI 12.0.4)
- Minimum PHP: 8.3
- Source language: English; translations: es_ES, es_MX and fr_FR
- License: GPL-3.0-or-later

## CSP remediation

- Declare strict compatibility with `'csp_compliant' => true` in `plugin_version_credentials()`.
- Add `nonce="{{ csp_nonce() }}"` to external script tags directly rendered by Twig in the credential details, form and linked-items views.
- Keep JavaScript loaded through the `ADD_JAVASCRIPT` hook unchanged; GLPI attaches the page nonce to scripts loaded through that hook.
- No inline event handlers or `javascript:` URLs were identified in the reviewed plugin templates. No inline script blocks are used.

## Validation and deployment

- Package validation checks the CSP declaration and verifies every Twig `<script>` tag uses `csp_nonce()`.
- CI runs blocking TwigCS against every plugin template with GLPI's official `Glpi\Tools\GlpiTwigRuleset` from the `12.0/bugfixes` branch. This includes the GLPI CSP nonce rule; `--severity info` makes even informational findings fail CI, and no legacy Twig baseline is allowed.
- CI exposes `credentials-1.0.3.zip` and `credentials-1.0.3.zip.sha256` as separate artifact files (no wrapper ZIP). `.github/workflows/release.yml` attaches both files to a GitHub Release when the matching numeric tag is pushed.
- CI checks PHP syntax/regressions, JavaScript syntax/tests, XML/package structure, translation catalogs, PHPCS, PHPStan, TwigCS and creates the installable ZIP artifact.
- Install the generated `credentials-1.0.3.zip` on a GLPI 12.0.4+ staging instance with CSP enabled. Browse credential detail, create/edit form, linked-items modal and configuration pages; inspect browser console and GLPI logs for CSP violations/deprecation warnings.
- Back up the GLPI database and matching `glpicrypt.key` before deployment. Upgrade in place; do not uninstall.

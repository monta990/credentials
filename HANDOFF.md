# HANDOFF — Credentials 1.0.3 (GLPI CSP compatibility)

## Current state

- Plugin version: 1.0.3
- GLPI compatibility: 12.0.0 or newer within the 12.0.x series; CSP is available from GLPI 12.0.4
- Minimum PHP: 8.3
- Source language: English; translations: es_ES, es_MX and fr_FR
- License: GPL-3.0-or-later

## CSP remediation

- Declare strict compatibility with `'csp_compliant' => true` in `plugin_version_credentials()`.
- Generate the external script tags for credential details, forms and linked-items views with GLPI's `Html::script()` helper in the PHP controller. The helper adds the page nonce automatically when CSP is enabled (GLPI 12.0.4+), while remaining available on GLPI 12.0.0–12.0.3.
- Do not call Twig's `csp_nonce()` from these templates: that function is unavailable before GLPI 12.0.4.
- Keep JavaScript loaded through the `ADD_JAVASCRIPT` hook unchanged; GLPI attaches the page nonce to scripts loaded through that hook.
- No inline event handlers or `javascript:` URLs were identified in the reviewed plugin templates. No inline script blocks are used.

## Validation and deployment

- Package validation checks the CSP declaration, the three `Html::script()` calls, and the corresponding trusted Twig output variables. Credential Twig templates do not contain literal `<script>` elements.
- CI runs blocking TwigCS against every plugin template with GLPI's official `Glpi\Tools\GlpiTwigRuleset` from the `12.0/bugfixes` branch. This includes the GLPI CSP nonce rule; `--severity info` makes even informational findings fail CI, and no legacy Twig baseline is allowed.
- CI exposes `credentials-1.0.3.zip` and `credentials-1.0.3.zip.sha256` as separate artifact files (no wrapper ZIP). `.github/workflows/release.yml` attaches both files to a GitHub Release when the matching numeric tag is pushed.
- CI checks PHP syntax/regressions, JavaScript syntax/tests, XML/package structure, translation catalogs, PHPCS, PHPStan, TwigCS and creates the installable ZIP artifact.
- Verify installation and normal functionality on GLPI 12.0.0 (the declared minimum).
- For CSP acceptance, install on GLPI 12.0.4+ with CSP enabled and all other active plugins declaring CSP compatibility. Browse credential details, create/edit forms, linked-items modal and configuration pages with browser developer tools open; inspect the console for blocked scripts and GLPI logs for CSP-related deprecation warnings.
- Back up the GLPI database and matching `glpicrypt.key` before deployment. Upgrade in place; do not uninstall.

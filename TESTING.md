# Credentials — Testing guide

## Required CI gates

Every push and pull request runs the PHP 8.3–8.6 compatibility matrix, JavaScript
syntax/regression checks, package and translation validation, PHPCS, PHPStan,
and GLPI TwigCS. Branch pushes, tag pushes and pull requests trigger CI. The
package job depends on all validation jobs, including the Twig quality gate.
It uploads `credentials-<version>.zip` and
`credentials-<version>.zip.sha256` as separate standalone artifacts, without
a nested Actions ZIP.

## Twig quality

All files under `templates/` are linted using GLPI's official
`Glpi\Tools\GlpiTwigRuleset` from the `12.0/bugfixes` core branch. The gate
is blocking and rejects findings at every severity, including informational
findings. The `--severity info` option is required because TwigCS tolerates
informational findings by default when that threshold is omitted.

The GLPI ruleset includes:
- Twig style and naming rules.
- GLPI-specific template conventions.
- CSP validation that rejects `<script>` elements without
  `nonce="{{ csp_nonce() }}"`.

Run the identical check locally with a GLPI 12.0 core checkout whose Composer
development dependencies are installed. Place this plugin under
`plugins/credentials` and execute from the GLPI root:

```bash
vendor/bin/twigcs \
  --ansi \
  --no-interaction \
  --severity info \
  --ruleset='Glpi\Tools\GlpiTwigRuleset' \
  plugins/credentials/templates
```

The `Build final installable ZIP and checksum` job publishes both final files
as a flat Actions artifact. Release publication attaches the same ZIP and
checksum files to GitHub Releases.

Do not add Composer manifests or vendor dependencies to the installable plugin.
TwigCS is a development-only tool supplied by the GLPI core checkout.

## Runtime acceptance

Static checks do not replace browser/database tests on a staging installation.
Verify installation, in-place upgrade and the main credential workflows on
GLPI 12.0.0, which remains the declared minimum. Separately verify CSP behavior
on GLPI 12.0.4+ with CSP enabled and all other active plugins declaring
compatibility: browse credential details, create/edit forms, linked-items
modal and configuration pages with browser developer tools open, check for
blocked scripts in the console, and inspect GLPI logs for CSP-related
 deprecation warnings. Also verify ticket/problem/change tabs, profile
permissions, reveal/re-authentication, backup/import and lifecycle reminders.

## Release publication

Pushing a numeric version tag such as `1.0.3` starts `.github/workflows/release.yml`. It verifies that the tag matches `PLUGIN_CREDENTIALS_VERSION`, revalidates the package, builds the final ZIP and SHA-256, and attaches both assets to the matching GitHub Release. The workflow can also be run manually with an existing tag. It never publishes a release from a pull-request event.

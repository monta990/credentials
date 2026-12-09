# Universal GLPI plugin testing and code-quality standard

This policy applies to every GLPI plugin maintained in this account. Validation
is adapted to each plugin's features, supported GLPI branches, declared PHP
minimum, and owned frontend assets.

## Compatibility matrix

1. Every stable PHP minor version from the plugin's declared minimum through
   the newest stable release is a blocking CI target. Do not skip stable
   intermediate minors.
2. Newer available PHP development builds (alpha, beta, RC, nightly or
   development snapshots) are visible, non-blocking compatibility signals
   until they become stable.
3. Every GLPI version declared by the plugin is tested against its matching
   upstream branch and a PHP version supported by that GLPI branch.
4. Update the matrix and release metadata together when compatibility changes.
   Never claim an untested runtime combination.

## Required validation layers

- **PHP syntax:** lint all first-party PHP files, including tests and CI helper
  scripts. Run deprecated-syntax reporting where GLPI tooling supports it.
- **PHP style:** use the style checker and committed ruleset that actually exist
  in each plugin repository. Credentials uses PHPCS 4 with
  `phpcs.xml.dist`; its CI job is blocking. Do not document PHP-CS-Fixer,
  formatter configuration or a style baseline unless the corresponding
  configuration files and CI enforcement are present in that repository.
- **PSR-4:** class-like files under src/ must match their case-sensitive
  directory namespace and filename. Validate resolution with Composer's
  ClassLoader using GLPI's namespace-to-src mapping. This is a loader-contract
  check; it does not claim that a full database-backed GLPI installation was
  booted.
- **Twig:** lint every owned Twig template with GLPI's official TwigCS ruleset
  (`Glpi\Tools\GlpiTwigRuleset`). The gate is blocking and must report zero
  violations at every severity, including informational findings. Use
  `--severity info`; TwigCS tolerates informational findings by default unless
  this threshold is specified. The GLPI ruleset includes the CSP nonce rule,
  so script tags without the required `csp_nonce()` nonce are rejected. Any legacy baseline must be explicit, measured, visible,
  non-increasing and reduced in follow-up work. Templates with no baseline are
  blocking.
- **JavaScript:** run node --check over first-party JavaScript. Exclude
  third-party/minified bundles from first-party style checks. Add ESLint when
  the plugin owns substantial JavaScript logic.
- **CSS/SCSS:** run Stylelint with a committed configuration when the plugin
  owns CSS/SCSS source. Do not add a meaningless CSS lint job when there are
  no CSS/SCSS source files.
- **Static analysis:** run GLPI-aware PHPStan and security/taint analysis where
  available. Non-blocking diagnostics require a committed, quantified
  baseline and must never be described as clean.
- **Functional/lifecycle:** run feature-specific business tests, invalid-input
  and permission cases, install/update/preservation tests, UI/route contracts,
  and real integrations (such as PDF rendering) where applicable.
- **Translations:** validate every PO catalog and placeholders; verify
  compiled MO files when the repository distributes them.
- **Release/package:** validate version and compatibility metadata, build the
  actual versioned installation ZIP from an explicit allow-list, verify
  archive integrity/layout, generate a matching `.zip.sha256` file, and prevent
  tests, tooling, caches or development files from entering the plugin package.
  Upload the final ZIP and SHA-256 through two separate single-file artifact
  actions (`archive: false`, one file per action) so users never need to extract
  an Actions wrapper to get either deliverable.
- **Workflow security:** pin third-party actions to reviewed commit SHAs, keep
  permissions minimal, do not run untrusted PR code with secrets, and audit
  workflows with zizmor. Use existing CodeQL default setup rather than
  duplicating it.

## Blocking and baseline policy

- Stable PHP syntax, the repository-configured PHP style check, PSR-4 mapping,
  deterministic tests, lifecycle checks, release metadata, translations and
  package validation are blocking.
- PHP prerelease failures are informational.
- CI artifacts expose the versioned installation ZIP and its `.sha256` file
  directly, not a ZIP containing another ZIP. Release workflows attach these
  exact two files to the corresponding GitHub Release.
- All Twig templates must have zero TwigCS violations at every severity; the CI command must include `--severity info`. No finding
  may be introduced by adding a new file, changing a template or updating a
  legacy baseline.
- A style baseline may be used only when its file exists and CI enforces it.
  Its scope, metric and non-increasing gate must be documented accurately;
  never refer contributors to a missing baseline or unenforced threshold.
- Existing static-analysis debt may be diagnostic-only while being fixed, but
  it must be quantified, scoped to exact tools/runtime/GLPI branches and never
  described as clean.
- No findings may be added in changed runtime files. A baseline is not
  permission to introduce or hide new issues.

## Production compatibility boundaries

CI tooling belongs only in development files and GitHub Actions. Do not add
Composer manifests, private vendor directories, extra production dependencies,
new entry points or autoloaders to installation ZIPs. Keep published plugin
versions, folder names, routes, namespaces, stored data, upgrade behavior and
installation paths unchanged unless explicitly approved.

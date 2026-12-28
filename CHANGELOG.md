# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### `Added` for new features

### `Changed` for changes in existing functionality

### `Deprecated` for soon-to-be removed features

### `Removed` for now removed features

### `Fixed` for any bugfixes

### `Security` in case of vulnerabilities

## [0.2.1] - 2026-12-28

feat: add inheritable configuration of administration of I18n tables

### Added

- add inheritable configuration of administration of Seablast I18n tables

### Changed

- Sort PHP properties and methods alphabetically using case-insensitive ordering.
- Obtain CSRF tokens on language-selection interaction when Seablast serves a session-free page, preserve the jQuery Promise API, and mark language lookup as potentially stateless.
- Consolidate setup and API contracts, correct lazy language initialization and selector responses, and organize maintainer guidance with a repository tree and validation table.
- Replace the maintainer file tree with linked fully qualified class names and responsibilities.
- Clarify the README introduction with the library purpose, target framework, and internationalization capabilities.
- Explain early MySQLi initialization in the localised-content example without incorrectly labeling it legacy.
- bump seablast-actions to 0.2.13
- docs: allow README and TODO
- Move language reads and changes to `/api/sb/language` and update the bundled selector.

### Deprecated

- Deprecate `/api/language` and keep it as an alias for existing clients.

### Removed

- Remove `blast.sh` and switch the documented PHPStan commands to `php blast.php`.

### Fixed

- Fall back to `setArrayString()` for administration configuration when `addArrayString()` is unavailable.

### Security

- Temporarily allow `GHSA-vjqc-q4mp-2rvf` / `CVE-2026-79752` for `cakephp/database` to retain PHP 7.3 compatibility.
  - The vulnerability affects several `FunctionsBuilder` methods when user-controlled values are passed to SQL function parameters.
  - This exception should be removed once CakePHP provides a patched release compatible with PHP 7.3, or when PHP is upgraded to a version supported by the currently patched CakePHP releases.
- Allow Phinx dependency resolution on PHP 7.4 for `PKSA-wnqp-rjrq-sm8c` until a patched CakePHP 4 release is available.

## [0.2.0] - 2026-09-13

fix!: add cookie-path validation, SameSite protection, explicit NOT NULL

### Added

- feat: add the default Administration of Seablast I18n tables
- feat: show friendly_url field in the `localised_items` poseidon view

### Changed

- add `"webmozart/assert": "... || ^2.1.5"` to align with Seablast

### Fixed

- fix!: enforce explicit NOT NULL constraints, including localised item languages, and scope localised item uniqueness by type.
  BREAKING CHANGE: Repair existing NULL values in required columns manually before migrating. Localised items now require a language. Nullability rollback is unsupported; index rollback requires resolving duplicate item ID/language pairs across types first.

### Security

- Harden the language preference cookie with SameSite protection and cookie-path validation.
- Preserve safe ULS language-list serialization through Latte's contextual JavaScript escaping.
- Reject malformed localised item IDs before database access.

## [0.1.4] - 2026-06-20

feat: use the configured language list for the ULS quick list

### Added

- Add `AGENTS.md` with library integration and maintenance notes for agents.
- Add focused PHPUnit tests for language selection defaults and explicit-language validation.

### Changed

- Clarify readme and code comments so language handling, selector gating, and cookie behavior match the implementation.
- Clarify why the language API delegates valid JSON requests to the parent JSON model.
- Shorten i18n internals by removing debug-only code, avoiding repeated empty translation-table loads, and simplifying language selector initialization.
- Restore the language selector limit so ULS shows only configured languages while still using ULS data for labels.
- Use the configured language list for the ULS quick list.

### Removed

- Remove the `.htaccess` directory-listing protection (`Options -Indexes`); host projects should configure this themselves.

### Fixed

- Make the language cookie secure in production while allowing insecure cookies only in Seablast development mode.

## [0.1.3] - 2026-01-25

feat: control rendering of `uls.*.latte` via the `I18n:SHOW_LANGUAGE_SELECTOR` flag

### Changed

- The `I18n:SHOW_LANGUAGE_SELECTOR` flag now controls whether the contents of all `uls.*.latte` templates are rendered. You no longer need to wrap `uls.*.latte` includes in custom Latte templates with conditional logic; just include them, and the application will decide (via the `I18n:SHOW_LANGUAGE_SELECTOR` flag) whether they take effect.

## [0.1.2] - 2025-12-27

feat: add PHP/8.5 support

### Added

- add PHP/8.5 support
- add GitHub Action to commit-check

### Changed

- bump GitHub Actions

## [0.1.1] - 2025-10-04

feat: SeablastTranslate::translate() becomes multi-lingual

### Added

- feat: SeablastTranslate::translate($original, OPTIONAL $language) in order to be able to translate for multiple user, e.g. in case of emailing

### Changed

- chore: bumped the versions of GitHub Actions and blast.sh

## [0.1] - 2025-08-03

feat: library to handle language switching and localisation of selected strings

### Added

- `/api/language` accesses `\Seablast\I18n\Models\ApiLanguageModel`
- ULS language selector
- localised items migration
- package limited to the tested PHP versions, i.e. "php": ">=7.2 <8.5"
- API `'/api/language'` using `'model' => '\Seablast\I18n\Models\ApiLanguageModel'` returns the selected language or it receives language to be set in the cookie 'sbLanguage'.

[Unreleased]: https://github.com/WorkOfStan/seablast-i18n/compare/v0.2.1...HEAD
[0.2.1]: https://github.com/WorkOfStan/seablast-i18n/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/WorkOfStan/seablast-i18n/compare/v0.1.4...v0.2.0
[0.1.4]: https://github.com/WorkOfStan/seablast-i18n/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/WorkOfStan/seablast-i18n/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/WorkOfStan/seablast-i18n/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/WorkOfStan/seablast-i18n/compare/v0.1...v0.1.1
[0.1]: https://github.com/WorkOfStan/seablast-i18n/releases/tag/v0.1

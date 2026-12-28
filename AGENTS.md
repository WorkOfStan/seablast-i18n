# Seablast I18n - Maintainer rules and tests

## Project Purpose

Maintain `seablast/i18n`, the Seablast translation, language preference, and localised
content library. [README.md](README.md) owns consumer contracts; this file owns
maintenance constraints and validation. Read the relevant contract before editing.

## Useful Files

| Class (linked to source)                                                                 | Responsibility                                                 |
| ---------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| [Seablast\I18n\Models\ApiLanguageModel](src/Models/ApiLanguageModel.php)                 | Language read/change and preference cookie                     |
| [Seablast\I18n\Models\FetchLocalisedItemsModel](src/Models/FetchLocalisedItemsModel.php) | GET-only active localised content by type                      |
| [Seablast\I18n\SeablastTranslate](src/SeablastTranslate.php)                             | Lazy language and dictionary loading; Latte translation filter |

Supporting files: [composer.json](composer.json) defines PHP compatibility and PSR-4;
[conf/app.conf.php](conf/app.conf.php) registers routes, translator, languages, UI flag,
and admin defaults; [views/uls.css.latte](views/uls.css.latte),
[views/uls.menu.latte](views/uls.menu.latte), and [views/uls.js.latte](views/uls.js.latte)
provide optional ULS assets/markup. See [Validation](#validation) for PHP,
rendered-template, JS, and MySQL regressions.

The initial schema is [20250116140457_localised_items.php](conf/db/migrations/20250116140457_localised_items.php);
always review its follow-up migrations too.

## Integration Notes

- Follow [installation](README.md#installation), [selector setup](README.md#ui), and
  [migration constraints](README.md#database-structure); keep their public contracts current.
- Preserve first-language defaults, the five-character schema limit, and explicit
  follow-up migration requirements for longer BCP 47 tags such as `ku-latn`.
- Never infer missing migration data. Preserve NULL preflight checks, unsupported
  nullability rollback, and duplicate checks before index rollback; pause writes during migration.
- Host applications own directory-listing protection and private/vendor access rules.

## Conditional Session Integration

Preserve the [read/change and cookie contract](README.md#language-api): `session => auto`,
token-free reads, nonempty-token reuse, and CSRF bootstrap only on interaction.
Older cores ignore the route key. Keep the jQuery Promise API, flag gating, and
failure propagation; a missing helper and token must never send an unprotected change.
Deploy core/selector updates together and bump the consuming app's asset version.

## Security Invariants

- Keep `sbLanguage` HttpOnly/SameSite=Lax and validate paths before headers. Preserve
  PHP 7.3+ options-array calls and the guarded PHP 7.2 fallback. Do not confuse its
  production/development Secure decision with core's HTTPS cookie policy.
- Keep Latte contextual JavaScript escaping for language lists; never add `|json`,
  which is unavailable in supported Latte 2 releases.
- Reject malformed/noncanonical localised IDs outside 1-2147483647 with 400 before
  translator initialization or database access.

## Development Notes

- Inspect `git status`; preserve unrelated work and comments. Remove only solved
  TODOs; improve unclear comments in English.
- Keep PHP/Latte compatibility; sort PHP imports, properties, and methods ignoring
  case, with PHP lines at most 120 characters. PHPCS runs in CI.
- Append an English present-tense, verb-led changelog entry; update canonical docs.
- Do not inspect/recurse into `vendor`, `.tmp`, or build artifacts unless required.
- Do not modify Composer or run `self-update`. On Windows use Git Bash for `.sh` helpers.

## Validation

```powershell
$env:COMPOSER_CACHE_DIR = "$PWD\.composer-cache"
php "C:\ProgramData\ComposerSetup\bin\composer.phar" install
php vendor/bin/phpunit --do-not-cache-result
node tests/language-selector.test.cjs
php blast.php phpstan
```

Run `php blast.php phpstan-remove` only when you need to remove temporary PHPStan dependencies.

| Change                            | Regression entry points under `tests/`                                                                                  |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Language/cookie validation        | `Models/ApiLanguageModelTest.php`                                                                                       |
| Translation and item IDs          | `SeablastTranslateTest.php`, `Models/FetchLocalisedItemsModelTest.php`                                                  |
| Escaping and selector integration | `Views/UlsJsTemplateTest.php`, `language-selector.test.cjs` (reads, lazy setup, existing tokens, disabled UI, failures) |
| Schema/rollback                   | `Migrations/I18nMigrationsTest.php`                                                                                     |

Migration regression is opt-in: `$env:I18N_MIGRATION_TESTS = '1'` before PHPUnit.
It uses `testing` credentials from `conf/phinx.local.php` (fallback `conf/phinx.dist.php`),
creates/drops a random isolated database, and requires CREATE/DROP DATABASE privileges.
Without opt-in it is skipped. Never use production credentials.

For docs-only changes, review the diff, links/anchors and Mermaid rendering where
present, then run `git diff --check`. Report exactly what ran and any limits.

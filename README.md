# `Seablast I18n`

[![Total Downloads](https://img.shields.io/packagist/dt/seablast/i18n.svg)](https://packagist.org/packages/seablast/i18n)
[![Latest Stable Version](https://img.shields.io/packagist/v/seablast/i18n.svg)](https://packagist.org/packages/seablast/i18n)
[![Polish the code](https://github.com/WorkOfStan/seablast-i18n/actions/workflows/polish-the-code.yml/badge.svg)](https://github.com/WorkOfStan/seablast-i18n/actions/workflows/polish-the-code.yml)

Seablast I18n adds internationalization (i18n) to
[Seablast for PHP](https://github.com/WorkOfStan/seablast) applications, with Latte
translation, language selection, and localised database content. It includes a
language-selection API, optional Universal Language Selector (ULS) templates, and
Phinx migrations for translation and content tables.

Maintainer rules and tests: [AGENTS.md](AGENTS.md).

## Installation

```sh
composer require seablast/i18n
```

1. Use Seablast 0.2.11+ for automatic loading of [conf/app.conf.php](conf/app.conf.php):
   `APP_DIR . '/vendor/seablast/i18n/conf/app.conf.php', // Seablast/i18n extension configuration`.
   Custom bootstraps must load this configuration themselves.
2. Override `I18nConstant::LANGUAGE_LIST` in app configuration, e.g.
   `->setArrayString(I18nConstant::LANGUAGE_LIST, ['en', 'cs'])`. Only listed languages
   are accepted; the first is the default. The list must not be empty.
3. Configure [database migrations](#database-structure) for dictionary/content tables,
   and optionally add the [selector templates](#ui).

Language columns are `string(5)`; add a follow-up migration before using longer BCP 47
tags such as `ku-latn`. The framework is a development dependency (`^0.2.19` in
[composer.json](composer.json)); the consuming app chooses its runtime version.

## Usage

### UI

`Seablast\Seablast\SeablastView::renderLatte()` registers `translate` from
`SeablastConstant::TRANSLATE_CLASS`. The translator constructor only stores configuration;
`getLanguage()` resolves `SB:LANGUAGE` lazily. Thus [uls.menu.latte](views/uls.menu.latte)
calls `{=''|translate}` before reading the language.

```latte
const back = {="Zpět"|translate};
const lang = {$configuration->getString('SB:LANGUAGE')};
```

To display the language selector, include the three `uls.*.latte` files as follows:

```latte
<!DOCTYPE html>
<html>
<head>
    ...
    {include '../vendor/seablast/i18n/views/uls.css.latte'}
    ...
</head>
<body>
    ...
            <nav>
                <ul id="menu">
                    ...
                    <li>{include '../vendor/seablast/i18n/views/uls.menu.latte'}</li>
                </ul>
            </nav>
    ...
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"
        integrity="sha384-1H217gwSVyLSIfaLxHbE7dRb3v4mYCKbpQvzx0cegeju1MVsGrX5xXxAvs/HgeFs"
        crossorigin="anonymous"></script>
    {block script}{/block}
    {include '../vendor/seablast/i18n/views/uls.js.latte'}
</body>
</html>
```

All three templates gate their contents on `I18n:SHOW_LANGUAGE_SELECTOR`; no outer
condition is needed. Supply `API_BASE`, `csrfToken` (possibly null), and `flags`, and
load jQuery before the selector. Adapt include paths to the application template.

Instead of using the language selector, you can switch the language programmatically by calling:

```javascript
window.languageSelector("en"); // language is one of the configured language codes, for example: en, cs
```

`window.languageSelector` returns a jQuery Promise (`.then()`, `.done()`, `.fail()`,
`.always()`). See the [read/change contract](#language-api) for responses and lazy CSRF.

The caller is responsible for reloading or re-rendering the page so translated strings update:

```javascript
// switch language using Seablast/I18n mechanics and jQuery
$("select.language_selector").change(function () {
  window.languageSelector($(this).val()).then(
    function () {
      location.reload();
    },
    function (err) {
      console.error(err);
    },
  );
});
```

The endpoint exists independently of the UI flag. Expose that flag to the selector
only when the application's i18n is ready (including tenant-specific availability):

```js
const flags = [
  "I18n:SHOW_LANGUAGE_SELECTOR", // turned on by default also in `conf/app.conf.php`
];
```

### Database structure

To create the expected database table structure (for dictionary and localised items), just add the seablast/i18n migration path to your phinx.php configuration, e.g.

```php
    'paths' => [
        'migrations' => [
            '%%PHINX_CONFIG_DIR%%/db/migrations',
            '%%PHINX_CONFIG_DIR%%/../vendor/seablast/i18n/conf/db/migrations',
        ],
        'seeds' => '%%PHINX_CONFIG_DIR%%/db/seeds'
    ],
```

| Table                  | Required data after follow-up migrations                                                                               |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `translations`         | Non-NULL language, key, value; unique `(language, translation_key)`                                                    |
| `localised_item_types` | Non-NULL name and timestamps                                                                                           |
| `localised_items`      | Non-NULL item ID, language, title, type, active flag, timestamps; only `parent_id`, `content`, `friendly_url` nullable |

Empty strings remain permitted. Items are unique by `(item_id, language, item_type_id)`;
the same ID/language may occur in different types.

Before migration, back up and pause writes. Required NULLs are reported before any DDL;
repair them manually and retry (no data is inferred). Other MySQL DDL failures can
leave partial changes. Nullability rollback is unsupported because historical Phinx
defaults varied. Index rollback rejects duplicate `(item_id, language)` pairs across
types before removing the new index. See [migration validation](AGENTS.md#validation).

### Dictionary table: `translations`

| Column              | Type        | Attributes                               | Description                                                            |
| ------------------- | ----------- | ---------------------------------------- | ---------------------------------------------------------------------- |
| `id`                | integer     | Primary key, auto-increment (`identity`) | Unique identifier for each translation entry.                          |
| `language`          | string(5)   | Indexed, part of unique constraint       | Configured language code (for example `en` or `cs`).                   |
| `translation_key`   | string(255) | Indexed, part of unique constraint       | The lookup key used in the application (e.g., `"Save PDF"`, `"Back"`). |
| `translation_value` | text        |                                          | Localized string corresponding to the key in the given language.       |

## Integration

Use the [installation steps](#installation) for configuration/version requirements.
Host applications own directory-listing protection and web access to private/vendor files.

### Language API

Use `/api/sb/language` for language reads and changes. The deprecated `/api/language`
alias still maps directly to the same [ApiLanguageModel](src/Models/ApiLanguageModel.php).

| Selector call                   | Request                                   | Successful JSON response                                |
| ------------------------------- | ----------------------------------------- | ------------------------------------------------------- |
| `window.languageSelector()`     | GET; no token bootstrap                   | `{"message":"en"}` (selected/default code)              |
| `window.languageSelector('en')` | JSON POST with `language` and `csrfToken` | `{"message":"Language set."}`; sets `sbLanguage` cookie |

The model falls back to a language read for absent/invalid JSON; do not treat it as a
strict method dispatcher. Valid JSON goes through the core parser/CSRF checks;
unsupported language values return 400, cookie-write failure returns 500.

Seablast 0.2.20+ honors `session => auto` for this route; older cores ignore it.
Reads never request a token. Changes reuse a nonempty token or call
`getCsrfToken(API_BASE, csrfToken)` on interaction. If both helper and token are missing,
the change fails. Deploy core/selector together, update custom overrides, and bump the app's asset version.
The cookie is independent of PHP session storage, though core may start a session when it is present.

`sbLanguage` lasts 30 days, is HttpOnly/SameSite=Lax, and sets Secure according to
Tracy production/development detection (not directly from the HTTPS scheme).
Empty `SB_SESSION_SET_COOKIE_PARAMS_PATH` means `/`; otherwise require a leading `/`
and reject controls, whitespace, commas, and semicolons.

### Language selector

ULS uses `LANGUAGE_LIST` for both allowed languages and `quickList`, with labels from
ULS data. Its `onSelect` calls the helper above and reloads after success.
The library dispatches `sbI18nLanguageSelectorReady` after helper/ULS initialization.

jQuery ULS assets live in core Seablast (since 0.2.11), matching deployments using
`RedirectMatch 404 vendor\/(?!seablast\/)`. Preserve core's icon adaptation:
`uls/images/language.svg` uses `fill="currentColor"`, with CSS for `.uls-trigger`,
`.uls-trigger .icon`, and `.uls-trigger .icon svg` in `uls/css/jquery.uls.css`.

### Localised data access

Extend `FetchLocalisedItemsModel` with these properties to read active items by type:

```php
    /** @var int itemTypeId set in the child class */
    protected $itemTypeId;
    /** @var string page title beginning set in the child class */
    protected $titlePrefix = "";
    /** @var string page title ending  set in the child class*/
    protected $titleSuffix = "";
```

GET without `id` lists items newest first; a canonical positive decimal `id` from
1 through 2147483647 selects one item. The base model rejects invalid IDs with 400
before its language/DB access; no matching items return 404. Other HTTP methods throw.
The example below calls `$configuration->mysqli()` before the base constructor to
initialize MySQLi and its table prefix. Consequently, this example can open a database
connection even for an invalid ID:

```php
<?php

declare(strict_types=1);

namespace WorkOfStan\Protokronika\Models;

use Seablast\I18n\Models\FetchLocalisedItemsModel;
use Seablast\Seablast\SeablastConfiguration;
use Seablast\Seablast\Superglobals;

/**
 * Retrieve items from database
 */
class BlogModel extends FetchLocalisedItemsModel
{
    use \Nette\SmartObject;

    /**
     * @param SeablastConfiguration $configuration
     * @param Superglobals $superglobals
     */
    public function __construct(SeablastConfiguration $configuration, Superglobals $superglobals)
    {
        $this->itemTypeId = 1; // Blog type ID
        $this->titlePrefix = "My special web - ";
        $this->titleSuffix = "Blog";
        $configuration->mysqli(); // dbms prefix set up even if Seablast\Auth is not present and thus it's not
        //already set up in SeablastController: `$this->identity = new $identityManager($this->configuration->mysqli());
        parent::__construct($configuration, $superglobals);
    }
}
```

TODO: Find a way to initialise mysqli() automatically, so that it is not dependent on the Seablast\Auth presence.

(See [Seablast\Dist BlogModel.php](https://github.com/WorkOfStan/seablast-dist/blob/main/src/Models/BlogModel.php).)

The model yields rows through a generator. Render list/detail states with:

```latte
{layout 'BlueprintWeb.latte'}
{block mainblock}
<h1>
    {ifset $itemId}
        <a href="{$configuration->getString('SB_APP_ROOT_ABSOLUTE_URL')}/blog-r">Blog (read-only)</a>
    {else}
        Blog
    {/ifset}
</h1>

{foreach $items as $item}
    <article class="post">
        {* Check if $itemId is set to decide if we have multiple posts - If we have an “id” parameter, we’re in single‐post mode *}
        {ifset $itemId}
            {* single‐item mode: editable fields for admins *}
            <h2>{$item['title']}</h2>
            {*<p class="post-date">Created at: {$item['created_at']}</p>*}
            <div class="post-content">{$item['content']|breakLines}</div>
        {else}
            {* listing mode: links into each item TODO paging *}
            <h2><a href="?id={$item['item_id']}">{$item['title']}</a></h2>
            {*<p class="post-date">Created at: {$item['created_at']}</p>*}
            <div class="post-content">{$item['content']|breakLines}...</div>
        {/ifset}
    </article>
{/foreach}
{/block}
```

This code can be seen live in [Seablast\Dist blog-readonly.latte](https://github.com/WorkOfStan/seablast-dist/blob/main/views/blog-readonly.latte).
The texts can also be directly editable by admins as seen in [Seablast\Dist blog-editable.latte](https://github.com/WorkOfStan/seablast-dist/blob/main/views/blog-editable.latte).
(This of course requires users to be logged in, hence [Seablast\Auth](https://github.com/WorkOfStan/seablast-auth) is required.)

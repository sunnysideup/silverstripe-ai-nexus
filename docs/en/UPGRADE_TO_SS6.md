# Upgrading to Silverstripe CMS 6

## Requirements

### ⚠️ BREAKING CHANGE: Framework and admin versions

Update your project to Silverstripe CMS 6. This module no longer installs on CMS 5.

| Package | Before | After |
| --- | --- | --- |
| `silverstripe/framework` | `^5.0` | `^6.0` |
| `silverstripe/admin` | `^2.0` | `^3.0` |

`guzzlehttp/guzzle` is unchanged (`^7.9`).

### ⚠️ BREAKING CHANGE: `phpunit/phpunit` removed from `require-dev`

The module no longer requires `phpunit/phpunit ^9.6` directly. Silverstripe CMS 6 supplies its own PHPUnit version through the framework. If you run this module's tests standalone, install the PHPUnit version your CMS 6 project uses.

## Review required

**🚨 CRITICAL REVIEW REQUIRED: The diff changes only `composer.json`. No PHP source, config or template files were modified.**

The upgrade has not been verified against real CMS 6 behaviour. The only review recorded (`docs/en/FINAL_REVIEW.md`) is a lint-level check: all PHP files lint cleanly and `composer.json` targets framework `^6`. A clean lint does not prove API compatibility.

Manually check the following before release:

- Run the full test suite on a CMS 6 install. The tests were not updated and PHPUnit was removed from this module's dev requirements.
- Check `src/` for removed or renamed CMS 5 APIs. Likely areas are admin and `LeftAndMain` extensions, `Injector` and config usage, and any ORM or `DataObject` code.
- Check the admin JavaScript and CSS under `client/`. `silverstripe/admin` 3.x changed its frontend, so rebuild `client/dist` against it. The diff does not touch `client/dist`.
- Confirm the `phpstan/extension-installer` and `silverstripe/standards` constraints (`^1.3` and `^1`) still resolve on CMS 6. They were not changed.
- `minimum-stability` is still `dev`. Consider tightening it before tagging a stable CMS 6 release.

## Tooling and housekeeping

- `composer.json` is re-indented from 4 spaces to 2, and `.editorconfig` is updated to match. Reformat any local tooling that assumed 4 spaces.
- `.agents/` is added to `.gitignore`.
- `docs/en/FINAL_REVIEW.md` is added. It records the upgrade review summary.

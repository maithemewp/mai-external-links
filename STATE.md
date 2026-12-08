# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

1.1.1 is released (PUC 6.0). `develop` carries the fleet "current and consistent" pass: the fleet exclusion list in `.distignore` and `.gitattributes`, PHPStan at level 5 with a day-one baseline (0 errors), `config.platform.php` pinned to `Requires PHP` 8.2, and `mai-sites.json` gitignored. Composer deps were already current (PUC 6.0, deployable-guard 1.2.0).

## Next

- Patch re-release with the new exclusions (fleet plan decision 4B), when Mike approves it. Tags here use a `v` prefix (`v1.1.1`).

## Blocked / waiting on

Nothing.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-external-links` prints only the plugin name.
- `composer install && composer stan` reports no errors.
- `php tests/harness/links.php <path-to-a-wordpress>` prints ALL PASS (26 checks). It needs a real WordPress for `WP_HTML_Tag_Processor`.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- The test harness is plain PHP with stubbed WordPress functions, not PHPUnit. There is no `composer test`.
- `Requires PHP` is 8.2 here, not the fleet's usual 8.1. The platform pin follows the header; change both together or neither.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.

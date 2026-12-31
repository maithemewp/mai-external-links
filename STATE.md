# State
Updated: 2026-12-30 by Claude (Opus 5.6)

## Now

1.1.3 is released (the PHP guard: on PHP older than 8.2 the plugin turns itself off with a notice). Composer deps are current, PHPStan is clean at level 5, and `Tested up to` is 7.2. Tags here use a `v` prefix (`v1.1.3`).

## Next

Nothing planned.

## Blocked / waiting on

Nothing.

## Verify

- `composer install && composer stan` reports no errors.
- `php tests/harness/links.php <path-to-a-wordpress>` prints ALL PASS (26 checks). It needs a real WordPress for `WP_HTML_Tag_Processor`.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- The test harness is plain PHP with stubbed WordPress functions, not PHPUnit. There is no `composer test`.
- `Requires PHP` is 8.2 here, not the fleet's usual 8.1. The platform pin follows the header; change both together or neither.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev` before committing vendor.

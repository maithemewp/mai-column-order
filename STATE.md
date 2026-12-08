# State
Updated: 2026-12-08 by Claude Opus 5.5

## Now
The fleet "current and consistent" pass is on develop, not released:
- @wordpress/scripts 36.1 to 37.3, then npm audit fix. The rebuild left build/ byte-identical.
- config.platform.php pinned to 8.2, matching the Requires PHP header.
- PHPStan level 5 with `composer stan`, phpstan.neon.dist, a 3-error baseline and the shared phpstan.yml workflow.
- .distignore and .gitattributes are the fleet exclusion list, byte-identical to mai-accordion's.
- UI checked on maidemoimport.test: the Columns control shows, saved markup carries `is-reversed-direction-on-mobile` and `--order-mobile`, blocks stay valid after reload, and at 400px the front end shows `column-reverse` and the mobile order.

## Next
- Release when Mike says so (Changed: rebuilt with @wordpress/scripts 37). CHANGES.md has no entry for it yet.
- Dependabot alerts left after the push are the dev-only ones wp-scripts 37 pins (glob, minimatch via markdownlint-cli and npm-packlist). They clear when wp-scripts moves off them.

## Blocked / waiting on
Nothing.

## Verify
- `zsh /Users/jivedig/Plugins/.agents/audit.sh mai-column-order` prints only the name, plus the npm and Dependabot lines wp-scripts 37 pins.
- `npm audit --omit=dev` shows 0 vulnerabilities.
- `php vendor/bin/deployable-guard check --root=.` prints OK.
- `zsh /Users/jivedig/Plugins/.agents/stan-baseline.sh mai-column-order check` passes.
- GitHub Actions on develop: Deployable check and PHPStan green.
- Smoke test (headless Playwright, on a local site with the plugin): Columns shows "Reverse direction on mobile", Column shows "Order on mobile", saved markup carries the class and `--order-mobile`, and at 400px wide the front end shows `column-reverse` and the order.

## Gotchas
- Five production sites ran this plugin in Oct 2026, all on WP 7.1.3 and PHP 8.4+ on the CLI. `mai-sites plugins list mai-column-order` lists them.
- No local Herd site symlinks this plugin. Two have real copies, so local edits don't reach them.
- Some local copies can't run editor tests: a debug handler there turns another plugin's PHP deprecation into a full error page. Pick a site whose wp-admin loads cleanly.
- Some themes open pages in template view. Switch to post-only (`setRenderingMode( 'post-only' )`) before inserting blocks from a script.
- An npm override keyed on a version range left the tree invalid. Nest it under the parent instead (`"markdownlint-cli": { "js-yaml": "^5.5.0" }`).
- Don't use a stub package to prune tooling. stretchy-pants-grid-gallery tried it in 0.5.4 and reverted.
- PHPStan doesn't see the constants defined in the main plugin file, so MAI_COLUMN_ORDER_DIR is baselined.

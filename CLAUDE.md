# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

NukeViet 5.x — Vietnam's first open-source CMS. PHP 8.2+, MySQL 5.5+, Bootstrap 5.3 (24-column grid), jQuery, SCSS. Source lives in `src/`. Detailed AI context is in `.claude/ai-context.md` and skill files in `.claude/skills/` and `.agent/skills/`.

## Commands

```bash
# Frontend (SCSS → CSS) — run from repo root, NOT src/
npm install
npm run watch-admin          # compile admin theme SCSS (scss/admin_future/ → src/themes/admin_future/css/)
npm run watch-core           # compile core SCSS (scss/core/ → src/assets/css/)
npm run admin-css            # one-shot admin build (compile + prefix + RTL)
bash scripts/build.sh        # full admin build + copy Bootstrap JS + FontAwesome webfonts

# Tests — Codeception (NOT PHPUnit)
composer install             # root composer.json — installs codeception + dev deps
php vendor/bin/codecept run Unit                    # all unit tests
php vendor/bin/codecept run Unit:CacheTest           # single test class
php vendor/bin/codecept run Unit -- -g groupname     # by group (see tests/groups.txt)
php vendor/bin/codecept run Acceptance               # browser tests (needs Selenium + .env)

# Inner Composer (runtime deps) — separate from root
cd src/includes && composer install

# Rector (code modernization)
vendor/bin/rector process    # runs on src/, tests/, tools/ — skips vendor except vinades/
```

Unit tests require a `.env` file with `HTTP_HOST`, `DB_NAME`, `DB_UNAME`, `DB_UPASS`. Bootstrap is in `tests/codeception/unit.bootstrap.php` — it simulates a minimal NukeViet environment with `$_SERVER` vars and loads config from `src/`.

## Architecture

**Entry points:** `src/index.php` (frontend), `src/admin/index.php` (admin), `src/api.php` (REST API), `src/mload.php` (AJAX module loader), `src/sload.php` (static resource loader). All define constants (`NV_SYSTEM`, `NV_ADMIN`, `NV_REMOTE_API`, `NV_MOD_LOAD`) then require `includes/mainfile.php`.

**Request lifecycle:** Entry point → `mainfile.php` (IP check, proxy block, flood blocker, DB connect, session, hooks sector1) → module routing → `functions.php` → `funcs/*.php` → `theme.php` → template render → `header.php`/`footer.php`.

**Two Composer ecosystems:**
- Root `composer.json` — dev tools only (Codeception, Rector)
- `src/includes/composer.json` — runtime deps (Smarty, PHPMailer, OAuth2, WebAuthn) with PSR-4 autoload mapping `NukeViet\` → `vendor/vinades/nukeviet/`, `NukeViet\Module\` → `../modules/`

**Module structure** (`src/modules/<name>/`):
- `version.php` — required, version as X.Y.ZZ
- `functions.php` — required (even if empty), defines `NV_IS_MOD_<NAME>`
- `admin.functions.php` — defines `NV_IS_FILE_ADMIN`; `$allow_func` for simple modules
- `admin.menu.php` — `$submenu` + `$allow_func` for complex modules (news, users)
- `action_mysql.php` — `$sql_create_module` / `$sql_drop_module` for install/uninstall
- `funcs/*.php` — frontend functions, `admin/*.php` — admin functions
- `theme.php` — rendering functions (in module dir, NOT theme dir)
- `Shared/` — PSR-4 classes: `NukeViet\Module\{name}\Shared\`
- Templates (`.tpl`) live in `src/themes/<theme>/modules/<module>/`, never in `modules/`

**Theme structure** (`src/themes/<name>/`):
- `config.ini` — positions, layouts, setlayout, setblocks
- `theme.php` — main theme wrapper function `nv_site_theme()`
- `layout/*.tpl` — layout templates using `{FILE "header.tpl"}` includes
- `blocks/` — theme blocks (guard: `NV_IS_BLOCK_THEME`)
- `modules/<module>/` — template overrides for modules

**Two template engines coexist:**
- XTemplate (legacy, most modules): `new XTemplate('file.tpl', $dir)` → `assign()` → `parse('main.block')` → `text('main')`
- NVSmarty (newer modules like inform, admin_future): `new \NukeViet\Template\NVSmarty()` → `setTemplateDir()` → `assign()` → `fetch('file.tpl')`

**Admin themes** (`admin_default`, `admin_future`) have different structure — no `config.ini`, no layout system. `admin_future` uses SCSS compiled via npm.

## Critical Security Rules

- Input: always `$nv_Request->get_int()` / `get_title()` / `get_editor()` — never raw `$_GET`/`$_POST`
- SQL: `prepare()` + `bindParam()` for user strings; integers cast with `(int)` can be concatenated directly
- Output: `nv_htmlspecialchars()` for HTML escaping
- File checks: `nv_is_file()` — never `is_file()` with user-supplied paths
- Redirects: use `$page_url` or `nv_redirect_encrypt()` — never `$client_info['selfurl']` directly
- CSRF: `md5($id . NV_CHECK_SESSION)` pattern for form tokens; `csrf_create()`/`csrf_check()` for newer code

## Guard Constants

Every PHP file must check the appropriate guard constant at the top or `exit('Stop!!!')`:

| File type | Guard |
|-----------|-------|
| `functions.php` (module) | `NV_SYSTEM` |
| `admin.functions.php` | `NV_ADMIN` + `NV_MAINFILE` + `NV_IS_MODADMIN` |
| `funcs/*.php` | `NV_IS_MOD_<NAME>` (defined in functions.php) |
| `admin/*.php` | `NV_IS_FILE_ADMIN` (defined in admin.functions.php) |
| `blocks/global.*.php` (module) | `NV_MAINFILE` (NOT `NV_IS_BLOCK_THEME`) |
| `blocks/*.php` (theme) | `NV_IS_BLOCK_THEME` |
| `global.functions.php` | `NV_MAINFILE` |
| `theme.php` (theme) | `NV_SYSTEM` + `NV_MAINFILE` |
| `action_mysql.php` | `NV_IS_FILE_MODULES` |
| `version.php` | `NV_ADMIN` + `NV_MAINFILE` |

## Database Patterns

- READ queries use `$db_slave`; WRITE queries use `$db`
- Multi-language tables: `NV_PREFIXLANG . '_tablename'` → `nv5_vi_news`
- Shared tables: `NV_TABLEPREFIX . '_tablename'` → `nv5_users`
- Query builder: `$db_slave->sqlreset()->select('*')->from(TABLE)->where('...')->order('...')->limit(N)` then `$db_slave->query($db_slave->sql())->fetchAll()`
- Cache-first reads: `$nv_Cache->db($sql, $key_field, $module_name)` returns cached array
- Insert helper: `$db->insert_id($sql, '', $data)` returns new ID
- Update/Delete helper: `$db->affected_rows_count($sql, $data)` returns rowCount

## Hook System

Hooks use `nv_add_hook($module, $tag, $priority, $callback, $hook_module)` and `nv_apply_hook($module, $tag, $args, $default, $return_type)`. Hook files live in `modules/<name>/hooks/`. Priority is descending (higher = runs first). `$return_type`: 0 = last value, 1 = `array_merge`, 2 = `array_merge_recursive`. System hooks use empty string for `$module` (e.g., `nv_apply_hook('', 'sector1')`).

## Special Patterns & Non-Obvious Details

**24-column grid:** NukeViet uses a 24-column Bootstrap grid, not the standard 12. Layout widths: `main`=24, `main-right`=18+6, `left-main`=6+18, `left-main-right`=5+13+6.

**`$allow_func` dual location:** Simple modules (page) declare `$allow_func` in `admin.functions.php`. Complex modules (news) declare it in `admin.menu.php` alongside `$submenu`. Mixing these up breaks admin routing.

**`mload.php` hash verification:** AJAX calls via `mload.php` require an `mhash` parameter = `md5(NV_CHECK_SESSION . '_' . $module_name . '_' . $op)`. Use `mload_url_generate()` to build correct URLs.

**`NV_IS_MOD_*` conditional define:** In `news/functions.php`, `NV_IS_MOD_NEWS` is only defined when `$op` is NOT `viewcat` or `detail` — these ops get routed differently. This pattern prevents direct access to certain operations.

**Admin permission constants:** `NV_IS_ADMIN` = any admin level, `NV_IS_MODADMIN` = admin of current module, `NV_IS_SPADMIN` = super admin. Some `$allow_func` entries are gated behind `defined('NV_IS_SPADMIN')`.

**Dual API system:** `src/api.php` handles both Admin API (`NukeViet\Api\IApi`, files in `modules/<name>/Api/`) and User API (`NukeViet\Uapi\UiApi`, files in `modules/<name>/Uapi/`). Admin API requires IP + level + quota checks; User API is lighter.

**CSS workflow:** Never edit compiled `.css` files directly. Edit SCSS in `scss/` directory, compile with npm scripts. RTL CSS is auto-generated via `rtlcss`. Core CSS minification uses `scripts/core-css-minify.sh`.

**Language system:** `$nv_Lang->getModule('key')` for module strings, `$nv_Lang->getGlobal('key')` for global strings. Language files: `modules/<name>/language/vi.php` (frontend), `admin_vi.php` (admin). Static access: `\NukeViet\Core\Language::$lang_module`, `\NukeViet\Core\Language::$lang_global`.

**`config.ini` block positions:** Use `<name>TAG</name>` and `<tag>[TAG]</tag>` syntax (not `<n>`). After changing `config.ini`, cache must be cleared via Admin → Web Tools → Clear Cache.

**`get_module_tpl_dir()`:** Resolves template directory with fallback: current theme → default theme. Always use this instead of hardcoding theme paths.

## Git Conventions

Branch model: `main` (prod), `develop` (staging). No direct push to `main`/`develop`. Commit format: `feat|fix|refactor|docs: description [AI-assisted]`. MRs require 1 peer review.

## Code Style

4 spaces indentation. camelCase for variables/functions. PascalCase for classes. PHPDoc blocks. Comments in Vietnamese are standard throughout the codebase.
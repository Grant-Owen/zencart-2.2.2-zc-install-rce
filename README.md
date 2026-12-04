# Zen Cart ≤ v2.2.2 — Unauthenticated PHP Code Injection in zc_install → Remote Code Execution

> **Status: embargoed / coordinated disclosure.**
> Vendor-confirmed by the Zen Cart Security Team — draft advisory **GHSA-gxxr-8fgm-3fg9**, fix planned for **Zen Cart v2.2.3** (vendor committed to release before 2027-03-01).
> This repository documents the vulnerability in detail for CVE assignment review. The runnable proof-of-concept is **withheld during the embargo** at the vendor's request; exploit code is intentionally not included.

## Summary

Zen Cart's distribution ships a `zc_install/` installer with **no technical completion lock**. After installation the directory remains in the web root (the documentation only advises deleting it manually), and every installer entry point is reachable by unauthenticated users. Through the installer's configuration-writing step, an attacker can inject arbitrary PHP code into the live site configuration file `includes/configure.php`, which is loaded by every page of the store — resulting in unauthenticated remote code execution. The same unlocked installer also allows repointing the store database to an attacker-controlled server (enabling administrator password reset through the completion step) and renaming the admin directory via an AJAX endpoint, producing a complete unauthenticated takeover of the store.

## Impact

- **Unauthenticated remote code execution** as the web-server user (e.g. `www-data`);
- full compromise of the store: order data, customer PII, payment records;
- administrator credential reset and admin-directory hijacking (locks out the real administrator);
- no authentication, no CSRF token, and no user interaction required.

## Affected versions

- Zen Cart versions **≤ v2.2.2, including the latest release** (vendor-confirmed from code; fix scheduled for v2.2.3).
- Exposure precondition: `zc_install/` still present under the web root after installation. The default distribution contains it; nginx/IIS deployments without Apache `.htaccess` protections are fully exposed. Public scans (FOFA `body="Powered by Zen Cart"`) show a deployment base in the thousands.

## Vulnerability details

The installer performs two writes of attacker-influenced data into `includes/configure.php`:

1. **File write.** An unauthenticated `POST /zc_install/index.php?main_page=admin_setup` triggers `zcConfigureFileWriter($_POST)`. Every submitted parameter is processed with `str_replace()` and embedded verbatim into the generated `configure.php` — including the `installer_method` value, which is placed inside the PHP comment block at the top of the file:

   ```php
   /*
    * File Built by <installer_method value> on ...
   ```
2. **Escaping is bypassed for the comment placeholder.** `zen_sanitize_request()` applies `addslashes()` to the affected inputs, which defeats quote-based escapes. However, the `installer_method` placeholder sits **inside a `/* ... */` comment**, and `addslashes` does not touch the `*/` sequence. A value of the form `X*/ <PHP code> /*x` therefore closes the comment and injects executable PHP statements into the file.
3. **Execution.** `configure.php` is loaded by every storefront and admin page. The injected code chosen for verification (`system(end($_GET));`) executes whenever any page is requested **with a query string**, running the last query-string parameter as an operating-system command with web-server privileges. Command output can be redirected into the web root and retrieved over HTTP (two-step pattern), which was confirmed on a self-hosted instance (command output returned `www-data`, `uid=33`).
4. **Store takeover without the code injection.** The same unlocked installer allows an unauthenticated user to point `DB_HOST` at an attacker-controlled database and finish the "completion" step, which permits resetting the administrator password; the admin directory can additionally be renamed via the `ajaxAdminSetup` endpoint, locking the real administrator out.

## Affected component

- `/zc_install/index.php?main_page=admin_setup` → `zcConfigureFileWriter($_POST)` → `includes/configure.php`
- Missing control: no technical completion lock (installer remains usable after installation)
- Missing control: `installer_method` is not validated against a whitelist
- CWE-94 (Improper Control of Generation of Code)

## Evidence

Reproduction was performed on a **self-hosted instance built from the official v2.2.2 release package** (Docker `php:8.2-apache` + `mysql:8.0`). Command execution as `www-data` (uid=33) was confirmed on 2026-12-03 via the two-step verification pattern. Per the vendor's coordinated-disclosure request, the runnable proof-of-concept and request payloads are **withheld from this repository** during the embargo and are available to the vendor, GitHub, and MITRE under confidential handling.

## Remediation

1. Introduce a technical completion lock: if `includes/configure.php` exists, is valid, and the database is reachable with an existing administrator, refuse to run (or write) the installer;
2. Validate `installer_method` (and all installer inputs) against a strict whitelist;
3. Ship the distribution without `zc_install/` in the web root, or force-delete it as part of installation with a hard verification step in the admin panel.

## Timeline

| Date | Event |
|---|---|
| 2026-12-01 | Reported to Zen Cart Security Team (this issue + an `ipn_main_handler.php` blind SQL injection) |
| 2026-12-03 | Vendor reply: installer code injection **confirmed, new**; draft advisory GHSA-gxxr-8fgm-3fg9 opened; SQLi assessed as duplicate (already fixed in development code) |
| 2026-12-03 | Reproduced on self-hosted v2.2.2 instance; command execution as `www-data` confirmed |
| ≤ 2027-03-01 | Vendor-committed release of Zen Cart v2.2.3 with the fix (90-day coordinated disclosure date) |

## Credit

Discovered and reported by **Grant Owen**.

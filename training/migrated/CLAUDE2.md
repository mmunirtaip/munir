# MedCare CRM — Migration Project Documentation

> Documentation only. This file records the migration context, rules and review discipline for the MedCare CRM PHP 5.6 → PHP 8.3 migration. Sources: [`docs/architecture.md`](../docs/architecture.md) and [`docs/coding-standards.md`](../docs/coding-standards.md).

## 1. Project Context

| Item | Legacy (source) | Migration (target) |
|---|---|---|
| Application | MedCare CRM `v5.7.2-legacy` | MedCare CRM (PHP 8 port) |
| Location | `training/` | `training/migrated/` |
| Runtime | PHP 5.6 | PHP 8.3 with `declare(strict_types=1);` |
| Database | `medcare_legacy_04` (MySQL 5.7) | `medcare_php8_04` |
| DB access | Procedural `mysql_*` wrapper (`config/db.php`, global `$db_conn`) | PDO with prepared statements |
| DB user | `trainee04` | `trainee04` |

- **Never use `root`** as the database user, in config, scripts, Docker setup or tests.
- Credentials come from environment configuration (`.env`); never hard-code or commit them.

## 2. Legacy Architecture (Reference)

Multi-tenant clinic management app. Each clinic is isolated by `tenant_id`, stored in `$_SESSION['tenant_id']` at login.

**Entry points (`public/`)**
- `index.php` — session login/logout, main menu
- `patients.php` — patient directory, search, inline creation
- `appointments.php` — appointment listing and scheduling
- `billing.php` — invoice list, total preview, payment recording
- `reports.php` — revenue and doctor utilization report, CSV export

**Core layers**
- `config/config.php` — global constants (`TAX_RATE`, DB credentials, `APP_VERSION`)
- `config/db.php` — `mysql_*` wrapper (removed in PHP 7 — must be replaced)
- `includes/auth.php` — session guard, `md5()` auth, `current_tenant_id()`
- `includes/helpers.php` — sanitization, `ereg`/`eregi` validation, invoice math, `mcrypt` note encryption, file logging
- `classes/PatientManager.php` — patient search, lookup, creation
- `classes/BillingManager.php` — invoice listing, payment recording

## 3. Known Legacy → PHP 8.3 Replacements

| Legacy | Status in PHP 8.3 | Replacement |
|---|---|---|
| `mysql_*` | Removed (PHP 7.0) | PDO |
| `ereg()` / `eregi()` | Removed (PHP 7.0) | `preg_match()` |
| `mcrypt_*` | Removed (PHP 7.2) | `openssl_*` or `sodium_*` |
| `md5()` passwords | Insecure | `password_hash()` / `password_verify()` |

## 4. Security & Compliance Rules (Non-Negotiable)

### 4.1 Multi-Tenant Isolation
- Every SQL query on `patients`, `appointments`, `invoices`, `payments` and `audit_logs` **must** scope strictly to `tenant_id`.
- Every repository method takes an explicit `int $tenantId` and binds it as a parameter (`tenant_id = :tenant_id`).
- Any `OR` condition **must** be wrapped in parentheses so it cannot escape the tenant filter:

```sql
-- WRONG: the OR leaks rows from other tenants
WHERE tenant_id = :tenant_id AND name LIKE :q OR email LIKE :q

-- CORRECT
WHERE tenant_id = :tenant_id AND (name LIKE :q OR email LIKE :q)
```

### 4.2 PCI DSS & PII Protection
- **Never** include raw card numbers or `national_id` in logs, prompts, embeddings, chat logs or test output.
- Also treat DOB, clinical notes, `email` and `phone` as PII: redact before logging.
- Fix any logger call that dumps raw request payloads (`$_POST`, `$_REQUEST`, full rows).
- Use synthetic/masked data in tests and fixtures.

### 4.3 Database Access & Integrity
- PDO options: `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION`, `PDO::ATTR_EMULATE_PREPARES => false`.
- Parameterised queries only (`?` or named placeholders). Never interpolate variables into SQL.
- Multi-table writes (e.g. `payments` insert + `invoices` update) run inside `beginTransaction()` / `commit()` / `rollBack()`.

## 5. Engineering & Review Discipline

- **Cite exact `file:line`** for every finding (e.g. `classes/BillingManager.php:42`).
- **Separate findings** into three sections:
  - **Confirmed Findings** — verified by reading the code or running it.
  - **Hypotheses** — suspected issues not yet verified.
  - **Missing Requirements** — gaps or unclear behaviour needing a decision.
- **Never claim tests passed** (PHPUnit, static analysis, linting) unless they were actually run and the CLI output was observed.
- Write PHPUnit tests for every bug fix and refactored service.
- Keep changes small and reviewable: **PHP 8.3 compatibility fixes are committed separately from structural refactors.**

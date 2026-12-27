# Security Policy — Secret, Token & PII Scanner for Confluence

## Architecture Summary

- **Platform:** Atlassian Forge (`nodejs22.x`, native UI Kit `@forge/react`).
- **Egress Policy:** **Zero external egress.** No `permissions.external.fetch` entries exist in `manifest.yml`.
- **Privilege Model:** Read-only Confluence REST API v2 scopes (`read:space:confluence`, `read:page:confluence`, `read:comment:confluence`) plus tenant-isolated `storage:app`.
- **Secret Handling Invariant:** Raw matched secrets and PII values are immediately masked and hashed with SHA-256 in memory; they are never written to KVS, logs, UI state, Markdown reports, or CSV exports.
- **CSV Formula Injection Protection:** Exported CSV cells beginning with `=`, `+`, `-`, `@`, `\t`, or `\r` are neutralized with a leading `'`.
- **Integrity Verification:** Every exported evidence packet includes a canonical JSON SHA-256 digest.

## Reporting a Vulnerability

If you discover a security vulnerability in **Secret, Token & PII Scanner for Confluence**, please report it privately before public disclosure:

- **Email:** `mehmetkerempala@gmail.com`
- **Subject:** `[SECURITY] confluence-secret-pii-scanner`

Please include reproduction steps (using **synthetic** test strings only — never send real customer secrets or PII). We acknowledge security reports within 2 business days and prioritize fixes for verified high/critical issues immediately.

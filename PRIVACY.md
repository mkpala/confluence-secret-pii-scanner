# Privacy Policy — Secret, Token & PII Scanner for Confluence

**Effective Date:** December 27, 2026  
**Vendor:** `mkpala-dev` (Mehmet Kerem Pala)  
**Contact:** `mehmetkerempala@gmail.com`

## 1. Zero External Egress Architecture

**Secret, Token & PII Scanner for Confluence** is built natively on **Atlassian Forge** (*Runs on Atlassian* architecture).

- **No External Servers:** The app declares zero external `fetch`, webhook, or remote egress permissions. All processing occurs strictly within Atlassian's Forge runtime.
- **No Third-Party Data Sharing:** We do not transmit, sell, share, or disclose any customer content, metadata, or telemetry to any third party.
- **No Developer Access:** The vendor cannot view or access your Confluence spaces, pages, comments, or scan reports.

## 2. Data Processed & Stored

The app reads Confluence spaces, page titles, page bodies, and footer comments **in memory only** during a manual or scheduled scan to detect secret and PII patterns.

To uphold data minimization:
- **Zero Raw Secrets Stored:** Raw matched credentials, card numbers, IBANs, or national IDs are **never** stored, logged, or returned in exports.
- **What Is Persisted (`storage:app`):** Only masked previews (e.g., `AKIA********MPLE`), deterministic SHA-256 fingerprints, rule IDs, space/page location metadata, allowlist hashes, and scan summary metrics (last 30 runs) are persisted inside your tenant's isolated Forge Key-Value Store (KVS).

## 3. Data Residency & Retention

All persisted records reside exclusively inside Atlassian Forge storage under your Atlassian Cloud instance. Uninstalling the app removes its access to your Confluence site; you may also request or manage Atlassian-side deletion per Atlassian Cloud policies.

## 4. Permissions (Least Privilege)

- `storage:app` — Tenant-isolated Forge KVS for redacted findings and allowlist hashes.
- `read:space:confluence` — List spaces for scoping scans.
- `read:page:confluence` — Read page titles and bodies during scanning.
- `read:comment:confluence` — Read footer comments during scanning.

No write scopes and no external network permissions are used.

## 5. Contact

For privacy or GDPR inquiries, email `mehmetkerempala@gmail.com` or open an issue at https://github.com/mkpala/confluence-secret-pii-scanner/issues.

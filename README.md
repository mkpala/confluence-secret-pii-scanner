# Secret, Token & PII Scanner for Confluence (ISO 27001 / GDPR)

Zero-egress Atlassian Forge application that scans Confluence Cloud pages, code blocks, and footer comments for exposed credentials and sensitive personal data across **12 deterministic rules** — storing **only masked previews and SHA-256 fingerprints**.

## Key Capabilities

- **Runs on Atlassian (Zero External Egress):** All scanning, scoring, allowlisting, and report generation execute inside Atlassian Forge. No data ever leaves your Atlassian Cloud site.
- **12 High-Precision Rules:**
  - Secrets & Tokens: AWS IAM keys, GitHub PAT/app tokens, Stripe/Slack/OpenAI/Google API keys, PEM private key headers, database URIs with embedded passwords, JWTs, and high-entropy assigned secrets (Shannon entropy ≥ 3.8 bits/char).
  - PII & Compliance: Luhn Mod-10 payment card numbers (PAN), ISO 7064 Mod-97 IBANs, TCKN checksum / US SSN identifiers, bulk email lists (≥ 5 distinct addresses), and internal metadata/basic-auth URLs.
- **Zero Raw Secrets Stored:** Raw matched values are immediately redacted (`AKIA********MPLE`) and hashed with SHA-256 before persistence or export.
- **Governance & Evidence Export:** SHA-256 false-positive allowlist (`Mute FP` / `Restore`), Space-scoped or site-wide scans, daily scheduled checks (licensed tenants), and canonical SHA-256–stamped Markdown & formula-injection-safe CSV exports.

## Documentation & Policies

- [Privacy Policy](PRIVACY.md)
- [Security & Vulnerability Reporting](SECURITY.md)
- [Support & Issue Tracker](SUPPORT.md)

## Least-Privilege Read-Only Scopes

| Scope | Purpose |
| --- | --- |
| `storage:app` | Store redacted findings, SHA-256 allowlist hashes, and scan history in Forge KVS. |
| `read:space:confluence` | List accessible Confluence spaces for scope filtering. |
| `read:page:confluence` | Read page titles and bodies (ADF / XHTML) for scanning. |
| `read:comment:confluence` | Read footer comments on scanned pages. |

No `write:*` or external egress permissions are requested.

> Note: This repository hosts public documentation, privacy, security, and support policies only. The commercial Forge application source code is proprietary.

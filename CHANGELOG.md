# Changelog

All notable changes to `n8n-hubspot-workflow-enrollment-suppression-list-auditor` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.0] - 2026-12-01

### Added
- Initial release of `n8n-hubspot-workflow-enrollment-suppression-list-auditor` (`workflow.json`).
- Support for scheduled (24-hour interval), manual editor, and header-authenticated webhook triggers (`POST /webhook/hubspot-suppression-audit`).
- `Normalize Config & Safety Gate` enforcing `SANDBOX_MODE=true` and `DRY_RUN=true` defaults, safe `$env` reads, `https://`-only alert webhook validation, scope/exclusion keyword filters, and four mandatory global suppression categories (`Customers`, `Competitors`, `Unsubscribed`, `Open Deals`).
- `Fetch HubSpot Workflows & Lists` with `zzz_TEST_` synthetic sandbox fixtures, token redaction before downstream execution data, paginated `/automation/v4/flows` and `POST /crm/v3/lists/search` queries, bounded `/automation/v4/flows/{id}` detail fetches for contact (`0-1`) workflows, and retry/backoff on network errors, `429`, and `5xx`.
- `Audit Suppression Compliance` evaluator using whole-word exclusion matching, suppression-scoped coverage checks, `CRITICAL` or `WARNING` gap classification, and `INCOMPLETE` status tracking when fetch errors occur.
- `Live Alert Dispatch Gate`, `Dispatch Compliance Alert`, and `Finalize Audit Output` with branch-aware execution checks, granular `dispatchMode` states, and fail-closed `failOnNonCompliance` support.
- Full repository documentation (`README.md`, `DISCLAIMER.md`, `LICENSE`, `CHANGELOG.md`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).
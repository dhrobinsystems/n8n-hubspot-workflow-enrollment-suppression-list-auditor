# n8n-hubspot-workflow-enrollment-suppression-list-auditor

Inspects active HubSpot lead-nurture and outbound workflows to verify every active flow includes mandatory global suppression lists (`Customers`, `Competitors`, `Unsubscribed`, `Open Deals`), flagging compliance gaps.

## Architecture Flow

```text
[Schedule / Manual / Header-Auth Webhook Trigger]
                         |
                         v
[Normalize Config & Safety Gate (SANDBOX_MODE, DRY_RUN, Rules)]
                         |
                         v
[Fetch HubSpot Workflows & Lists (Paginated + Detail Fetch + Backoff)]
                         |
                         v
[Audit Suppression Compliance (Scope, Word Filter & 4-Category Check)]
                         |
                         v
[Live Alert Dispatch Gate (dryRun=false, sandboxMode=false, complete, gaps>0)]
         /                                               \
        v                                                 v
[Dispatch Compliance Alert]                       [Finalize Audit Output]
        \                                                 /
         +-----------------------+-----------------------+
                                 |
                                 v
                  [Structured JSON & Markdown Report]
```

```mermaid
flowchart TD
    T1["Schedule Daily Audit"] --> CG["Normalize Config and Safety Gate"]
    T2["Manual Audit Trigger"] --> CG
    T3["Webhook Audit Trigger"] --> CG
    CG --> FH["Fetch HubSpot Workflows and Lists"]
    FH --> AE["Audit Suppression Compliance"]
    AE --> DG{"Live Alert Dispatch Gate"}
    DG -->|"All Live Conditions Met"| SA["Dispatch Compliance Alert"]
    DG -->|"Sandboxed, Dry Run, Incomplete, or Compliant"| FO["Finalize Audit Output"]
    SA --> FO
```

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [Disclaimer & Liability Limitation](#disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Active marketing nurture and cold outbound sequences in HubSpot drift over time. New sequences get cloned, suppression lists get renamed or archived, or a workflow is launched without excluding existing customers, active competitors, unsubscribed or do-not-contact contacts, or prospects with open deals in the pipeline. This auditor continuously evaluates active in-scope contact workflows and surfaces missing suppression coverage before bad outreach occurs.

| Design Dimension | Risk Without Guardrails | How This Workflow Solves It |
| --- | --- | --- |
| **Reliability** | Partial API reads, list endpoints missing suppression details, or transient HTTP errors cause false compliance alarms or silent skips. | Paginates `/automation/v4/flows`, searches lists via `POST /crm/v3/lists/search`, fetches individual contact (`0-1`) flow details bounded by `maxDetailFetches`, and retries network, `429`, and `5xx` errors with exponential backoff and jitter. |
| **Idempotency** | Repeated scheduled or manual runs produce duplicate mutations or state corruption. | Performs read-only inspection against HubSpot and deterministic evaluation per snapshot, generating a unique `auditRunId` per execution without mutating CRM records. |
| **Safety Gates** | Running a workflow against live endpoints or webhooks can trigger noisy or premature alerts or leak secrets into execution logs. | Defaults to `SANDBOX_MODE=true` and `DRY_RUN=true`, enforces header auth on the webhook trigger, accepts only `https://` alert webhook URLs (excluding `YOUR_` placeholders), strips `hubspotAccessToken` before downstream nodes, and blocks live alerts when audits are incomplete. |
| **Observability** | Teams need both machine-readable counts and human-readable gap lists for triage. | Emits structured JSON (`summary`, `nonCompliantWorkflows`, `compliantWorkflows`, `skippedWorkflows`, `portalCategoryLists`, `fetchErrors`) alongside a formatted `markdownReport` and granular `dispatchMode` states. |
| **Schema & Data Integrity** | Broad substring matching or conflating workflow names/enrollment criteria with suppression rules creates false exclusions or false compliance. | Uses whole-word matching (`matchesWord`) for exclusion keywords, evaluates suppression coverage strictly from suppression data (`suppressionCriteria`, `suppressionListIds`, `excludedListIds`, `suppressions`, and `enrollmentCriteriaSummary`), and checks four suppression categories (`customers`, `competitors`, `unsubscribed`, `openDeals`). |
| **Failure Modes** | Missing tokens, partial API fetches, or malformed trigger payloads can crash execution or fire alerts on incomplete snapshots. | Falls back cleanly to sanitized `zzz_TEST_` fixtures in sandbox mode or when no valid token is provided, marks partial/errored fetches as `INCOMPLETE` (`auditComplete: false`), and supports fail-closed `failOnNonCompliance`. |

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

The workflow is organized into five operational stages across 11 nodes (9 functional nodes and 2 sticky notes) in `workflow.json`:

1. **Triggers & Entrypoints (`Schedule Daily Audit`, `Manual Audit Trigger`, `Webhook Audit Trigger`):**
   - `Schedule Daily Audit` runs on a 24-hour interval by default.
   - `Manual Audit Trigger` lets operators run ad-hoc checks inside the n8n canvas.
   - `Webhook Audit Trigger` exposes `POST /webhook/hubspot-suppression-audit` protected by header authentication (`YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL`) so external schedulers or RevOps runbooks can pass runtime overrides in `body`.

2. **Config & Safety Gate (`Normalize Config & Safety Gate`):**
   - Reads runtime overrides from webhook/manual input first and falls back to safe `$env` reads (`SANDBOX_MODE`, `DRY_RUN`, `FAIL_ON_NON_COMPLIANCE`, `HUBSPOT_ACCESS_TOKEN`, `ALERT_WEBHOOK_URL`) and default values.
   - Enforces `SANDBOX_MODE=true` and `DRY_RUN=true` unless explicitly set to `false`.
   - Validates `alertWebhookUrl` against `/^https:\/\/\S+$/i` and rejects placeholders containing `YOUR_`.
   - Builds normalized keyword arrays for workflow inclusion (`workflowScopeKeywords`), whole-word workflow exclusion (`workflowExcludeKeywords`), and the four required suppression categories (`customers`, `competitors`, `unsubscribed`, `openDeals`).
   - Clamps numeric bounds (`maxPages` 1 to 50, `pageSize` 10 to 100, `maxDetailFetches` 1 to 1000, `maxRetries` 1 to 8, `retryBaseDelayMs` 250 to 30000).

3. **Data Extraction, Detail Fetch, Pagination & Retries (`Fetch HubSpot Workflows & Lists`):**
   - Strips `hubspotAccessToken` into `safeCfg` before returning data so access tokens are not persisted in downstream execution outputs.
   - When `useSyntheticFixtures` is `true` (`sandboxMode` is `true` or no valid token is provided), loads synthetic `zzz_TEST_` workflows and suppression lists.
   - In live mode:
     - Paginates `GET /automation/v4/flows` using `limit` and `after`, recording a truncation notice in `fetchErrors` if `maxPages` is reached with more pages remaining.
     - Queries `POST /crm/v3/lists/search` with `{ query: '', count: 500, offset }` across up to `maxPages`, recording a truncation notice if `maxPages` is reached with `hasMore` still true.
     - Filters enabled contact workflows (`!objectTypeId || String(objectTypeId) === '0-1'`) not excluded by `excludeKeywords`, caps detail lookups at `maxDetailFetches`, and calls `GET /automation/v4/flows/{id}` to retrieve suppression lists and criteria, merging flow details back onto each workflow summary.
     - Retries only on network errors or HTTP `429` / `5xx` responses with exponential backoff (`retryBaseDelayMs * 2^(attempt - 1)`) plus random jitter (`0..249` ms), without retrying non-retryable `401`/`403`/`404` responses.

4. **Scope Filtering, Matching & Compliance Evaluation (`Audit Suppression Compliance`):**
   - Catalogs all returned lists against `suppressionRules` (`customers`, `competitors`, `unsubscribed`, `openDeals`) and identifies any category with zero portal lists in `missingPortalSuppressionLists`.
   - Skips workflows that are inactive/paused, non-contact (`objectTypeId` other than `0-1`), outside `scopeKeywords`, or matched as whole words by `excludeKeywords`.
   - Resolves referenced list IDs (`suppressionListIds`, `excludedListIds`, `suppressions`, and list IDs inside `suppressionCriteria`) against `listCatalog` and checks `suppressionCriteria` and `enrollmentCriteriaSummary` for each category.
   - Flags non-compliant workflows with `CRITICAL` severity if `unsubscribed` or `customers` is missing, and `WARNING` otherwise.
   - Sets `auditComplete = fetchErrors.length === 0` and `status` to `'INCOMPLETE'` when `fetchErrors.length > 0`, `'COMPLIANT'` when complete with zero gaps, or `'NON-COMPLIANT'` when complete with gaps.

5. **Dispatch Gate & Final Output (`Live Alert Dispatch Gate`, `Dispatch Compliance Alert`, `Finalize Audit Output`):**
   - `Live Alert Dispatch Gate` requires all five conditions to pass:
     - `dryRun === false`
     - `sandboxMode === false`
     - `auditComplete === true`
     - `nonCompliantCount > 0`
     - `alertWebhookUrl` is non-empty
   - `Dispatch Compliance Alert` sends `POST` with `{ text, channel, summary, nonCompliantWorkflows, markdownReport }` with retry enabled (`maxTries: 3`, `waitBetweenTries: 1500` ms) and `onError: "continueRegularOutput"`.
   - `Finalize Audit Output` inspects `$('Dispatch Compliance Alert').isExecuted` and its output payload to determine `dispatchedLiveAlert` and `dispatchMode` (`LIVE_ALERT_SENT`, `LIVE_ALERT_FAILED`, `SANDBOX_SUPPRESSED`, `DRY_RUN_SUPPRESSED`, `AUDIT_INCOMPLETE_ALERT_SKIPPED`, `NO_ALERT_NEEDED`, or `NO_ALERT_WEBHOOK_CONFIGURED`), and throws an error when `failOnNonCompliance` is `true` and either `!overallCompliant` or `!auditComplete`.

## Prerequisites & Required Scopes / Credentials

- **n8n Platform:** n8n v1.x self-hosted or cloud with JavaScript Code nodes (`typeVersion: 2`), Webhook node (`typeVersion: 2`), and HTTP Request node (`typeVersion: 4.2`).
- **HubSpot Private App Token (`HUBSPOT_ACCESS_TOKEN`):**
  - Read access to HubSpot automation flows (`/automation/v4/flows` and `/automation/v4/flows/{id}`).
  - Read access to HubSpot CRM lists (`/crm/v3/lists/search`).
- **Webhook Header Auth Credential (`YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL`):**
  - Configured in n8n for `Webhook Audit Trigger` (`POST /webhook/hubspot-suppression-audit`).
- **Alert Webhook Destination (Optional for Live Alerts):**
  - An `https://` webhook URL (`ALERT_WEBHOOK_URL`) and target channel name (`SLACK_CHANNEL_NAME`).
- **Pre-Run Checklist:**
  - Keep `SANDBOX_MODE=true` and `DRY_RUN=true` during initial import and fixture verification.
  - Ensure your HubSpot suppression lists follow clear, consistent naming conventions matching your four suppression keyword lists.
  - Supply credentials via environment variables or n8n credentials rather than hardcoding secrets in workflow parameters.

## Quick Start & Staged Go-Live Steps

### Stage 1: Sandbox Verification (`SANDBOX_MODE=true`, `DRY_RUN=true`)

1. Copy `.env.example` to `.env` and keep `SANDBOX_MODE=true` and `DRY_RUN=true`.
2. Import `workflow.json` into n8n (`Workflows` -> `Import from File`).
3. Click **Execute Workflow** on `Manual Audit Trigger`.
4. Inspect `Finalize Audit Output`: verify `summary.dataSourceMode` is `"sandbox_synthetic"`, `summary.status` is `"NON-COMPLIANT"`, `dispatchMode` is `"SANDBOX_SUPPRESSED"`, and `dispatchedLiveAlert` is `false`.

### Stage 2: Live Read-Only Audit (`SANDBOX_MODE=false`, `DRY_RUN=true`)

1. Set `HUBSPOT_ACCESS_TOKEN` to a read-scoped HubSpot Private App token (never commit real tokens to git).
2. Set `SANDBOX_MODE=false` and keep `DRY_RUN=true`.
3. Send a request to the webhook endpoint with your configured header auth credential:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hubspot-suppression-audit" \
  -H "Content-Type: application/json" \
  -H "X-Audit-Auth: YOUR_WEBHOOK_HEADER_TOKEN" \
  -d '{
    "sandboxMode": false,
    "dryRun": true
  }'
```

4. Inspect `summary`, `portalCategoryLists`, `nonCompliantWorkflows`, and `fetchErrors` to confirm all pages and flow details were retrieved (`auditComplete: true`) and your keyword rules match your portal.

### Stage 3: Staged Live Alerting (`SANDBOX_MODE=false`, `DRY_RUN=false`)

1. Set `ALERT_WEBHOOK_URL` to a valid `https://` endpoint and `SLACK_CHANNEL_NAME` to your target channel.
2. Set `SANDBOX_MODE=false` and `DRY_RUN=false` via environment variables or webhook payload.
3. Run a test execution and verify `dispatchMode` is `"LIVE_ALERT_SENT"` (when gaps exist and `auditComplete` is `true`) or `"NO_ALERT_NEEDED"` (when all audited workflows pass).
4. Enable `Schedule Daily Audit` for automated 24-hour checks.

## Configuration / Environment Variables & Parameters

| Variable / Parameter | Type | Default | Operational Behavior |
| --- | --- | --- | --- |
| `SANDBOX_MODE` / `sandboxMode` | boolean | `true` | When `true`, loads synthetic `zzz_TEST_` fixtures and suppresses live alert dispatch. |
| `DRY_RUN` / `dryRun` | boolean | `true` | When `true`, blocks live alert webhook dispatch even when `SANDBOX_MODE=false`. |
| `FAIL_ON_NON_COMPLIANCE` / `failOnNonCompliance` | boolean | `false` | When `true`, `Finalize Audit Output` throws an error if `!overallCompliant` or `!auditComplete`. |
| `HUBSPOT_BASE_URL` / `hubspotBaseUrl` | string | `https://api.hubapi.com` | HubSpot API base URL with trailing slashes stripped. |
| `HUBSPOT_ACCESS_TOKEN` / `hubspotAccessToken` | string | `""` | Bearer token for HubSpot API calls; stripped before downstream nodes. Empty or `YOUR_*` triggers synthetic fallback. |
| `maxPages` | integer | `10` | Maximum pagination pages per flow list and list search request (clamped to `1..50`). |
| `pageSize` | integer | `50` | Page size (`limit`) for `GET /automation/v4/flows` (clamped to `10..100`). |
| `maxDetailFetches` | integer | `300` | Maximum `GET /automation/v4/flows/{id}` calls per run for candidate contact flows (clamped to `1..1000`). |
| `maxRetries` | integer | `4` | Maximum retry attempts on network errors, HTTP `429`, and HTTP `5xx` (clamped to `1..8`). |
| `retryBaseDelayMs` | integer | `1000` | Base delay in ms for exponential backoff plus jitter (clamped to `250..30000`). |
| `workflowScopeKeywords` | string[] / CSV | `nurture,lead-nurture,lead nurture,outbound,sequence,cadence,drip,prospect` | Case-insensitive keywords identifying workflows in lead-nurture or outbound scope. |
| `workflowExcludeKeywords` | string[] / CSV | `internal,ops,billing,invoice,onboarding-only,archive` | Case-insensitive whole-word keywords (`matchesWord`) excluded from audit evaluation. |
| `suppressionCustomersKeywords` | string[] / CSV | `customer,customers,active customer,closed won` | Keywords matching the `customers` suppression category. |
| `suppressionCompetitorsKeywords` | string[] / CSV | `competitor,competitors,rival` | Keywords matching the `competitors` suppression category. |
| `suppressionUnsubscribedKeywords` | string[] / CSV | `unsubscribed,opt out,opt-out,do not contact,dnc,suppressed` | Keywords matching the `unsubscribed` suppression category. |
| `suppressionOpenDealsKeywords` | string[] / CSV | `open deal,open deals,active deal,in pipeline,opportunity` | Keywords matching the `openDeals` suppression category. |
| `ALERT_WEBHOOK_URL` / `alertWebhookUrl` | string | `""` | Must match `/^https:\/\/\S+$/i` and not contain `YOUR_` to be accepted for live alert dispatch. |
| `SLACK_CHANNEL_NAME` / `slackChannelName` | string | `YOUR_SLACK_CHANNEL_NAME` | Channel identifier included in the JSON alert payload. |

## Data / Payload / Field / Assertion Reference

### Webhook Request Body Example

```json
{
  "sandboxMode": true,
  "dryRun": true,
  "failOnNonCompliance": false,
  "workflowScopeKeywords": ["nurture", "outbound", "sequence"],
  "workflowExcludeKeywords": ["internal", "archive"],
  "suppressionCustomersKeywords": ["customer", "customers"],
  "suppressionCompetitorsKeywords": ["competitor", "competitors"],
  "suppressionUnsubscribedKeywords": ["unsubscribed", "dnc"],
  "suppressionOpenDealsKeywords": ["open deal", "open deals"]
}
```

### Audit Output Fields

| Field Path | Type | Description |
| --- | --- | --- |
| `dispatchedLiveAlert` | boolean | `true` only when `Dispatch Compliance Alert` ran and did not return an `error` object. |
| `dispatchMode` | string | `LIVE_ALERT_SENT`, `LIVE_ALERT_FAILED`, `SANDBOX_SUPPRESSED`, `DRY_RUN_SUPPRESSED`, `AUDIT_INCOMPLETE_ALERT_SKIPPED`, `NO_ALERT_NEEDED`, or `NO_ALERT_WEBHOOK_CONFIGURED`. |
| `summary.status` | string | `"INCOMPLETE"` when `fetchErrors.length > 0`; otherwise `"COMPLIANT"` or `"NON-COMPLIANT"`. |
| `summary.auditComplete` | boolean | `true` only when `fetchErrors.length === 0`. |
| `summary.overallCompliant` | boolean | `true` only when `nonCompliantWorkflows.length === 0`. |
| `summary.missingPortalSuppressionLists` | string[] | Suppression categories (`customers`, `competitors`, `unsubscribed`, `openDeals`) with zero matching portal lists. |
| `nonCompliantWorkflows[].severity` | string | `"CRITICAL"` if `unsubscribed` or `customers` is in `missingSuppressions`; otherwise `"WARNING"`. |
| `nonCompliantWorkflows[].categoryCoverage` | object | Boolean map for `customers`, `competitors`, `unsubscribed`, and `openDeals`. |
| `nonCompliantWorkflows[].matchedLists` | object | Matched portal list names per suppression category. |
| `markdownReport` | string | Concise Markdown summary of audit status, completeness warnings, missing portal lists, and flagged workflows. |

### Compliance Evaluation Rules

1. **Active Contact Flow in Scope:** Workflow is enabled, has no `objectTypeId` or `objectTypeId === '0-1'`, matches at least one `workflowScopeKeywords` entry, and does not match any `workflowExcludeKeywords` entry using whole-word matching (`matchesWord`).
2. **Suppression-Only Coverage Check:** Evaluates coverage from referenced suppression/exclusion list IDs and explicit suppression text (`enrollmentCriteriaSummary` and `suppressionCriteria`), avoiding false positives from workflow names or inclusion filters.
3. **Four Mandatory Categories:** Verifies `customers`, `competitors`, `unsubscribed`, and `openDeals` for every audited workflow.

## Error Handling, Rate Limits & Edge Cases

- **Network Errors, HTTP `429`, & HTTP `5xx`:** `hsRequest` retries up to `maxRetries` times with exponential backoff (`retryBaseDelayMs * 2^(attempt - 1)`) plus random jitter (`0..249` ms). Non-retryable client statuses (`401`, `403`, `404`) fail immediately without wasted retries.
- **Pagination & Detail Caps:** If `maxPages` is reached while more pages exist, or if active contact candidate flows exceed `maxDetailFetches`, a descriptive message is appended to `fetchErrors` and `auditComplete` becomes `false`.
- **Incomplete Audit Protection:** When `fetchErrors.length > 0`, `summary.status` becomes `"INCOMPLETE"` and `Live Alert Dispatch Gate` blocks live alerts so partial data is not mistaken for missing suppressions.
- **Alert Webhook Failures:** `Dispatch Compliance Alert` retries up to `3` times (`1500` ms apart) and continues to `Finalize Audit Output`, which reports `dispatchedLiveAlert: false` and `dispatchMode: "LIVE_ALERT_FAILED"`.
- **Fail-Closed Enforcement:** When `failOnNonCompliance` is `true`, `Finalize Audit Output` throws an error if `!overallCompliant` or `!auditComplete`.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `dataSourceMode` is `"sandbox_synthetic"` or `"missing_token_fallback"` | `sandboxMode` is `true` or `hubspotAccessToken` / `HUBSPOT_ACCESS_TOKEN` is missing or starts with `YOUR_`. | Set a valid HubSpot token and set `sandboxMode: false` / `SANDBOX_MODE=false`. |
| `summary.status` is `"INCOMPLETE"` | One or more HubSpot flow/list/detail requests failed or hit `maxPages` / `maxDetailFetches`. | Inspect `fetchErrors`, verify HubSpot scopes/token, or increase `maxPages` / `maxDetailFetches`. |
| `inScopeActiveWorkflowsAudited` is `0` | Workflows are disabled, have a non-contact `objectTypeId`, don't match `workflowScopeKeywords`, or match `workflowExcludeKeywords` as whole words. | Adjust `workflowScopeKeywords` and `workflowExcludeKeywords` to match your portal's active contact workflows. |
| Suppression lists in HubSpot are not recognized | List names do not contain the configured suppression keywords. | Add your list naming terms to `suppressionCustomersKeywords`, `suppressionCompetitorsKeywords`, `suppressionUnsubscribedKeywords`, or `suppressionOpenDealsKeywords`. |
| `dispatchMode` is `"NO_ALERT_WEBHOOK_CONFIGURED"` | `alertWebhookUrl` / `ALERT_WEBHOOK_URL` is blank, not `https://`, or still contains `YOUR_`. | Provide a valid `https://` webhook URL without `YOUR_` placeholders. |

## Repository Layout

```text
n8n-hubspot-workflow-enrollment-suppression-list-auditor/
|-- workflow.json
|-- README.md
|-- DISCLAIMER.md
|-- LICENSE
|-- CHANGELOG.md
|-- .env.example
|-- .gitignore
`-- examples/
    `-- sample-output.md
```

- `workflow.json`: Importable n8n workflow with schedule/manual/header-auth webhook triggers, config/safety gate, paginated HubSpot flow/list/detail fetcher with backoff, suppression compliance auditor, live alert dispatch gate, output finalizer, and sticky notes.
- `README.md`: Full engineering documentation, diagrams, setup guide, configuration reference, and troubleshooting guide.
- `DISCLAIMER.md`: Standalone liability limitation, CRM automation risk notice, and user compliance responsibilities.
- `LICENSE`: MIT License copyrighted to `2026 dhRobin Systems`.
- `CHANGELOG.md`: Release history in Keep a Changelog format starting at `1.0.0`.
- `.env.example`: Environment variable template with safe defaults and placeholders.
- `.gitignore`: Git ignore rules covering `.env`, `.env.*` (with `!.env.example`), credentials, test outputs, and OS/editor files.
- `examples/sample-output.md`: Sanitized sample output payload generated in sandbox mode.

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-workflow-enrollment-suppression-list-auditor`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.

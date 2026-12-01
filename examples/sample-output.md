# Sanitized Sample Output (`SANDBOX_MODE=true`, `DRY_RUN=true`)

Below is an example output produced by `Finalize Audit Output` when running in safe sandbox mode with synthetic `zzz_TEST_` fixtures.

```json
{
  "dispatchedLiveAlert": false,
  "dispatchMode": "SANDBOX_SUPPRESSED",
  "summary": {
    "auditRunId": "audit_2026-12-01T06-00-00-000Z",
    "auditedAt": "2026-12-01T06-00-00.120Z",
    "sandboxMode": true,
    "dryRun": true,
    "dataSourceMode": "sandbox_synthetic",
    "status": "NON-COMPLIANT",
    "totalWorkflowsScanned": 5,
    "inScopeActiveWorkflowsAudited": 3,
    "compliantCount": 1,
    "nonCompliantCount": 2,
    "skippedCount": 2,
    "overallCompliant": false,
    "auditComplete": true,
    "missingPortalSuppressionLists": [],
    "fetchErrorsCount": 0
  },
  "nonCompliantWorkflows": [
    {
      "workflowId": "zzz_TEST_WF_2002",
      "workflowName": "zzz_TEST_Outbound_Prospecting_Sequence",
      "compliant": false,
      "severity": "CRITICAL",
      "missingSuppressions": [
        "competitors",
        "openDeals"
      ],
      "categoryCoverage": {
        "customers": true,
        "competitors": false,
        "unsubscribed": true,
        "openDeals": false
      },
      "matchedLists": {
        "customers": [
          "Global Suppression - Customers"
        ],
        "competitors": [],
        "unsubscribed": [
          "Global Suppression - Unsubscribed"
        ],
        "openDeals": []
      },
      "referencedListCount": 2
    },
    {
      "workflowId": "zzz_TEST_WF_2003",
      "workflowName": "zzz_TEST_Lead_Nurture_Product_Tour",
      "compliant": false,
      "severity": "CRITICAL",
      "missingSuppressions": [
        "customers",
        "competitors",
        "unsubscribed",
        "openDeals"
      ],
      "categoryCoverage": {
        "customers": false,
        "competitors": false,
        "unsubscribed": false,
        "openDeals": false
      },
      "matchedLists": {
        "customers": [],
        "competitors": [],
        "unsubscribed": [],
        "openDeals": []
      },
      "referencedListCount": 0
    }
  ],
  "compliantWorkflows": [
    {
      "workflowId": "zzz_TEST_WF_2001",
      "workflowName": "zzz_TEST_Lead_Nurture_Inbound_Main",
      "compliant": true,
      "severity": "PASS",
      "missingSuppressions": [],
      "categoryCoverage": {
        "customers": true,
        "competitors": true,
        "unsubscribed": true,
        "openDeals": true
      },
      "matchedLists": {
        "customers": [
          "Global Suppression - Customers"
        ],
        "competitors": [
          "Global Suppression - Competitors"
        ],
        "unsubscribed": [
          "Global Suppression - Unsubscribed"
        ],
        "openDeals": [
          "Global Suppression - Open Deals"
        ]
      },
      "referencedListCount": 4
    }
  ],
  "skippedWorkflows": [
    {
      "workflowId": "zzz_TEST_WF_2004",
      "workflowName": "zzz_TEST_Internal_Task_Assignment",
      "active": true,
      "reason": "outside_nurture_outbound_scope"
    },
    {
      "workflowId": "zzz_TEST_WF_2005",
      "workflowName": "zzz_TEST_Outbound_Legacy_Paused",
      "active": false,
      "reason": "inactive_or_paused"
    }
  ],
  "portalCategoryLists": {
    "customers": [
      {
        "id": "zzz_TEST_LIST_CUSTOMERS",
        "name": "Global Suppression - Customers"
      }
    ],
    "competitors": [
      {
        "id": "zzz_TEST_LIST_COMPETITORS",
        "name": "Global Suppression - Competitors"
      }
    ],
    "unsubscribed": [
      {
        "id": "zzz_TEST_LIST_UNSUBSCRIBED",
        "name": "Global Suppression - Unsubscribed"
      }
    ],
    "openDeals": [
      {
        "id": "zzz_TEST_LIST_OPEN_DEALS",
        "name": "Global Suppression - Open Deals"
      }
    ]
  },
  "fetchErrors": [],
  "markdownReport": "# HubSpot Suppression Audit (audit_2026-12-01T06-00-00-000Z)\n- **Status:** NON-COMPLIANT\n- **Source:** sandbox_synthetic (sandbox=true, dryRun=true)\n- **Audited Active Nurture/Outbound:** 3 | Compliant: 1 | Non-Compliant: 2\n\n- **[CRITICAL] zzz_TEST_Outbound_Prospecting_Sequence** (`zzz_TEST_WF_2002`) — Missing: competitors, openDeals\n- **[CRITICAL] zzz_TEST_Lead_Nurture_Product_Tour** (`zzz_TEST_WF_2003`) — Missing: customers, competitors, unsubscribed, openDeals"
}
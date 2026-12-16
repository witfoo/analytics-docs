# Auditor

Read the findings of the [Auditor](../../user-guide/auditor/index.md). The Auditor endpoints need a license that includes the Auditor. Every request carries the bearer token of a signed-in user and reads only that user's organization.

## Endpoints

| Method | Path | Permission | Description |
| --- | --- | --- | --- |
| GET | `/v1/audit/findings` | `auditor:read` | List findings, with filters |
| GET | `/v1/audit/findings/summary` | `auditor:read` | Failing and total checks per control for one framework |
| GET | `/v1/audit/findings/:findingId` | `auditor:read` | One finding by its `finding_id` |

Findings, runs, checks and connectors share the `/v1/audit` prefix; this page covers the findings.

---

## GET /v1/audit/findings

Lists findings. Each check shows once, with its newest finding. The filters combine, so a finding must match all of those you give.

### Query Parameters

| Parameter | Description |
| --- | --- |
| `connector_type` | `microsoft_365`, `aws`, `gcp`, `oci`, `azure`, `qualys`, `nessus` or `carson_saint` |
| `status` | `pass`, `fail`, `error` or `not_applicable` |
| `severity` | `critical`, `high`, `medium`, `low` or `info` |
| `run_id` | Only the findings of one run |
| `attack_technique_id` | Only the findings that carry this MITRE ATT&CK technique |
| `framework_id` | Only the findings that map to this framework |
| `control_id` | Only the findings of one control of that framework. Needs `framework_id`, otherwise `400` |
| `limit` | Results per page. The default is 100 and the most is 1,000 |
| `offset` | Results to skip |

`control_id` is the control's id as the Compliance report carries it (`control_id` in each control of a framework's `controls`). The findings it returns are the same ones the Compliance page counts as **Audit findings (N)** for that control.

### Response

```json
{
  "findings": [],
  "total": 0
}
```

`total` is the number of findings that match, across all pages. When you pass `framework_id` and `control_id`, the answer is `{"findings": [], "total": 0, "not_mapped": true}`, not a guess, if the framework's checks cannot be matched to its controls (MITRE ATT&CK is one), if its controls cannot be read, or if `control_id` is not one of its controls.

---

## GET /v1/audit/findings/summary

Counts the failing and the total checks of one framework, by control, using the newest finding of each check.

### Query Parameters

| Parameter | Description |
| --- | --- |
| `framework_id` | Required, otherwise `400` |

### Response

| Field | Description |
|-------|-------------|
| `framework_id` | The framework asked for |
| `controls` | Counts keyed by the control id as the audit catalog writes it: `{"fail": n, "total": n}` |
| `by_control` | Counts keyed by the framework's own control id, the id the Compliance page uses: `{"fail": n, "total": n}`. Only controls with at least one check appear. Absent when `not_mapped` is `true` |
| `not_mapped` | `true` when the framework's checks cannot be matched to its controls: MITRE ATT&CK, or a framework whose controls cannot be read |

```json
{
  "framework_id": "csc8",
  "controls": { "5.2": { "fail": 1, "total": 2 } },
  "by_control": { "5": { "fail": 1, "total": 2 } }
}
```

For CIS Controls, only checks labelled CSC8 or CIS-Controls are matched to a control. The checks of the CIS platform benchmarks (for example CIS-M365 or CIS-AWS) number their sections differently and are not.

---

## GET /v1/audit/findings/:findingId

Returns one finding, exactly as it was stored. The answer is `400` for a `findingId` that is not a UUID and `404` when the organization has no such finding.

---

## Error Responses

| Status | Description |
|--------|-------------|
| 400 | A missing or invalid parameter |
| 401 | Missing or invalid JWT token |
| 403 | Insufficient permissions, or a license without the Auditor |
| 404 | Finding not found |
| 500 | Internal server error |

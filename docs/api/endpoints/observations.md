# Observations

An observation is a rule that raises or lowers a work unit's suspicion score. Its criteria are tested against the nodes, the edges or the whole of a work unit during analysis, and it has a suspicion step. A node observation changes the suspicion score of the matching nodes, and so of the work unit. An edge observation does so only for the vulnerable host rule (field `vulnerable_external_edge`, observation 103). A work unit observation, such as observation 4, records its match on the work unit and does not change the score. WitFoo ships a set of observations and you can add your own.

## Endpoints

| Method | Path | Description | Permission |
|--------|------|-------------|------------|
| GET | `/v1/observations` | List observations | `observations:read` |
| GET | `/v1/observations/:id` | Get one observation | `observations:read` |
| POST | `/v1/observations` | Create an observation | `observations:write` |
| PUT | `/v1/observations/:id` | Replace an observation | `observations:write` |
| PATCH | `/v1/observations/:id/enabled` | Turn an observation on or off | `observations:write` |
| DELETE | `/v1/observations/:id` | Delete an observation | `observations:delete` |

The `observations:manage` permission grants all of these. The `:id` is the observation's number.

---

## The observation object

| Field | Type | Description |
|-------|------|-------------|
| `observation_id` | integer | The observation's number (the path parameter `:id`) |
| `name` | string | Required |
| `description` | string | What the observation detects |
| `category` | string | `pattern`, `activity`, `severity`, `data`, `threat` or `attribution` |
| `criteria_type` | string | `node`, `edge` or `incident` (a work unit). An enabled observation needs one |
| `criteria` | object | `field`, `operator`, `value` and, optionally, `and` |
| `suspicion_step` | number | -1.0 to 1.0. -0.25 lowers the suspicion score by 25% |
| `enabled` | boolean | Whether the observation is applied |
| `applies_to_mo_ids` | array | The Work Definition numbers the observation is limited to. Empty means all |
| `created_by`, `created_at`, `updated_at` | | Set by the platform |

The engine reads these `operator` values: `gt`, `gte`, `lt`, `lte`, `eq`, `ne` (also written `>`, `>=`, `<`, `<=`, `=`, `==` and `!=`), `contains`, `count_gt`, `count_gte`, `count_lt`, `count_lte`, `count_eq`, `not_empty` and `is_empty`. An operator it does not know never matches.

### The `and` conditions

`criteria.and` is a list of further conditions, each with `field`, `operator` and `value`. All of them must hold, as well as the one in `field`, `operator` and `value`. Only a node observation evaluates `and`, so an observation with an `and` and a `criteria_type` other than `node` is refused with `400` and the message `Observation validation failed`. The `and` conditions of a node observation are kept when the observation is read or saved, and all of them are evaluated.

A condition on `bytes_transferred` is not met for a node that has no byte data. A recorded 0 still matches. Nothing records a node's byte count yet, so observations 10 to 16, which all test it, match no node. Observation 13 (No Data Transfer) used to match every node and lower the suspicion score of every new work unit; it no longer does. Work units that were analyzed before the upgrade keep the score they had.

!!! note "Observation 4 (Likely Misconfigured)"
    Which form of observation 4 an organization holds depends on how the organization was created. The default organization's seed holds the work unit form (`criteria_type` incident), which on an appliance installed before 1.2.2 carries an `and`. An organization created later, or one that never received that seed, holds the node form (`tags contains misconfigured`, no `and`). On the node form nothing needs changing.

    Where it is the work unit form, observation 4 still carries an `and` (`unique_sets` is 1 and `unique_products` is 1) that nothing evaluates, so a `PUT` or `POST` that sends it whole is refused until you remove the `and`. `GET` the observation and, only if it shows an `and`, remove it from `criteria` and `PUT` the `data` object of the answer back (not the `success`/`message` wrapper): a `PUT` replaces the observation, so a field you leave out is reset (`enabled` to false, `suspicion_step` to 0, `applies_to_mo_ids` to all Work Definitions). Do not set `criteria_type` to `node` to get round it: the observation would stay enabled and match no node. Turning it on or off with `PATCH /v1/observations/:id/enabled` is not affected. A new install seeds the default organization's observation 4 without the `and`.

---

## GET /v1/observations

Returns every observation of the organization. There are no filters and no paging.

### Example Request

```bash
curl -X GET "https://analytics.example.com/api/v1/observations" \
  -H "Authorization: Bearer $TOKEN"
```

### Example Response

```json
{
  "success": true,
  "message": "Observations retrieved successfully",
  "data": [
    {
      "org_id": "witfoo",
      "observation_id": 13,
      "name": "No Data Transfer",
      "description": "Host node with no data transfer observed (likely benign)",
      "category": "data",
      "criteria_type": "node",
      "criteria": {
        "field": "bytes_transferred",
        "operator": "eq",
        "value": 0,
        "and": [
          { "field": "node_type", "operator": "eq", "value": "asset" }
        ]
      },
      "suspicion_step": -0.25,
      "enabled": true,
      "created_by": "system",
      "created_at": "2026-12-01T09:00:00Z",
      "updated_at": "2026-12-01T09:00:00Z"
    }
  ]
}
```

---

## GET /v1/observations/:id

Retrieve one observation. The answer is `404` when the organization has no observation with that number.

### Example Request

```bash
curl -X GET "https://analytics.example.com/api/v1/observations/13" \
  -H "Authorization: Bearer $TOKEN"
```

---

## POST /v1/observations

Create an observation. The body is an observation object. `name` is required.

### Example Request

```bash
curl -X POST "https://analytics.example.com/api/v1/observations" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "More than 10 leads from a node",
    "description": "Node generated more than 10 leads",
    "category": "activity",
    "criteria_type": "node",
    "criteria": { "field": "lead_count", "operator": "gt", "value": 10 },
    "suspicion_step": 0.5,
    "enabled": true
  }'
```

An invalid body is refused with `400` and the message `Observation validation failed`.

---

## PUT /v1/observations/:id

Replace an observation. The body is a whole observation object, so send every field you want to keep. A body with only one field, such as `{"suspicion_step": 0.5}`, is refused with `400`, because `name` is required.

### Example Request

```bash
curl -X PUT "https://analytics.example.com/api/v1/observations/18" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "More than 10 leads from a node",
    "description": "Node generated more than 10 leads",
    "category": "activity",
    "criteria_type": "node",
    "criteria": { "field": "lead_count", "operator": "gt", "value": 10 },
    "suspicion_step": 0.25,
    "enabled": true
  }'
```

---

## PATCH /v1/observations/:id/enabled

Turn an observation on or off. The body must carry `enabled`.

```bash
curl -X PATCH "https://analytics.example.com/api/v1/observations/18/enabled" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"enabled": false}'
```

---

## DELETE /v1/observations/:id

Delete an observation by its number.

### Example Request

```bash
curl -X DELETE "https://analytics.example.com/api/v1/observations/18" \
  -H "Authorization: Bearer $TOKEN"
```

### Example Response

```json
{
  "success": true,
  "message": "Observation deleted successfully"
}
```

---

## Error Responses

| Status | Description |
|--------|-------------|
| 400 | Invalid request body, observation number or observation |
| 401 | Missing or invalid JWT token |
| 403 | Insufficient permissions |
| 404 | Observation not found |
| 500 | Internal server error |

# Observations

Observations are rules that raise or lower a work unit's suspicion score. Each one names criteria that are tested against the nodes, the edges or the whole of a work unit during analysis, and a suspicion impact. A node observation changes the suspicion score of the matching nodes, and so of the work unit. An edge observation does so only for the vulnerable host rule (field `vulnerable_external_edge`, observation 103). A work unit observation, such as observation 4, records its match on the work unit and does not change the score. WitFoo ships a set of observations, and you can add your own. In the UI the page is called **Work Observations**.

## Observation Properties

| Field | Description |
| --- | --- |
| **Name** | Brief name of the observation |
| **Description** | What the observation detects |
| **Category** | Pattern, Activity, Severity, Data, Threat or Attribution |
| **Applies To** | Nodes, Edges or Incidents (work units): what the criteria are tested against |
| **Criteria** | A field, an operator and a value. A node observation can also carry further conditions (`and`) that must all hold. The engine reads these operators: `gt`, `gte`, `lt`, `lte`, `eq`, `ne`, `contains`, `count_gt`, `count_gte`, `count_lt`, `count_lte`, `count_eq`, `not_empty` and `is_empty` (the symbols `>`, `>=`, `<`, `<=`, `=`, `==` and `!=` also work). Any other operator is never met |
| **Suspicion Impact** (`suspicion_step`) | A fraction from -1.0 to 1.0, for example -0.25 or 0.5. A negative figure lowers the suspicion score when a node observation (or the vulnerable host edge rule) matches, a positive figure raises it. A work unit observation records its match and does not change the score. Any figure outside that range is refused with `400` |
| **Work Definitions** | The Work Definitions the observation applies to, or all of them |
| **Enabled** | The on/off switch in the **Status** column |

## Creating and Editing Observations

1. Navigate to **Observer** > **Work Observations**.
2. Click **Create Observation**.
3. Fill in the **Guided form**, then click **Create**. (The **JSON editor** tab does not save what you type in 1.2.2: only the Guided form's fields are sent.) Enter the suspicion impact as a fraction (-1.0 to 1.0), not as a percentage. The form's own label and hint ("Suspicion Impact (%)" and "Percentage to adjust suspicion score (-100 to +100)") are wrong in 1.2.2: ignore them. Typing 25 is refused with `400`.

Each row has buttons to view an observation's details, edit it and delete it.

The guided form holds one condition. When you save an observation with the guided form, its `and` conditions are dropped.

!!! warning "The Guided form works only for `contains` conditions"
    The Guided form's operator list (for example `equals`, `greater_than`, `in`, `exists`) holds names the engine does not read, and it sends the value as text, which the engine reads as 0 in a numeric comparison. An observation saved with the Guided form therefore matches only with `contains`. For any other operator, create or change the observation through the API (`POST` or `PUT /api/v1/observations`, which needs `observations:write`) or an MCP client, with the operator names listed in the table above and a number as a number. See the [Observations API](../../api/endpoints/observations.md). The form is not changed in 1.2.2.

## How an Observation Matches

- The `and` conditions of a node observation are kept and evaluated, all of them. Only node observations evaluate `and`.
- A condition on bytes transferred is not met for a node that has no byte data. A recorded 0 still matches. Nothing records a node's byte count yet, so observations 10 to 16, which all test it, match no node.
- Observation 13 (No Data Transfer) used to match every node, so it lowered the suspicion score of every new work unit. It no longer matches, so some new work units score higher than they would have before. Work units that were analyzed before the upgrade keep the score they had; analyzing them again does not remove it.

!!! note "Observation 4 (Likely Misconfigured)"
    Which form of observation 4 an organization holds depends on how the organization was created. The default organization's seed holds the work unit form (`criteria_type` incident), which on an appliance installed before 1.2.2 carries an `and`. An organization created later, or one that never received that seed, holds the node form (`tags contains misconfigured`, no `and`). On the node form nothing needs changing.

    Where it is the work unit form, the built-in observation 4 keeps an `and` that nothing evaluates, so a `PUT` or an MCP `update_observation` that sends it whole is refused until you remove the `and`. Fix it with `PUT /api/v1/observations/:id`. A `PUT` replaces the whole observation, and a field you leave out (`description` and `criteria_type` included) is reset: `enabled` to false, `suspicion_step` to 0, the Work Definitions scope to all of them. So `GET` the observation first, send back the `data` object of the answer (not the wrapper around it), delete the `and` from `criteria`, keep every other field, and send the whole object back. Do this only if your `GET` shows `criteria_type` of `incident` with an `and`; if it shows no `and`, do not `PUT`. For a stock observation 4 the body is the one shown here (copy `applies_to_mo_ids` from the `GET` if yours is not empty):

    ```json
    {
      "name": "Likely Misconfigured",
      "description": "Single alarm type and destination with 2 or fewer nodes (likely false positive)",
      "category": "pattern",
      "criteria_type": "incident",
      "criteria": { "field": "node_count", "operator": "lte", "value": 2 },
      "suspicion_step": -0.25,
      "enabled": true,
      "applies_to_mo_ids": []
    }
    ```

    Where it is the work unit form, observation 4 records its match on the work unit and does not change the score either way. Do not edit it with the Guided form: the form would leave it matching nothing, as described above. A new install seeds the default organization's observation 4 without the `and`, with the description "Incident of 2 or fewer nodes (likely false positive)". Turning it on or off with the status switch is not affected.

## Search

The search box above the table matches an observation's name, description and category.

## Relationship to Other Observer Components

- **Work units** are the cases whose suspicion scores observations adjust
- **Work Definitions** describe known patterns; an observation can be limited to some of them

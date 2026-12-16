# Observations

Observations are rules that raise or lower a work unit's suspicion score. Each one names criteria that are tested against the nodes, the edges or the whole of a work unit during analysis, and a suspicion impact that is applied when the criteria match. WitFoo ships a set of observations, and you can add your own. In the UI the page is called **Work Observations**.

## Observation Properties

| Field | Description |
| --- | --- |
| **Name** | Brief name of the observation |
| **Description** | What the observation detects |
| **Category** | Pattern, Activity, Severity, Data, Threat or Attribution |
| **Applies To** | Nodes, Edges or Incidents (work units): what the criteria are tested against |
| **Criteria** | A field, an operator and a value. A node observation can also carry further conditions (`and`) that must all hold. The engine reads these operators: `gt`, `gte`, `lt`, `lte`, `eq`, `ne`, `contains`, `count_gt`, `count_gte`, `count_lt`, `count_lte`, `count_eq`, `not_empty` and `is_empty` (the symbols `>`, `>=`, `<`, `<=`, `=`, `==` and `!=` also work). Any other operator is never met |
| **Suspicion Impact** (`suspicion_step`) | A fraction from -1.0 to 1.0, for example -0.25 or 0.5. A negative figure lowers the suspicion score of a work unit when the observation matches, a positive figure raises it. Any figure outside that range is refused with `400` |
| **Work Definitions** | The Work Definitions the observation applies to, or all of them |
| **Enabled** | The on/off switch in the **Status** column |

## Creating and Editing Observations

1. Navigate to **Observer** > **Work Observations**.
2. Click **Create Observation**.
3. Use the **Guided form** or the **JSON editor**, then click **Create**. Enter the suspicion impact as a fraction (-1.0 to 1.0), not as a percentage. The form's own label and hint ("Suspicion Impact (%)" and "Percentage to adjust suspicion score (-100 to +100)") are wrong in 1.2.2: ignore them. Typing 25 is refused with `400`.

Each row has buttons to view an observation's details, edit it and delete it.

The guided form holds one condition. When you save an observation with the guided form, its `and` conditions are dropped.

!!! warning "Use the JSON editor for any operator except `contains`"
    The guided form's operator list (for example `equals`, `greater_than`, `in`, `exists`) holds names the engine does not read, and it sends the value as text, which the engine reads as 0 in a numeric comparison. An observation saved with the guided form therefore matches only with `contains`. For any other operator, use the JSON editor and write the operator names listed in the table above, with a number as a number. The form is not changed in 1.2.2.

    An edit saved from the JSON editor does not send the Work Definitions, so it clears the observation's Work Definitions scope and the observation applies to all of them. Set the scope again afterwards.

## How an Observation Matches

- The `and` conditions of a node observation are kept and evaluated, all of them. Only node observations evaluate `and`.
- A condition on bytes transferred is not met for a node that has no byte data. A recorded 0 still matches. Nothing records a node's byte count yet, so observations 10 to 16, which all test it, match no node.
- Observation 13 (No Data Transfer) used to match every node, so it lowered the suspicion score of every new work unit. It no longer matches, so some new work units score higher than they would have before. Work units that were analyzed before the upgrade keep the score they had; analyzing them again does not remove it.

!!! note "Observation 4 on an appliance installed before 1.2.2"
    The built-in observation 4 (Likely Misconfigured) keeps an `and` that nothing evaluates, so saving it through the JSON editor or the API is refused until you remove the `and`. Remove the `and` in the JSON editor (the guided form would leave the observation matching nothing, as described above), or replace the observation through the API or an MCP client with a body that has no `and`. A new install seeds it without the `and`, with the description "Incident of 2 or fewer nodes (likely false positive)". Turning it on or off with the status switch is not affected.

## Search

The search box above the table matches an observation's name, description and category.

## Relationship to Other Observer Components

- **Work units** are the cases whose suspicion scores observations adjust
- **Work Definitions** describe known patterns; an observation can be limited to some of them

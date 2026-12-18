# Observer

The Observer module tracks analyst work and captures institutional knowledge about security operations. It provides structured workflows for documenting investigations, defining threat patterns, and adjusting suspicion with observations.

## Components

### [Work Units](work-units.md)

Individual tasks or investigation steps performed by analysts. Work units track time spent, status, and outcomes for each piece of security work.

### [Work Collections](work-collections.md)

Groups of related work units organized into logical investigations. Work collections aggregate time and effort across multiple tasks.

### [MO Definitions](mo-definitions.md)

Modus operandi (MO) definitions describe known attack patterns and threat behaviors. Analysts create MO definitions to codify institutional knowledge about recurring threats.

### [Observations](observations.md)

Rules that are tested against nodes, edges or the whole work unit. A node observation that matches raises or lowers the suspicion of the node, and so of the work unit; a work unit observation records a match on the work unit and does not change its score. WitFoo ships a set of observations, and you can add your own.

## Workflow

```mermaid
graph TD
    I[Incident Detected] --> WC[Create Work Collection]
    WC --> WU1[Work Unit: Triage]
    WC --> WU2[Work Unit: Investigation]
    WC --> WU3[Work Unit: Remediation]
    WU2 --> O[Record Observations]
    WU2 --> MO[Match/Create MO Definition]
```

1. An incident triggers a new **work collection**
2. Analysts create **work units** for each investigation step
3. During analysis, **observations** record matches and adjust the suspicion of the matching nodes, and analysts match the work unit to known **MO definitions**
4. Work collection aggregates total effort for reporting

## Permissions

| Action | Required Permission |
| --- | --- |
| View observations | `observations:read` |
| Create or edit observations | `observations:write` |
| Delete observations | `observations:delete` |
| All observation actions | `observations:manage` |
| Work Definitions | `work_definitions:*` |
| Work collections | `collections:read` and `collections:write` |

# MCP Tools

WitFoo Analytics 1.2.2 serves 58 MCP tools: 35 read-only and 23 state-changing.

!!! warning "The `manage_*` tools are replaced in 1.2.1"
    The eight `manage_*` tools of 1.2.0 are replaced by single-purpose tools. Anything that calls an old name must change. See [Replaced in 1.2.1](#replaced-in-121).

## How tools are authorized

Every tool call runs as the connected user, with that user's live permissions. Two checks run:

1. **Admission**, on every request. The user must still be active, must hold `mcp:connect`, and the credential must still be valid.
2. **Authorization**, on each `tools/call`. The user must hold the permission the tool needs, as listed in the tables below.

`mcp:connect` is a gate, not a grant. A connected user reaches only the tools whose permissions they also hold. `mcp_info` and `get_system_health` need only `mcp:connect`.

Each tool needs one permission, set by the tool's name alone. No tool takes an argument that decides whether it reads or changes data, so a tool is either read-only or state-changing on every call.

!!! info "Apps that sign in with OAuth"
    An access token also carries a scope. The scope is a second limit, never a grant beyond the tables.

    - A read-only tool needs the scope `mcp:read`.
    - Every other tool needs `mcp:write`. A token without it is answered `403` with an `insufficient_scope` challenge.
    - Under `mcp:read` alone, the user's permissions are narrowed to the `:read` permissions they hold.

    See [App sign-in (OAuth 2.1)](oauth.md).

## Titles and annotations

Every tool carries a display title. The same text is in the tool's `title` field and in `annotations.title`, so every client shows the same name.

Each tool is also marked read-only or state-changing:

- A read-only tool sets `readOnlyHint: true`.
- A state-changing tool sets `destructiveHint: true`, so a client can ask before it runs, unless it only adds a new record and can change or remove nothing that exists. The seven additive tools set `destructiveHint: false`: `create_dashboard`, `create_responder_job`, `create_incident_note`, `create_playbook`, `create_task`, `create_work_collection` and `add_work_collection_members`.
- Every tool states `openWorldHint`. It is `true` for the five tools that can reach outside the appliance's own data or set off something that does: `search_directory`, `send_chat_message`, `execute_playbook`, `execute_responder_job` and `update_incident_status` (a status change runs the organization's notification rules, whose webhooks are sent, and on-status-change playbooks).

The 23 state-changing tools are `add_work_collection_members`, `assign_incident`, `create_dashboard`, `create_incident_note`, `create_observation`, `create_playbook`, `create_responder_job`, `create_task`, `create_work_collection`, `delete_observation`, `delete_playbook`, `delete_work_collection`, `execute_playbook`, `execute_responder_job`, `generate_report`, `remove_work_collection_members`, `send_chat_message`, `unassign_incident`, `update_business_settings`, `update_dashboard`, `update_incident_status`, `update_observation` and `update_task_status`.

## Tool reference

### Incidents

| Tool | Title | Read-only | Permission |
| --- | --- | --- | --- |
| `search_incidents` | Search Incidents | Yes | `work_units:read` |
| `get_incident_details` | Get Incident Details | Yes | `work_units:read` |

### Nodes

| Tool | Title | Read-only | Permission |
| --- | --- | --- | --- |
| `search_nodes` | Search Nodes | Yes | `graph:read` |

### Artifacts

| Tool | Title | Read-only | Permission |
| --- | --- | --- | --- |
| `search_artifacts` | Search Artifacts | Yes | `signals:read` |

### Dashboards

| Tool | Title | Read-only | Permission |
| --- | --- | --- | --- |
| `list_dashboards` | List Dashboards | Yes | `dashboards:read` |
| `create_dashboard` | Create Dashboard | No | `dashboards:write` |
| `update_dashboard` | Update Dashboard | No | `dashboards:write` |

### Responder

| Tool | Title | Read-only | Permission |
| --- | --- | --- | --- |
| `list_responder_jobs` | List Responder Jobs | Yes | `responders:read` |
| `get_responder_job` | Get Responder Job | Yes | `responders:read` |
| `create_responder_job` | Create Responder Job | No | `responders:write` |
| `execute_responder_job` | Execute Responder Job | No | `responders:manage` |

### Audit

| Tool | Title | Read-only | Permission |
| --- | --- | --- | --- |
| `search_audit_findings` | Search Audit Findings | Yes | `auditor:read` |
| `get_audit_compliance` | Get Audit Compliance | Yes | `auditor:read` |
| `get_audit_remediation` | Get Audit Remediation | Yes | `auditor:read` |

### Directory

| Tool | Title | Read-only | Permission |
| --- | --- | --- | --- |
| `search_directory` | Search Directory | Yes | `cybergrid:publications:read` |

### Chat

| Tool | Title | Read-only | Permission |
| --- | --- | --- | --- |
| `search_chat_rooms` | Search Chat Rooms | Yes | `chat:read` |
| `search_chat_messages` | Search Chat Messages | Yes | `chat:read` |
| `send_chat_message` | Send Chat Message | No | `chat:write` |

### Reports

| Tool | Title | Read-only | Permission |
| --- | --- | --- | --- |
| `get_executive_summary` | Get Executive Summary | Yes | `reports:read` |
| `get_compliance_status` | Get Compliance Status | Yes | `reports:read` |
| `get_cost_savings` | Get Cost Savings | Yes | `reports:read` |
| `get_tool_effectiveness` | Get Tool Effectiveness | Yes | `reports:read` |
| `generate_report` | Generate Report | No | `reports:generate` |

### Infrastructure

| Tool | Title | Read-only | Permission |
| --- | --- | --- | --- |
| `mcp_info` | MCP Info | Yes | None (`mcp:connect` only) |

### Incident lifecycle

| Tool | Title | Read-only | Permission |
| --- | --- | --- | --- |
| `list_incident_notes` | List Incident Notes | Yes | `work_units:read` |
| `create_incident_note` | Create Incident Note | No | `work_units:write` |
| `list_incident_assignments` | List Incident Assignments | Yes | `work_units:read` |
| `assign_incident` | Assign Incident | No | `work_units:write` |
| `unassign_incident` | Unassign Incident | No | `work_units:write` |
| `search_observations` | Search Observations | Yes | `observations:read` |
| `get_incident_linked` | Get Linked Incidents | Yes | `work_units:read` |
| `get_incident_suspicion_details` | Get Incident Suspicion Details | Yes | `work_units:read` |
| `get_incident_audit_log` | Get Incident Audit Log | Yes | `work_units:read` |
| `get_incident_facets` | Get Incident Facets | Yes | `work_units:read` |
| `get_incident_observation_matches` | Get Incident Observation Matches | Yes | `work_units:read` |
| `update_incident_status` | Update Incident Status | No | `work_units:write` |

### Workflow and automation

| Tool | Title | Read-only | Permission |
| --- | --- | --- | --- |
| `list_playbooks` | List Playbooks | Yes | `playbooks:read` |
| `get_playbook` | Get Playbook | Yes | `playbooks:read` |
| `create_playbook` | Create Playbook | No | `playbooks:write` |
| `delete_playbook` | Delete Playbook | No | `playbooks:delete` |
| `execute_playbook` | Execute Playbook | No | `playbooks:manage` |
| `get_playbook_executions` | Get Playbook Executions | Yes | `playbooks:read` |
| `list_tasks` | List Tasks | Yes | `work_units:read` |
| `create_task` | Create Task | No | `work_units:write` |
| `update_task_status` | Update Task Status | No | `work_units:write` |
| `list_work_collections` | List Work Collections | Yes | `collections:read` |
| `create_work_collection` | Create Work Collection | No | `collections:write` |
| `delete_work_collection` | Delete Work Collection | No | `collections:write` |
| `add_work_collection_members` | Add Work Collection Members | No | `collections:write` |
| `remove_work_collection_members` | Remove Work Collection Members | No | `collections:write` |
| `search_users` | Search Users | Yes | `users:read` |
| `get_business_settings` | Get Business Settings | Yes | `settings:read` |
| `update_business_settings` | Update Business Settings | No | `settings:manage` |
| `get_system_health` | Get System Health | Yes | None (`mcp:connect` only) |

### Detection management

| Tool | Title | Read-only | Permission |
| --- | --- | --- | --- |
| `create_observation` | Create Observation | No | `observations:write` |
| `update_observation` | Update Observation | No | `observations:write` |
| `delete_observation` | Delete Observation | No | `observations:delete` |

### Collection details

| Tool | Title | Read-only | Permission |
| --- | --- | --- | --- |
| `get_work_collection_details` | Get Work Collection Details | Yes | `collections:read` |

`get_work_collection_details` returns a collection and the ids of its members.

## Replaced in 1.2.1

In 1.2.0, eight `manage_*` tools carried reads and changes behind an `action` argument. In 1.2.1 they are replaced by single-purpose tools. Each new tool needs the permission its action needed before.

| 1.2.0 tool | Replaced by |
| --- | --- |
| `manage_incident_notes` | `list_incident_notes`, `create_incident_note` |
| `manage_incident_assignments` | `list_incident_assignments`, `assign_incident`, `unassign_incident` |
| `manage_observations` | `create_observation`, `update_observation`, `delete_observation` |
| `manage_playbooks` | `list_playbooks`, `get_playbook`, `create_playbook`, `delete_playbook` |
| `manage_tasks` | `list_tasks`, `create_task`, `update_task_status` |
| `manage_work_collections` | `list_work_collections`, `get_work_collection_details`, `create_work_collection`, `delete_work_collection` |
| `manage_collection_members` | `get_work_collection_details`, `add_work_collection_members`, `remove_work_collection_members` |
| `manage_business_settings` | `get_business_settings`, `update_business_settings` |

- **Old names.** The old names are no longer listed. Until 1.3.0, a call to an old name does nothing and returns a JSON-RPC error that names its replacements, for example "manage_tasks was replaced in WitFoo 1.2.1 by list_tasks, create_task and update_task_status; call one of those". See [MCP Errors](errors.md#errors-inside-a-session).
- **What to change.** An AI assistant picks up the new names the next time it lists the tools: start a new conversation or reconnect. A script or automation that names an old tool must be updated. A call to a new tool that still sends an `action` argument is refused.
- **What keeps working.** MCP keys and app connections made on 1.2.0 keep working. The in-app AI assistant is not affected.

!!! note "Apps approved with read-only access"
    In 1.2.0, every action of the `manage_*` tools, reads included, needed the `mcp:write` scope on an access token. The new read-only tools need only `mcp:read`, so an app connected with read-only access can now list notes, assignments, tasks, playbooks and work collections, and read business settings.

## Removed tools

These seven tools were listed by earlier releases but always failed. They are removed in 1.2.0:

- `search_attachment_metadata`
- `get_framework_controls`
- `create_search_job`
- `list_search_jobs`
- `search_lead_rules`
- `search_leads`
- `manage_lead_rules`

## Behaviour notes

### Incidents

- `search_incidents` and `get_incident_details` return results.
- `search_incidents` returns up to `limit` incidents (default 50, at most 100), newest first. `limit` plus `offset` may not exceed 10,000. Use a result's `next_offset` to continue.
- A search result carries no node or edge count. The detail's `node_count` and `edge_count` are the numbers of node ids and edge ids the incident carries.
- To read who is assigned, call `list_incident_assignments`.

### Optional arguments

Optional arguments are optional. `search_nodes` does not require `limit`, `search_incidents` does not require `limit` or `offset`, and `search_artifacts` does not require `only_alarms`, `limit` or `offset`.

Time arguments are RFC 3339 timestamps. The `node_type` filter of `search_nodes` includes `file`. `execute_responder_job` takes a `trigger_type` of `manual`, `playbook` or `mcp`.

### search_artifacts

`search_artifacts` reads one page and does not count every match. Its answer says what that page can claim:

| Field | Meaning |
| --- | --- |
| `total` | The number of artifacts in this answer, not a count of every match. When `capped` is true it is a floor. |
| `capped` | `true` when the answer filled `limit`, so more artifacts may match. |
| `next_offset` | Present only when `capped` is true. Pass it as `offset` to continue. |
| `incomplete` | `true` when matches may be missing from this answer, whatever its size. `capped: false` means complete only when `incomplete` is false too. |
| `incomplete_reason` | Present only when `incomplete` is true. `partial`: part of the read failed for a moment, and a re-run may find more. `rows`: the read stopped at its row bound, so narrow the time range or add a filter. `time`: a read time budget ran out. |

- `limit` plus `offset` may not exceed 10,000. A deeper request is refused with a tool error.
- The time window may not be wider than the organization's search window, the same limit Signal Search uses. A wider window is refused before anything is read.
- Each missing time bound is filled on its own: the start defaults to 24 hours before now, and the end defaults to now. So a lone `time_start` 30 days back is a 30-day window and can be refused. A call with neither bound reads the last 24 hours.

### search_nodes

- `ip` and `hostname` are exact lookups. They find a host by any IP address or hostname it has, not only the one it was first seen with.
- A lookup returns at most one node. With neither `ip` nor `hostname`, `node_type` filters a scan.
- `capped` is always present. It is `true` when a scan filled `limit` (default 50, at most 1,000), so more nodes may match. An `ip` or `hostname` lookup is never capped.
- A lookup that cannot be completed is an error ("the node lookup could not be completed; this does not mean no such node exists"), never an empty list.

### get_audit_remediation

`get_audit_remediation` returns the check's `resource_type` when it is called with a `check_id`, as it does when it is called with a `finding_id`.

### Report tools

- `get_executive_summary`, `get_compliance_status`, `get_cost_savings` and `get_tool_effectiveness` read the latest stored snapshot.
- A snapshot that is empty or cannot be read is an error that names the report date, never a report of zeros.
- Each answer carries the snapshot's `confidence` flag. `low_confidence_inputs_not_ready` means the figures may be understated.
- `get_executive_summary` takes no inputs. It refuses `start_date` and `end_date`.

In 1.2.1 the descriptions of three report tools changed, and the values they return did not.

- `get_compliance_status` describes `overall_score` as the WitFoo Readiness Score (WRS), which is not a compliance percentage.
- `get_executive_summary` names the WitFoo Readiness Score, returned in `workforce_readiness`.
- `get_tool_effectiveness` says that nefarious and noise counts are returned only when the snapshot carries them. The current report does not set them.

In 1.2.2 the compliance figures of two report tools changed:

- `get_compliance_status` returns, for each framework, `compliance_percent`, `required_controls`, `met_controls` and `evaluated`. `required_controls` counts the scored controls (controls that need a human check and N/A controls are left out). `met_controls` counts the controls whose coverage is above 75%, the same rule as **Controls met** on the Compliance page. `compliance_percent` is the mean coverage of the scored controls.
- A framework that nothing could be measured for has `evaluated` set to `false` and `required_controls` set to 0, and its `compliance_percent` is `null`, not 0. It has no score and has not failed. A measured 0% stays `0` with `evaluated` true. HIPAA and MITRE ATT&CK read a measured 0 on an appliance with managed nodes and `null` on one with none. A client that reads `compliance_percent` as a number must accept `null`, and must not average it as 0.
- `get_compliance_status` and `get_executive_summary` also return `wrs_evaluated`. It is `false` when the framework behind the WitFoo Readiness Score (the primary framework) had nothing evaluated, so the score's compliance part counted as 0 because nothing was measured. The score itself is unchanged. It is `true` on a snapshot stored before the field existed.
- A snapshot stored before 1.2.2 keeps its earlier `met_controls` until the next compliance snapshot is written (24 hours by default).

### generate_report

`generate_report` regenerates the report snapshots for the caller's organization and answers when the pass has finished. It holds the call open for up to five minutes.

!!! warning "HTTP requests close at 120 seconds"
    The reverse proxy in front of HTTP `/mcp` closes a request at 120 seconds. Over HTTP `/mcp`, a pass that takes longer ends in a transport error instead of the tool's answer. A pass that fails is an error result.

### execute_playbook, execute_responder_job and update_incident_status

These three tools are marked open world. Here is what each does.

- `execute_playbook` runs a playbook's steps. A task step creates a task. The webhook and notify steps only write a log line: nothing is sent. The responder, enrich and sub-playbook steps are skipped. An AI analysis step sends the work unit to the organization's AI provider.
- `execute_responder_job` queues a responder job that a user wrote. No appliance runs the responder engine, so the call answers `pending` and the execution is then marked failed.
- `update_incident_status` changes the work unit's status and fires the organization's notification rules, which send real webhooks, and any playbooks set to run on a status change (whose AI analysis step sends the work unit to the AI provider).

### update_observation

`update_observation` reads the observation, changes the fields you give and writes it back whole, so a field you leave out keeps its value, including an `and` in the criteria. Only a node observation can carry an `and` (the answer is `400`: `criteria.and is evaluated only for node observations: set criteria_type to node, or remove it`). Observation 4 (Likely Misconfigured) has two forms, depending on how the organization was created: the node form (`tags contains misconfigured`, no `and`, nothing to change) and the work unit form (`criteria_type` incident). On an appliance installed before 1.2.2 the work unit form, the default organization's, still carries an `and`, so any change to it is refused until you give `criteria` in the call: the tool replaces the whole `criteria` object, so the `and` is not written back. Do not set its `criteria_type` to `node` instead: it would stay enabled and match no node. Enabling and disabling an observation with `PATCH /v1/observations/:id/enabled` or the toggle in the UI is not affected, but `update_observation` has no separate path for `enabled`: a change to observation 4 through this tool, `enabled` included, is refused until you give `criteria` without the `and`. A new install seeds the default organization's observation 4 without the `and`. The tool cannot send an `and`, so a call that gives `criteria` drops the `and` of any observation: do not pass `criteria` to `update_observation` for an observation that carries one (observation 13, No Data Transfer, does; it would lose its asset-node test). Change such an observation with `PUT /api/v1/observations/:id`. A `PUT` replaces the whole observation, so read it with `GET /api/v1/observations/:id` first (an MCP search result shows neither the `and` nor the Work Definitions scope) and send every field back, taking the `data` object of the answer as the base (`name`, `description`, `category`, `criteria_type`, the whole `criteria` including its `and`, `suspicion_step`, `enabled` and `applies_to_mo_ids`); a field you leave out, `description` and `criteria_type` included, is reset (`enabled` to false, `suspicion_step` to 0, the Work Definitions scope to all of them). Observation 4 is the exception: its fix is a call that gives `criteria` without the `and`.

### Dashboards and attribution

Dashboard tools work for holders of the `dashboards:*` permissions. Tools that record who acted record the connected user.

## In-app AI assistant

The in-app AI assistant uses the same tool handlers through a bridge. It does not connect over `/ws/chat`. It offers five read-only tools:

| Tool | Permission |
| --- | --- |
| `search_nodes` | `graph:read` |
| `search_artifacts` | `signals:read` |
| `search_observations` | `observations:read` |
| `get_audit_remediation` | `auditor:read` |
| `search_directory` | `cybergrid:publications:read` |

- Each tool call is authorized with the caller's own permissions, by the same rule as an MCP `tools/call`.
- The permissions come from the caller's signed-in session. A permission removed from a role stops working for the assistant when the caller's session token is next replaced.
- A `limit` larger than 200 is run at 200.
- `search_artifacts` is held to the organization's search window.

In an AI analysis of a work unit, `search_artifacts` answers "artifact search is not available on this service". `search_nodes` works there as usual.

See [Chat Interface](../chat.md).

## Errors

For the responses a client can receive at connection and on each request, see [MCP Errors](errors.md).

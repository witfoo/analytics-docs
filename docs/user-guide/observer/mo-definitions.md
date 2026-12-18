# MO Definitions

Modus operandi (MO) definitions capture known attack patterns, threat behaviors, and adversary techniques. They serve as institutional knowledge that helps analysts recognize recurring threats and respond consistently.

In the UI they are called **Work Definitions**, under **Observer** > **Work Definitions**.

## MO Properties

| Field | Description |
| --- | --- |
| **Name** | Pattern identifier |
| **Description** | Detailed description of the attack pattern or behavior |
| **Category** | Classification (malware, phishing, lateral movement, etc.) |
| **Indicators** | Observable indicators associated with this MO |
| **TTPs** | Tactics, techniques, and procedures |
| **Severity** | Typical severity when this MO is observed |
| **Response playbook** | Recommended response steps |
| **Created by** | Analyst who defined the MO |

## Creating MO Definitions

1. Navigate to **Observer** > **MO Definitions**
2. Click **Create MO Definition**
3. Fill in the name, description, and category
4. Add indicators and TTPs
5. Document the recommended response
6. Click **Save**

## Using MO Definitions

During incident investigation, analysts can:

- **Match incidents to MOs** — Link an incident to a known MO definition
- **Create new MOs** — Document newly observed patterns for future reference
- **Search by indicators** — Find MOs matching observed indicators in current data

## Categories

| Category | Examples |
| --- | --- |
| **Malware** | Ransomware, trojan, worm, rootkit |
| **Phishing** | Spear phishing, credential harvesting, BEC |
| **Lateral Movement** | Pass-the-hash, RDP abuse, SMB pivoting |
| **Exfiltration** | DNS tunneling, cloud storage abuse, encrypted channels |
| **Persistence** | Scheduled tasks, registry modification, backdoor accounts |

## Definitions Shipped Turned Off

Eight Work Definitions ship turned off:

- Degraded Service/Hardware
- AI Agent Activity
- Web Reconnaissance
- ATT&CK: Full Kill Chain
- ATT&CK: Ransomware Chain
- ATT&CK: Credential Theft Chain
- ATT&CK: Data Exfiltration Chain
- ATT&CK: Insider Threat Chain

While one of them is off, its detections still raise alarms but create no work unit. With Degraded Service/Hardware off, the built-in playbook that runs on a new Degraded Service/Hardware work unit does not run either.

On upgrade to 1.2.1, all eight are turned off in every organization at the first start, including Degraded Service/Hardware and Web Reconnaissance, which were on by default in 1.2.0, and any that was turned on with the switch under 1.2.0. The ATT&CK chain definitions could not yet create work units, so for them nothing you see changes.

To turn one back on, open **Observer** > **Work Definitions** and switch it on in the **Status** column. From 1.2.1 your on/off choice is kept across restarts and upgrades.

## Your Own Definitions Are Kept

A Work Definition an administrator creates or edits is recorded as that administrator's, and it is kept across restarts and upgrades. The start-up step that turns off the eight definitions above does not touch an organization's own definitions. Custom definitions created before 1.2.1 are recognized by their name and kept as they are, except as described below.

!!! warning "Known limitations"
    - **Licensed appliances, primary organization.** In the primary organization of a licensed appliance, an edit to a Work Definition WitFoo ships, including its on/off choice, is replaced by WitFoo's detection content each time the appliance starts and fetches that content. The eight definitions that ship turned off are the exception.
    - **Custom definitions numbered 20 to 24.** In the primary organization of a licensed appliance, a custom Work Definition created before 1.2.1 that holds number 20 to 24, and that no administrator has changed under 1.2.1, is replaced by the definition WitFoo ships at that number, turned off, each time the appliance starts and fetches WitFoo's content.
    - **Later updates.** Once an administrator has turned one of the eight definitions on or off, later updates to it from WitFoo's detection content no longer reach that appliance.
    - **Pre-release appliances.** On an appliance that ran a 1.2.1 pre-release (beta), a custom Work Definition turned off after a start of that pre-release must be turned back on once in **Work Definitions**. It then stays on.

## Relationship to Observations

MO definitions describe a pattern, while [observations](observations.md) are rules that raise or lower a work unit's suspicion score when their criteria match. An observation can be limited to the Work Definitions it applies to. An investigation typically involves linking an incident to an MO definition and checking which observations matched.

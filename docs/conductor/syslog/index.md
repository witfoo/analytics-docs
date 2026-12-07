---
tags:
  - conductor
  - integration
  - syslog
---

# Syslog Sources

Some security platforms push their events to WitFoo Conductor as syslog
instead of being polled through an API. They send to the Conductor
[Signal Server](../signal-server.md), which listens for syslog on port 6514
and on TCP and UDP 514. Port 6514 uses TLS when TLS is enabled on the Conductor
node (the configuration wizard's default); plain TCP otherwise (see
[Log Server Configuration](../ui/log-servers.md)).

This is different from the [pull-based API integrations](../integrations/index.md),
where the Signal Client polls a vendor API. With a syslog source, the platform
connects to Conductor and pushes events as they happen.

```mermaid
flowchart LR
    A["OT security platform<br/>(Nozomi Networks, Dragos)"] -->|"CEF over syslog · TLS 6514, TCP/UDP 514"| B["Conductor<br/>Signal Server"]
    B -->|"artifacts.raw"| C["NATS JetStream"]
    C --> D["Signal Parser → WitFoo Analytics"]
```

## Guides

| Source | Format | Guide |
|---|---|---|
| Nozomi Networks (Guardian, CMC) | CEF over syslog | [Set up →](nozomi-networks.md) |
| Dragos Platform | CEF over syslog | [Set up →](dragos.md) |

!!! tip "Prefer TLS on port 6514"
    Send syslog over TLS on port 6514 wherever the platform supports it. Use
    port 514 only for sources that cannot send TLS, and allow port 514 at a
    network firewall in front of the node, or your cloud security group, only
    from those sources. Prefer TCP 514 to UDP 514: UDP syslog can drop messages
    under load because it has no delivery guarantee.

---

*See also: [Signal Server](../signal-server.md) ·
[Log Server Configuration](../ui/log-servers.md) ·
[Parser Catalog](../parsers-catalog.md) ·
[Common Troubleshooting](../integrations/common-troubleshooting.md)*

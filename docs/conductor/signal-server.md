# Signal Server (Push Ingestion)

Signal Server handles push-based log ingestion from network sources. It listens on multiple protocols and ports, buffering incoming data before publishing to the NATS `artifacts.raw` stream for downstream processing.

## Listeners

| Protocol | Port | Description |
|----------|------|-------------|
| Syslog UDP | 514 | Standard syslog over UDP (RFC3164/RFC5424) |
| Syslog TCP | 514 | Standard syslog over TCP |
| Beats/Logstash | 5044–5045 | Elastic Beats and Logstash Lumberjack protocol. 5044 uses TLS when TLS is enabled on the Conductor node; 5045 never uses TLS |
| Secure Syslog TLS | 6514 | Syslog over TLS when TLS is enabled on the Conductor node (the configuration wizard's default); plain TCP otherwise |
| TCP | 7514 | Syslog with RFC 6587 octet counting: each message is sent as its length in bytes, a space, then the message, with nothing between messages. Uses TLS when TLS is enabled on the node, as 6514 does. |

Each listener runs as an independent connector following the **Source → Flow → Sink** pattern:

1. **Source** — Network listener accepting connections on the configured port
2. **Buffer** — Internal event buffer (5000 event capacity) for backpressure management
3. **Flow** — Transforms raw network data into `ArtifactRaw` format
4. **Sink** — Publishes to NATS JetStream on the `artifacts.raw` subject

## Configuration

Signal Server is configured via the NATS KV `SERVERS` bucket. Each listener can be independently enabled or disabled through the [Conductor UI Log Server page](ui/log-servers.md).

### Masquerading

Signal Server supports protocol masquerading, which allows a listener to accept data in one format and tag it as another. This is useful when network devices send non-standard syslog formats or when protocol conversion is needed at the ingestion point.

## Performance

- **TCP timeout**: 60 seconds (industry standard for log collectors)
- **Lumberjack protocol**: Payload validation with 10 MB compressed limit and 4096 events per window
- **Non-blocking sends**: All framers use non-blocking channel sends to prevent connection hangs
- **Buffer capacity**: 5000 events per listener with backpressure management

## Choosing a Syslog Port

!!! tip "Send syslog over TLS on port 6514"
    When you configure network devices to send syslog to Conductor, use **Secure Syslog TLS (port 6514)** wherever the device supports it. TLS encrypts the messages in transit, and TCP gives reliable delivery.

    Use port 514 only for sources that cannot send syslog over TLS. Prefer TCP 514 to UDP 514: UDP may drop messages under high load because it provides no delivery guarantee.

Port 6514 uses TLS only when TLS is enabled on the Conductor node. In the configuration wizard, TLS is enabled when you choose `https` for the web UI, which is the default. A node whose configuration has no TLS setting at all (no `disable_tls` value in `/witfoo/configs/node.json` on a WFA appliance) runs with TLS off. With TLS off, port 6514 accepts plain TCP. The listener accepts TLS 1.2 or later and does not ask the source for a client certificate. If the source checks the server certificate, it must trust the certificate authority that issued the Conductor node's certificate.

Syslog on port 514, over TCP or UDP, is not encrypted or authenticated. To limit your exposure on port 514:

- Allow port 514 at a network firewall in front of the node, or your cloud security group, only from the networks and hosts that send to it. That firewall or security group is what closes the port: the Conductor node still publishes port 514 on the host even when its listeners are switched off. The node's own host firewall does not close it: the WitFoo Agent opens port 514 there each time it starts, and host firewall rules do not filter ports that Docker publishes.
- Both port 514 listeners are on by default. If no source needs port 514, switch off **UDP/514 (Syslog)** and **TCP/514 (Syslog)** in the Conductor UI under **Conductor Admin > Settings > Log Servers**, and block port 514 at a network firewall in front of the node, or your cloud security group. See [Log Server Configuration](ui/log-servers.md).

!!! warning "Keep at least one log server on"
    If every log server is switched off, the signal server switches the syslog and Beats listeners, including both port 514 listeners, back on by itself. This happens the next time it starts, and also while it runs, whenever it reconnects to its configuration store. To keep the port 514 listeners off, leave at least one other listener, such as **TCP/6514 (Syslog over TLS)**, switched on.

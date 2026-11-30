# WitFoo Console

The WitFoo Console is the centralized management interface for multi-appliance WitFoo deployments. It provides fleet-wide visibility, appliance registration, and configuration management.

## Overview

| Component | Technology |
|-----------|-----------|
| Frontend | SvelteKit with Carbon Design System |
| Backend | Go with Echo framework |
| Database | SQLite (embedded) |
| Real-time | WebSocket |

## Key Features

### Appliance Management

- Register and monitor Conductor and Analytics appliances
- View real-time health status across the fleet
- Approve or reject appliance registration requests

### User Management

- Local and LDAP authentication
- Role-based access control (Administrator, Analyst, Viewer)
- Session-based security with encrypted cookies

### Disconnected Network Support

- Self-hosted IBM Plex fonts for air-gapped deployments
- No external CDN dependencies
- All static assets bundled locally

## Access

The Console runs on the designated Console node and is accessed via HTTPS:

```text
https://<console-hostname>/
```

## Deployment

The Console is deployed as a Docker container managed by WFA:

```text
ghcr.io/witfoo-dev/console-ui:main
```

For deployment configuration, see the [WFA Integration](../conductor/wfa-integration.md) guide.

!!! warning "Behind a load balancer"
    If the Console sits behind a load balancer, name the load balancer in the
    `trusted_proxies` list of the Console node's `/witfoo/configs/node.json`
    **before** upgrading to 1.2.1, then run `wfa restart`. The Console rate-limits
    node self-registration and the deployment-config fetch per client address.
    Until the load balancer is listed, every node registering through it shares
    one request budget for those two requests, so nodes can be delayed
    registering. A Console that follows a moving branch tag takes the new image
    automatically when it is published, so make this change first.

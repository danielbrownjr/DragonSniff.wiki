# DragonSniff

**DragonSniff is local, read-only observability tooling for Dragon-family devices.** It records exact API and event-stream evidence without becoming part of a device's control or safety boundary.

> The dragon remains responsible for being a dragon.

## Start here

- [Install and run DragonSniff](https://github.com/danielbrownjr/DragonSniff#install-and-run)
- [Project README](https://github.com/danielbrownjr/DragonSniff)
- [Server and container status](https://github.com/danielbrownjr/DragonSniff/blob/main/docs/server-docker-roadmap.md)
- [Trusted-LAN Portainer deployment](https://github.com/danielbrownjr/DragonSniff/blob/main/docs/portainer.md)
- [Hardware validation evidence](https://github.com/danielbrownjr/DragonSniff/blob/main/docs/hardware-validation.md)

## User interface

The Dragon-family interface separates each kind of work:

| Surface | Purpose |
|---|---|
| **Dashboard** | Connect to an authorized Dragon device and see the current session |
| **Thermal Capture** | Run bounded passive temperature, PID-output, and health sampling |
| **Churn Stress** | Exercise sequential SSE connect/observe/disconnect lifecycles |
| **History** | Review persistent sessions and download their retained evidence |
| **Evidence** | Inspect raw and parsed endpoint, event, and run records |
| **Laboratory** | Address-only display options at `/lab`; deliberately absent from navigation |

The laboratory is hidden for discoverability, not security. It adds no device mutation or control capability.

## Operating modes

DragonSniff permits only one active operating mode at a time:

1. **Normal observation** — fixed read-only JSON endpoints plus one SSE stream.
2. **Bounded churn** — sequential SSE lifecycle exercise with health and cleanup evidence.
3. **Passive thermal capture** — scheduled state and health sampling for a finite duration.

Every mode uses fixed API paths, bounded inputs, serialized local application actions, and a two-connection device budget.

## Evidence model

Raw payloads are first-class evidence. Parsed views never replace or discard the exact response text. JSONL exports preserve lifecycle records in arrival order, including:

- request and response identity
- timestamps and elapsed time
- HTTP status and raw body
- parsed JSON when valid
- SSE events, comments, disconnects, and failures
- boot-ID observations
- optional heap, Wi-Fi, and SSE-client diagnostics
- cancellation, settlement, and cleanup outcomes

Missing optional fields remain missing. DragonSniff does not invent values, diagnose a reboot from a boot-ID change alone, or convert product-specific behavior into a universal Dragon contract.

## Safety and network boundary

- The service binds to loopback by default.
- A trusted-LAN deployment must explicitly name each accepted browser authority.
- The browser communicates with the local DragonSniff service, not directly with the device.
- Device access is limited to fixed read-only endpoints.
- DragonSniff is not a generic proxy.
- It does not issue heater, fan, motion, configuration, token, OTA, restart, or reset commands.
- Host/Origin validation is a backstop, not authentication. Never expose the service to the public internet or an untrusted network.
- It is intended only for devices and trusted development networks you are authorized to inspect.

## Current deployment status

DragonSniff supports both loopback-only local operation and a direct trusted-LAN Portainer deployment using exact configured browser authorities. The direct topology has passed a real NAS smoke test, and the former Caddy header-rewrite workaround has been retired. Persistent evidence survives browser closure and container replacement. Startup records unfinished runs as interrupted without resuming device work.

The Dashboard reports **No current evidence** until the authoritative current recorder contains records; prior persistent sessions remain available through History. A browser tab can briefly report a fetch failure while its container is intentionally stopped, then recover after the service returns.

The public GHCR image is currently Linux/amd64 and is published as `latest` plus immutable full-SHA tags. Direct LAN HTTP works, but HTTPS deployment and the Brave JSONL-download warning remain open work; trusted-host configuration is not authentication.

## Canonical technical documentation

The repository remains authoritative for versioned technical detail:

- [Bounded SSE churn runner](https://github.com/danielbrownjr/DragonSniff/blob/main/docs/churn-runner.md)
- [Passive thermal capture](https://github.com/danielbrownjr/DragonSniff/blob/main/docs/thermal-capture.md)
- [Hardware validation](https://github.com/danielbrownjr/DragonSniff/blob/main/docs/hardware-validation.md)
- [Dragon API findings](https://github.com/danielbrownjr/DragonSniff/blob/main/docs/dragon-api-findings.md)

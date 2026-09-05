# DragonSniff

**DragonSniff is local, read-only observability tooling for Dragon-family devices.** It records exact API and event-stream evidence without becoming part of a device's control or safety boundary.

> The dragon remains responsible for being a dragon.

## Start here

- [Install and run DragonSniff](https://github.com/danielbrownjr/DragonSniff#run-it)
- [Project README](https://github.com/danielbrownjr/DragonSniff)
- [Open issues and roadmap](https://github.com/danielbrownjr/DragonSniff/issues)
- [Hardware validation evidence](https://github.com/danielbrownjr/DragonSniff/blob/main/docs/hardware-validation.md)

## User interface

The Dragon-family interface separates each kind of work:

| Surface | Purpose |
|---|---|
| **Dashboard** | Connect to an authorized Dragon device and see the current session |
| **Thermal Capture** | Run bounded passive temperature, PID-output, and health sampling |
| **Churn Stress** | Exercise sequential SSE connect/observe/disconnect lifecycles |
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
- The browser communicates with the local DragonSniff service, not directly with the device.
- Device access is limited to fixed read-only endpoints.
- DragonSniff is not a generic proxy.
- It does not issue heater, fan, motion, configuration, token, OTA, restart, or reset commands.
- It is intended only for devices and development networks you are authorized to inspect.

## Roadmap

- [Dragon-family interface draft PR #6](https://github.com/danielbrownjr/DragonSniff/pull/6)
- [Persistent Docker daemon mode #7](https://github.com/danielbrownjr/DragonSniff/issues/7)

The initial Docker design remains host-local, persists evidence incrementally, survives browser closure, and records interrupted runs truthfully. LAN-wide access stays out of scope until there is an intentional authentication and remote-access design.

## Canonical technical documentation

The repository remains authoritative for versioned technical detail:

- [Bounded SSE churn runner](https://github.com/danielbrownjr/DragonSniff/blob/main/docs/churn-runner.md)
- [Passive thermal capture](https://github.com/danielbrownjr/DragonSniff/blob/feature/passive-thermal-capture/docs/thermal-capture.md)
- [Hardware validation](https://github.com/danielbrownjr/DragonSniff/blob/main/docs/hardware-validation.md)

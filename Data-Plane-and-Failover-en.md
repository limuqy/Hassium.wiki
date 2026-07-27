# Data Plane and Control Failover

---

> **简体中文**: [Data-Plane-and-Failover](Data-Plane-and-Failover) · English

Advanced networking: UDP/KCP data plane + TCP control failover. The default configuration is for local development only; configure reachable endpoints and run the six smoke markers before public deployment.

> ⚠️ This feature requires correct public UDP firewall, NAT, and TCP reconnect-candidate configuration. Nginx `stream` can proxy only the TCP master; UDP traffic always remains direct between client and server.
---

## Topology

| Plane | Purpose | Protocol |
| --- | --- | --- |
| **Control plane (Master TCP)** | Vanilla Minecraft login + Play Connection | TCP |
| **Data plane (UDP/KCP)** | Chunk bulk and data-plane fan-out | UDP/KCP (independent sessions with KCP `ReliableDatagramSession`) |

- The control-plane endpoint list is delivered via S2C handshake tail (host:port + priority)
- The client mixes bootstrap + advertised endpoints, sorted by priority descending, up to 4 candidates (`ControlEndpointManager.MAX_CANDIDATES`)
- Each `(host, port)` UDP endpoint binds an independent KCP `ReliableDatagramSession`
- The client issues a separate BindRequest per advertised endpoint with an HKDF-derived AES-GCM key

---

## Triggers

### Hard disconnect

The Master TCP `channelInactive` → `ControlReconnectOrchestrator.onPrimaryDisconnected` immediately launches the next candidate; the client enters a 60-second recovery window.

### Master stalled + UDP healthy

The server detects a control stall (default 6 seconds). During the stall, `DataPlaneUdpServer.recordControlActivity` advances; if the UDP session is healthy (matching epoch) the server issues a `FailoverPermit` (`expiryMs` default 30 seconds). The client only connects via `attemptConnectOnlyIfPermitValid`.

---

## Recovery retention

When `ClientRecoveryState.shouldSuppressFinalization()` is true, `ClientLifecycleHelper.finalizeDisconnectIfTerminal` short-circuits `finalizeDisconnect`, preserving:

- Disk cache
- `CacheSaveQueue`
- `HassiumTaskExecutor`
- Dirty flags

When the next candidate session starts, the cache is ready to use and the hit ratio does **not drop**.

`ClientPlayConnectionEvents.DISCONNECT` calls `DataPlaneClientLifecycle.stopUdp(/*keepLease*/ true)`, so the UDP bundle is not released immediately.

---

## Candidate exhaustion

`ControlReconnectOrchestrator.performTerminalFinalization` calls `ClientLifecycleHelper.finalizeDisconnectIfTerminal`; the singleton `ClientRecoveryState.consumeTerminalCleanup` guarantees exactly-once disk-resource cleanup.

---

## Weighted routing

The data plane supports multiple UDP endpoints sharing chunk bulk traffic by `weight` (weighted round-robin):

- One `ReliableDatagramSession` per endpoint
- WRR over `weight`
- `share` / `exclusive` routing modes
- UDP health feeds into weight adjustment (degraded demotion)

---

## Config keys

| Key | Default | Notes |
| --- | --- | --- |
| `network.dataPlane.enabled` | `true` | Master switch for data plane and control recovery; off means no UDP listener, endpoint advertisement, or failover handling |
| `network.dataPlane.controlStallMs` | `6000` | Master-TCP silence before a `FailoverRequest` may be made |
| `network.dataPlane.failoverExpiryMs` | `30000` | Validity window for the server-issued `FailoverPermit` |
| `network.dataPlane.recoveryWindowMs` | `60000` | Client reconnect-candidate window |
| `network.controlReachableEndpoints` | empty list | TCP control candidates; each item has `host`, `port`, `priority`, up to 4 entries |
| `network.dataPlane.udpListeners` | local listener | UDP listeners; each item has `bindHost`, `bindPort`, `weight`, `reachableEndpoints`; each reachable endpoint has `host`, `port`, `priority`, up to 8 entries |

`bindHost` is only a server-local bind address; only `reachableEndpoints` are delivered to clients. The default `0.0.0.0:25565` -> `127.0.0.1:25565` is for local development only. Public deployments must use client-reachable addresses and must not advertise wildcard or internal bind addresses.

---

## Operations checklist

1. Every public `reachableEndpoints` address needs a public-UDP firewall/NAT rule.
2. TCP control candidates live in `network.controlReachableEndpoints`; UDP listeners and reachable endpoints live in `network.dataPlane.udpListeners`. They are separate lists and may use different public ports.
3. The 10-second UDP `lease` only drains in-flight data; no new player data is produced before login completes.
4. `controlStallMs` only permits switching with a healthy UDP session and a server-issued `FailoverPermit`; the client does not open a second master Play connection based on latency alone.
5. Nginx `stream` reverse-proxies only the TCP master; UDP failover stays direct between client and server.

---

## Smoke markers (must run before enabling)

| Marker | Meaning |
| --- | --- |
| `UDP_BIND_OK` | Server UDP endpoint binds successfully |
| `UDP_WRR_OK` | Weighted round-robin dispatch is correct |
| `FAILOVER_PERMIT_OK` | Server can issue a permit under stall + UDP healthy |
| `FAILOVER_RECONNECT_OK` | Client can switch to the next candidate per the permit |
| `CACHE_RESUME_HIT` | Disk cache resumes after switch; hit ratio does not drop |
| `FAILOVER_TERMINAL_OK` | On candidate exhaustion, finalize exactly once |

With `network.dataPlane.enabled = false`, no UDP listener / bind / failover behavior should occur (regression guard).

---

[← Support-Matrix](Support-Matrix-en) · [Home](Home-en) · [→ FAQ](FAQ-en)

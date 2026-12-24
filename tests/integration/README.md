# Integration test harness

End-to-end harness using Docker Compose. Entry point: `scripts/run-integration.sh`. Stack:
`docker-compose.test.yaml`. Usage in `CONTRIBUTING.md`.

```
                    ┌──────────┐   ExHook gRPC   ┌───────────┐
  test-driver ─────►│   EMQX   │◄───────────────►│ floodgate │
   (publish)        └────┬─────┘                 └───────────┘
                         │ MQTT
                         ▼
                    ┌──────────┐   real Meshtastic firmware
                    │ mesh-sim │   (portduino, no radio)
                    └──────────┘
```

Everything runs on the private `floodgate-test-net` bridge. Only `18083` (EMQX dashboard,
`admin`/`public`) and `18089` (floodgate health) are published, on `127.0.0.1` only —
**nothing can reach a real broker, and nothing on the LAN can reach the stack.**

## Passes

`run-integration.sh` runs five passes in order, selecting cases via `CASE_SET`:

| `CASE_SET` | floodgate | Asserts |
|---|---|---|
| `default` | up | zerohop, zerohop-multihop, drop, drop-unencrypted, passthru, noop, custom-key-not-dropped, json-zerohop — delivered bytes **and** `/health` deltas |
| `hook-down` | **stopped** | packet delivered **unmodified**, `metrics.failed` rises |
| `recovery` | restarted | zerohop resumes via `auto_reconnect` |
| `firmware` | up | a real node **accepts** a zero-hopped packet (0/3); traceroutes are answered with exactly the ghost hops the rule implies, both direct (3) and through two recorded relays (relays + 1) |
| `travelled` | recreated with `zerohop_hop_start: travelled` | the zero-hop cases again with that mode's values (3/3 → 0/0, 3/1 → 0/2, JSON `hop_start` = `hops_away`); the real node accepts 0/0 and 0/2; traceroutes carry **no** ghosts |

Before any pass, `exhook-init` registers the hook and fails unless EMQX reports every node
`connected` (EMQX 6 has `node_status[]`, not a top-level `status`).

## Why the last two passes exist

**`hook-down`** — `failed_action: deny` reads like "refuse the publish if floodgate is down". It
does not behave that way: an unreachable server makes the gRPC call raise,
`emqx_hooks:safe_execute/2` swallows it, and the message is delivered untouched. floodgate fails
**open** — the broker stays up and the mesh silently reverts to full flooding. If a future EMQX
release fails *closed*, this pass tells you the blast radius changed.

**`firmware`** — unit tests can only check fields we thought to check. A real node applies its own
admission rules, so a packet can be structurally perfect and still be discarded on arrival:

```
classifyHopStart():  hop_start == 0  ─┬─ decoded Data has bitfield → VALID
                                      └─ otherwise                 → DROPPED
```

Firmware ≥ 2.5.0 always sets that bitfield, so real traffic is fine — but a synthetic packet
without it is dropped, and no unit test models this. Ghost hops come from the same counters:
`TraceRouteModule::insertUnknownHops` pads the route with `NODENUM_BROADCAST` ("ffff") once per hop
that `hop_start - hop_limit` claims but the route doesn't record. floodgate leaves `hop_start`
alone (as mqtt.meshtastic.org does), so a zero-hopped packet claims the sender's full hop limit;
the traceroute cases pin the resulting ghost count, so any change to the hop rule shows up here.
An unmodified 3/3 packet has no ghosts, so each case first checks that the request really was
zero-hopped on the bus.

Deliberately **one portnum**: portnum handling is covered by the unit suite, and admission is
portnum-independent. More cases here would add setup, not signal.

## Gotchas

- **`mesh-sim` config does not survive a container recreate** (no volume). `run-integration.sh`
  always configures it after bringing the stack up; if you `compose up` by hand, reconfigure.
- **MQTT needs a restart to start, and a channel to exist at all.** `wantsLink()` in
  `src/mqtt/MQTT.cpp` requires `channels.anyMqttEnabled()` — without uplink/downlink on a channel
  the node logs `Init MQTT` and never connects.
- **`MeshPacket.channel` (the channel hash) must be set** for firmware cases. floodgate ignores it,
  so the ExHook-level cases leave it 0; firmware rejects that with `Invalid channel index`.
- **The node's number is derived, never hardcoded** — it falls out of the hwid and erase state, so
  a pinned constant addresses the wrong node and directed messages just time out.
- **`test-driver` is behind the `driver` compose profile**, so `up --build` skips it and `run`
  reuses a stale image. The script builds it explicitly.
- **`CASE_SET` selects the pass.** The script passes it with `run -e CASE_SET=...`; a shell prefix
  (`CASE_SET=hook-down docker compose ... run test-driver`) also works through the compose file's
  `${CASE_SET:-default}`. Unset, the default cases run.
- `mesh-sim` is **pinned by digest**. `daily-*` moves, and a moving dependency turns unrelated PRs
  red. Bump it deliberately.

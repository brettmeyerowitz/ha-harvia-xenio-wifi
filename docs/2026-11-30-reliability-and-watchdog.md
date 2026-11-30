# Harvia Sauna integration — reliability fix, state fix, watchdog

**Date:** 2026-11-30
**Author:** Brett (+ Claude)
**Status:** awaiting approval

## Why

On 2026-11-30 the live integration went stale: every stove entity froze on
2026-11-29 values (~33 h) while the sauna was really on and at 63 °C. Root cause,
from `home-assistant.log`:

```
08:41:22 ERROR [custom_components.harvia_sauna] Unexpected websocket error on device: received 1000 (OK)
08:41:22 ERROR [custom_components.harvia_sauna] Unexpected websocket error on data:   received 1000 (OK)
  File ".../harvia_sauna/__init__.py", line 417, in start
  File ".../harvia_sauna/__init__.py", line 520, in receive_message
```

AWS AppSync caps a Cognito-signed websocket's lifetime and closes it with a
normal **`1000 (OK)`**. Our `receive_message()` only catches
`ConnectionClosedError` + `TimeoutError`; a `1000` raises `ConnectionClosedOK`,
which falls to the broad `except Exception` ("Unexpected websocket error") and —
with no proactive refresh and an unverified re-subscribe — the live feed wedged:
the socket looked connected but no `data`/`device` updates arrived. REST commands
still worked (that is why a HomeKit toggle went through), but reads were dead.

A manual `config_entries/reload` restored it immediately (temperature 19 → 61 →
tracking). We want it to self-heal.

## Goals

- The live feed survives AWS's periodic `1000` close without manual reload.
- `climate.sauna_thermostat` reflects real on/off/resting state (it read `off`
  while the app showed on/resting).
- A belt-and-suspenders HA automation reloads the integration if the feed ever
  goes stale anyway.
- Merge the brand-assets PR (#2, frenck — two icon PNGs).

## Non-goals / constraints (hard)

- **Entity-ID stability is mandatory.** Every current `unique_id` must survive, or
  we break history, the `sauna_whatsapp_when_target_temp_reached` automation, the
  dashboard, and — critically — the **HomeKit accessory the household uses to turn
  the sauna on**. No entity may be renamed or dropped.
- No new cloud dependency; keep boto3/pycognito/websockets requirements.
- No change to how commands are sent (REST side works).

## Approaches considered

1. **Watchdog automation only.** Reload on stale data. Fast, zero integration
   risk — but leaves the flaky reconnect in place; it keeps dropping and the
   automation keeps reviving it. Treats the symptom.
2. **Adopt rainoko's fork wholesale.** rainoko/ha-harvia-xenio-wifi (the only fork
   with real reliability work; 21 commits ahead of the dead upstream) has a proper
   supervised-reconnect rewrite. But their entity layer **renames/drops** our
   sensors (`temperature` → `temperature_sensor`; drops `targettemp`, `heatuptime`,
   `online`, `stove_power`, `status_codes`) and turns the cabin light into a
   switch. Violates the entity-stability constraint. Rejected.
3. **Surgical port (chosen).** Take rainoko's *reliability engine* and *state
   logic*, keep our *entity surface* byte-for-byte. Robustness + state fix, zero
   entity churn.

## Design (approach 3)

### A. Reliability — our `custom_components/harvia_sauna/__init__.py`

Port rainoko's websocket supervisor ideas into our existing `start()`/watchdog
loop (we already have backoff + a watchdog; we are adding what it lacks):

- **Proactive periodic reconnect** every ~30 min (`reconnect_interval = 1800`), so
  the socket is refreshed long before AWS ages it out at ~24 h.
- **Catch base `websockets.exceptions.ConnectionClosed`** (covers `OK` and
  `Error`) on the normal path in `receive_message()` and `start()`, so a `1000`
  close triggers a clean reconnect, not an "unexpected error".
- **Supervisor guarantee:** any exception in the loop leads to a reconnect, never a
  dead task (rainoko's `except Exception: # must lead to a reconnect` pattern).
- **Verify re-subscription:** after reconnect, confirm `start_ack` for the
  subscription; if it doesn't arrive within the keep-alive window, drop and retry.
- **Resilient message handling:** a malformed `data` update is logged and skipped,
  never allowed to kill the connection.
- Expose an availability signal so entities go `unavailable` when the feed is down
  (drives both the UI and the watchdog trigger below). Must not alter unique_ids.

### B. State correctness — `climate.py` / `switch.py`

Cherry-pick rainoko's switch-state + HVAC-mode logic (their `96931290`,
`e1fa1dc6`) so thermostat/power report real on/off/resting, **reusing our existing
unique_id suffixes** (`termostat`, `power`, …). No `_attr_unique_id` changes.

### C. Brand assets

Merge PR #2 (`custom_components/harvia_sauna/brand/icon.png` + `icon@2x.png`).

### D. Manifest

Bump version 0.2.1 → **0.3.0**. Keep our `documentation`/`issue_tracker` URLs and
`codeowners` (add `@rainoko` in credit). Add `"iot_class": "cloud_push"` and
`"loggers": ["pycognito"]` from rainoko (cosmetic, safe).

### E. Watchdog automation — in the `homeassistant` config repo

New automation `packages/` or `automations.yaml`: when a key stove entity
(`sensor.sauna_temperature`, or the new availability signal) is `unavailable`/
unchanged for **20 min** while the sauna is powered, call
`homeassistant.reload_config_entry` for the harvia entry, and notify Brett's
iPhone once. Self-heals without a human.

## Test plan (live, on the real sauna — currently on, good for read testing)

1. Deploy ported files to `/config/custom_components/harvia_sauna` on the M1 box
   (back up current dir first), `reload_config_entry`, confirm entities repopulate
   and entity_ids/unique_ids are **unchanged** (diff the entity registry before/
   after — must be identical set).
2. Confirm `climate.sauna_thermostat` now shows correct on/resting state.
3. Force a reconnect (kill the socket / wait for the 30-min refresh) and confirm
   the feed recovers on its own in the log (`periodic reconnect` → `start_ack` →
   data), no stale freeze.
4. Simulate stale feed (stop the entry) and confirm the watchdog automation fires
   the reload + notification.
5. Verify HomeKit still controls the sauna (accessory unchanged).

## Rollback

`custom_components/harvia_sauna` is backed up before deploy; restore the dir +
`reload_config_entry`. The watchdog automation is independent and removable.
Repo changes are a normal revert; nothing is force-pushed.

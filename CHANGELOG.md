# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.5.16] - Unreleased

- (nothing yet)

## [1.5.15] - 2027-01-02

### Changed

- **Marketplace connectivity filter** - the manifest declares `network`.
- **Repair issues in downloaded diagnostics are redacted** - from Home Assistant 2027.1 on, the
  device name, its host and the serial numbers of missing devices no longer show in the repair
  issues that the file holds.
- **Minimum supported Home Assistant version raised to 2026.12.0** - the integration uses an API
  introduced in 2026.12; the Marketplace will not offer this update to older cores.
- **An unreachable device is logged once at info level, not as an error** - with the reason, and
  once more when it answers again. Other failures, such as invalid data, are still errors.

### Fixed

- **Setup on Home Assistant 2027.5 and later** - removed the connection class constant that
  Home Assistant deletes in 2027.5; with it the integration would no longer have loaded.

## [1.5.14] - 2026-11-21

All changes since v1.5.13: the v1.5.14-beta.1 to beta.3 entries below, plus the following.

### Changed

- **Coordinator passes its config entry explicitly** — `DataUpdateCoordinator` was created
  without `config_entry`, relying on the context variable Home Assistant sets during setup,
  which HA deprecates (silent for custom integrations). No behaviour change.
- **Minimum supported Home Assistant version raised to 2026.11.0.** The integration now uses APIs
  introduced in Home Assistant 2026.11; the Marketplace will not offer this update to older cores.
- **Repair issues are linked to the integration entry.** The connection, partial-discovery,
  datalogger-silent and unsupported-firmware issues now appear on the integration's page and are
  removed together with the entry.
- **Sensors are renamed in place.** Changing a sensor's entity ID, including the entity ID
  regeneration in the integration options, now updates the entity in place instead of removing and
  re-adding it (Home Assistant 2026.11).
- **Marketplace category.** The manifest declares the `energy.solar_batteries` category.
- **Validation engine.** Configuration and options forms use probatio, Home Assistant's validation
  engine, instead of voluptuous. No user-visible change.
- **Development tooling.** Tests run on `pytest-homeassistant` 2026.11.0, the test package published
  by Home Assistant core, replacing `pytest-homeassistant-custom-component`; `homeassistant-stubs`
  is no longer used.

### Fixed

- **Type check on reload scheduling**: `ty` with homeassistant-stubs 2026.10 rejects passing
  an optional entry id to `async_reload`. The unknown-devices reload now uses the config
  entry's own id, and the full-recovery reload is skipped when no entry id is set. No
  behaviour change in normal operation.
- **Energy sensors 1000x too small after a setup on a zero reading** (Reported in #90, thanks
  @truonganvna): the energy unit was reported as `Wh` when the reading was 0 or empty, and as
  `kWh` otherwise. A sensor fixes its unit when it is created, so an energy counter created
  while at 0 (typically VSN700 "Energy AC - Produced (Since Restart)" right after the logger
  restarts at dawn) kept `Wh` while its values were in kWh, and Home Assistant divided them by
  1000 again. Energy sensors now always report `kWh`.

### Removed

- **Local translation of the "Reconfiguration successful" message.** Home Assistant translates it
  centrally since 2026.10.

## [1.5.14-beta.3] - 2026-10-02

### Changed

- **Window times only for the fixed window mode** — the expected outage window start/end are
  asked in a second options step that appears only when `Fixed time window` is chosen;
  Auto-detect and Off no longer show them. Previously saved times are kept when switching
  modes. `generate_translations.py` now translates every options step.

### Fixed

- **Nights interrupted by a Home Assistant restart were not learned** — the outage in
  progress lived only in memory, so a restart while the logger was dark (common with
  overnight updates) skipped that night and slowed down learning. The outage start is now
  stored with the config entry and picked up again when the logger returns; a record older
  than 20 hours is discarded.

## [1.5.14-beta.2] - 2026-10-01

### Changed

- **Expected outage auto-detect now learns the plant's night pattern** (Reported in #79) —
  beta.1 only treated a dropout as expected after a zero-power reading, but an inverter
  powering a VSN300 keeps feeding tens of watts until the logger dies, so the nightly
  "Cannot connect" repair still appeared. The dropout is now judged at the last good poll:
  sun below the switch-off elevation AND plant power below the switch-off power. Every
  overnight outage is recorded; for the first 5 nights a starter rule applies (sun below
  0°, power below 60 W, start-up by 10°), afterwards the bounds are learned from the last
  14 nights (highest switch-off elevation + 2°, highest switch-off power × 1.5 + 10 W,
  highest start-up elevation + 2°). Diagnostics show the rule, the nights and today's
  window in clock time. Back-tested on 16 recorded nights: no alert, no false morning alert.

### Fixed

- **"Cannot connect" repair stuck after a restart during an outage** — the repair is
  persistent but its owner was tracked only in memory, so after a Home Assistant restart
  or reload while the logger was dark nothing ever removed it. It is now cleared as soon
  as setup reaches the datalogger again.
- **hassfest validation failure** — `aiohttp` is a dependency of Home Assistant itself and
  hassfest now rejects it in a custom integration's manifest (rule added 2026-10-01). The
  requirement is removed; the integration keeps using Home Assistant's own aiohttp.

## [1.5.14-beta.1] - 2026-09-27

### Added

- **Expected outage handling** (Reported in #79, thanks @piejanssens) — new option in the
  integration settings that stops the nightly "Cannot connect" repair issue on
  inverter-powered dataloggers (VSN300). `Auto-detect`: an outage that begins after the
  inverter stopped producing, with the sun below the daytime threshold, raises no repair
  issue, device trigger or recovery script; failure counting starts only once the sun is
  above the threshold, so a plant still dark in daylight is reported as before. The
  threshold is learned from the plant's own power-down/power-up sun elevations (last 14
  overnight outages, highest value + 2°, 10° until 3 samples exist) and shown in
  diagnostics. `Fixed time window`: failures inside a daily start/end window are expected.
  Default is `Off` (unchanged behaviour). Options and select labels localized in all
  10 languages; `generate_translations.py` now also translates `options.error` and
  `selector` sections.

## [1.5.13] - 2026-09-20

### Fixed

- **Entity rename failed with `RuntimeError` on HA 2026.9** — inverter/meter devices were
  linked to the datalogger with the deprecated `via_device` identifier tuple. At setup HA
  only warns (frame is the custom integration), but when a renamed entity is re-added from
  HA's core `config` component the same deprecation is fatal, so the entity never got a
  state again until restart. Devices now link with `via_device_id` (the datalogger's
  registry id, available before the sensor platform loads); the id is cleared when the
  datalogger device is deleted from the UI so a stale reference can never be passed.
  `via_device` is removed in HA 2027.8.

### Changed

- **CI/pre-commit tooling pinned** (synced from ha-integration-template) — pymarkdownlnt
  0.9.39, ruff 0.16.8, ty 0.0.82 and yamllint 1.38.0 now run at the same release in CI,
  the pre-commit hooks and the dev extras. pymarkdownlnt 0.9.40 (2026-09-13) had turned
  the Lint workflow red on months-old markdown; pinning keeps CI and local checks in step.

## [1.5.12] - 2026-08-29

All changes since v1.5.11. Previously published as v1.5.12-beta.1 (field-confirmed
on the reporter's dual-VSN700 / dual-Eastron setup).

### Fixed

- **Duplicate meter unique IDs across multiple VSN config entries** (Reported in #74) —
  Third-party meters (e.g. Eastron SDM230) report a placeholder device ID
  (`000000EASTRON-1PH0000`) identical on every logger, so with two config entries the
  second meter's entities were rejected as duplicates and both meters merged into one
  device. Meter unique IDs and device registry identifiers are now namespaced with the
  logger serial number. A one-time config entry migration (v8→v9) rewrites existing
  meter entities and devices in place — entity IDs, history, and statistics are
  preserved.
- **Standalone VSN REST client fixes** (found during #74 testing) — mapping download
  URL updated (was 404: wrong branch and stale path), `/v1/feeds` now uses a 60s
  timeout floor (field units can exceed the 10s default), timeouts degrade gracefully
  instead of crashing, and the datalogger is no longer listed twice in discovery
  output.

### Added

- **Reference captures for the dual-VSN700 / Eastron SDM230 topology** (thanks
  @Tropie1988) — raw discovery/status/livedata/feeds captures from both loggers plus
  HA diagnostics, in `docs/vsn-data/vsn700-data/`. First samples of a third-party
  placeholder-ID meter and of the Eastron point set (`DynamicFeedInCtrl`,
  `MeterPgrid_*`, `EGridImport/Export`, ...).

## [1.5.12-beta.1] - 2026-08-28

### Fixed

- **Duplicate meter unique IDs across multiple VSN config entries** (Reported in #74) —
  Third-party meters (e.g. Eastron SDM230) report a placeholder device ID
  (`000000-Eastron_1PH-0000`) identical on every logger, so with two config entries the
  second meter's entities were rejected as duplicates and both meters merged into one
  device. Meter unique IDs and device registry identifiers are now namespaced with the
  logger serial number. A one-time config entry migration (v8→v9) rewrites existing
  meter entities and devices in place — entity IDs, history, and statistics are
  preserved.

## [1.5.11] - 2026-08-11

### Added

- **Genuine-UTF-8 regression fixture for the charset-tolerant decoder** (Refs #68,
  contributed by @gseguin in PR #73) — A real fw 2.0.1 `/v1/config` capture with an
  accented plant name stored as two-byte UTF-8, plus a regression test pinning
  `read_json_lenient()`'s UTF-8-first decode order against the real payload.

- **Repair issue for a datalogger that stops reporting its own data** — The VSN300
  datalogger can serve the REST API while omitting its own device section from
  `/v1/livedata` (fw 1.9.2 quirk after a reboot without clock sync), leaving its
  sensors unavailable with no explanation. A WARNING repair issue is now raised after
  30 minutes and cleared automatically on recovery. Localized in all 10 languages.

- **Human-readable WiFi mode on the datalogger** — The "WiFi - Mode" sensor now shows
  "Station (Client)" or "Access Point" instead of the raw code, via the same state-map
  pattern as the Aurora status sensors. Values verified against the firmware's own web
  UI code (`wifi-ap-svc.js`: 1 = station, 0 = AP); unknown codes render as
  "Unknown (N)".

- **Three new VSN300 datalogger WiFi sensors** — "WiFi Status" (`connected`), "WiFi -
  DHCP State" (`acquired`), and "WiFi - AP Status" (`on`/`off`, whether the setup
  access point is still broadcasting). These values exist only in `/v1/status`; the
  client now fetches status each poll and injects them as datalogger points. The
  mapping rows and translations existed since v1.3.8 but were never fed data.

### Changed

- **Consistent time-qualifier naming: "Lifetime" now parenthesized** — 19 display names
  like "Energy AC - Produced Lifetime" become "Energy AC - Produced (Lifetime)",
  matching the existing "(Today)"/"(Current Month)"/"(Since Restart)" convention.
  Cosmetic only: HA's slugify strips parentheses, so entity IDs are unchanged in all
  10 languages (verified programmatically — zero slug changes).

- **Concrete self-service upgrade steps for VSN300 firmware 2.0.0 users** (Refs #68) —
  The repair issue, config-flow error, and README now give the hardware-confirmed
  upgrade procedure (datalogger web UI → FW UPDATE tab → Remote Update → Check for FW
  update → Download & Update) instead of the generic "contact FIMER support" guidance.
  Localized in all 10 languages. Procedure confirmed by @gseguin on real hardware.

### Fixed

- **Diagnostics `sensor_summary` reported a single useless entry** — It iterated the
  top-level coordinator data keys instead of the per-device map. It now lists one entry
  per device with `device_type`, `point_count`, and `has_points`.

- **WiFi - Link Quality showed the raw wext value as a percentage** — The datalogger
  reports link quality on the Linux wireless-extensions 0-70 scale (hardware-verified:
  a -38 dBm link reads exactly 70), but the sensor declared unit `%` and showed e.g.
  "70.0%" for a full-strength link. The normalizer now converts to a true percentage
  (70 → 100%) and the display precision is 0 (the source scale has only 71 steps).

### Documentation

- Corrected the v1.5.10 record after follow-up hardware testing by @gseguin (#68): the
  digest nc/cnonce constants are a robustness/alignment fix — stock RFC-style values are
  also accepted on all tested firmware, and the originally-reported 401s could not be
  reproduced. Also verified on hardware that the firmware stores user-entered text as
  genuine UTF-8, validating the UTF-8-first decode order of `read_json_lenient()`.

- Verified fw 2.0.1 on 3-phase hardware (Refs #68): the maintainer upgraded his VSN300
  (PVI-10.0-OUTD 3-phase) from 1.9.2 to 2.0.1 with before/after captures — perfect
  parity on all endpoints (status 34 keys, inverter 52 points, datalogger 13 points,
  feeds 42 datastreams; zero added/removed). Sanitized reference captures added as
  `docs/vsn-data/vsn300-data/alexdelprete_vsn300_fw201_*`.

## [1.5.10] - 2026-08-10

### Added

- **Guard for unsupported VSN300 firmware 2.0.0** (Reported in #68) — VSN300 datalogger
  firmware 2.0.0 has a vendor bug: the `/v1/livedata` endpoint drops every TCP connection,
  making the integration inoperable. The vendor fixed it in firmware 2.0.1. Instead of
  failing with generic connection errors, the integration now detects this exact condition
  (VSN300 + livedata connection failure + `fw.release_number` 2.0.0): the config flow shows
  a clear "unsupported firmware, upgrade to 2.0.1" error during setup, and an already
  configured integration raises a repair issue with upgrade instructions. The repair issue
  clears automatically once the integration starts successfully after the upgrade.
- **VSN300 firmware 2.0.0/2.0.1 reference samples** — Raw API captures (status, config,
  feeds, datastreams, livedata transcripts) from both firmware versions, contributed by
  @gseguin, added to `docs/vsn-data/vsn300-data/`.

### Bug Fixes

- **VSN300 X-Digest authentication aligned with the firmware's own web UI constants**
  (Reported in #68, contributed by @gseguin in PR #69) — The digest now sends the exact
  `nc=00000002` / `cnonce=ddf4bfcaf87acba9` values the VSN300 firmware's own web UI
  uses; every firmware build must accept its own web UI's headers, so the constants are
  the maximally compatible choice (verified on fw 1.9.2, 2.0.0, and 2.0.1 hardware).
  Post-release correction (2026-08-10): follow-up testing could not reproduce the
  originally-reported 401s with RFC-style values — the constants are kept as a
  robustness/alignment fix, not a hard server requirement.
- **Non-UTF-8 JSON responses crashed discovery** (Reported in #68, fixed by @gseguin in
  PR #69) — The datalogger can serve ISO-8859-1 bodies (e.g. accented characters in
  user-entered device/plant labels) while the `Content-Type` header claims UTF-8 or omits
  the charset, crashing `response.json()` with `UnicodeDecodeError`. A new shared
  `read_json_lenient()` helper reads the raw bytes, tries UTF-8 first (byte-identical for
  all ASCII payloads), and falls back to latin-1 on decode error; all client/discovery/auth
  call sites route through it.

- **Automatic re-discovery never ran when setup created zero sensors** — If Home Assistant
  (re)started while the datalogger returned an empty `/v1/livedata` response (typical when
  HA boots before sunrise, or right after a datalogger reboot), sensor setup created 0
  entities. Home Assistant's `DataUpdateCoordinator` only schedules refreshes while it has
  listeners, and the integration's only listeners were the sensor entities — so with zero
  sensors the coordinator never polled again after the first refresh, `_attempt_rediscovery()`
  never ran, the "Incomplete device discovery" repair issue never cleared, and the
  integration stayed stuck until a manual reload. The integration now registers a no-op
  coordinator listener during setup so polling (and therefore re-discovery) continues even
  when no entities exist.
- **Devices already known and discovered never got their entities back after their livedata
  returned** — Companion gap to the fix above: a device that is present in discovery but
  absent from livedata at setup (typical for the VSN300 datalogger, which is synthesized
  from `/v1/status` and can stop self-reporting in `/v1/livedata` after a reboot with an
  unsynced clock) got zero sensors, and no existing check could recover it: the
  missing-device re-discovery only watches devices absent from *discovery*, and the
  unknown-device check only reloads for devices not in `known_devices`. The coordinator now
  runs a third check each poll: the sensor platform records which devices actually got
  entities, and when a device starts reporting points without having any, a reload is
  scheduled to create them. Guarded against reload loops (point-less device entries are
  ignored; the check is skipped until the sensor platform has completed setup).

## [1.5.9] - 2026-07-08

### Bug Fixes

- **VSN700 status entities still went `Unavailable` (v1.5.8 follow-up)** (Reported in #64) —
  The v1.5.8 fix wasn't enough: the VSN700 state points still carried a numeric
  `Suggested Display Precision` of `0` in the generated mapping, while the working VSN300
  state points have none. That precision made Home Assistant treat the mapped-to-text value
  ("Run") as numeric, so it tried `int("Run")`, raised `ValueError`, and the entity failed to
  add (`Unavailable`). The VSN700 state names (`GlobState`, `InvState`, `DC1/2/3State`) are
  now managed **exactly** like the VSN300 names — no device_class, no state_class, and no
  display precision — so the state entities render as text (`Run`, `MPPT`, `No Alarm`). A
  regression test now asserts every state-mapped point stays text-only in the mapping.

## [1.5.8] - 2026-07-07

### Bug Fixes

- **VSN700 status entities showed `Unavailable` after v1.5.7** (Reported in #64) — The v1.5.7
  status-text fix made the VSN700 operating-state entities (Global / Inverter / DC Input
  State) go `Unavailable`. Root cause: VSN700 sends the state codes as floats (`6.0`), and
  the v1.5.7 approach translated them to text in `native_value` while the entity was still
  configured from a float value. The fix mirrors the already-working VSN300 path: the
  normalizer now casts the VSN700 state/flag codes to **int** (so they arrive exactly like
  VSN300's ints), and `native_value` keeps its original int-only mapping — both datalogger
  models now take the identical, proven path. (Flag bitfields like Warning Flags / Derating
  Flags now also display as clean integers instead of `64.0`.)

## [1.5.7] - 2026-07-07

### Bug Fixes

- **Status entities showed raw numbers instead of text on VSN700** (Reported in #64) — The
  operating-state entities (Global State, Inverter State, DC Input 1/2/3 State) displayed
  as raw codes (`6.0`, `2.0`, …) on VSN700 dataloggers instead of human-readable text
  ("Run", "MPPT", …). Two causes: (1) the state-code maps were keyed only on the VSN300
  names (`GlobalSt`/`InverterSt`/`DcSt1-3`) while VSN700 uses different names
  (`GlobState`/`InvState`/`DC1-3State`), and (2) VSN700 encodes the codes as JSON floats
  (`6.0`) while the decoder only accepted ints. Both are fixed: VSN700 names are aliased to
  the existing state maps, and the decoder now accepts float-encoded codes. (Bit-field
  entities like Warning Flags and the Derating Flags remain numeric — their bit definitions
  are not published by ABB.)

## [1.5.6] - 2026-07-06

All changes since v1.5.5. Previously published as v1.5.6-beta.1 and v1.5.6-beta.2.

### Added

- **Support for a 3rd MPPT channel (String 3)** (Reported in #64) — Inverters with three
  independent MPPT inputs (e.g. TRIO-TM-50.0-400-EU) now expose String 3 Voltage, Current,
  Power, per-string Energy, and DC-input State entities, at full parity with String 1 and 2.
  Previously only String 1 and 2 were mapped, so all String 3 data points were missing.
- **3-phase AC grid measurements for TRIO-TM (and other 3-phase inverters)** (Reported in
  #64) — Added per-phase grid **voltage** (`VgridR/S/T` → Phase A-N / B-N / C-N),
  **line-to-line voltage** (`VgridRS/ST/TR` → A-B / B-C / C-A), and per-phase **current**
  (`IgridR/S/T` → Phase A / B / C), plus the inverter **Internal (DC-box) temperature**
  (`TempInt`). Point meanings were verified against the device's live values (234 V phase-N,
  405 V line-line, ~14 A per phase) and the FIMER register map. Previously a 3-phase inverter
  exposed no per-phase AC voltage/current entities. 1-phase inverters report phase A-N as
  `Vgrid` while the 3-phase TRIO reports it as `VgridR` (same register); this is resolved
  with a runtime normalization alias, so both device families share the one
  "Voltage AC - Phase A-N" sensor.

### Bug Fixes

- **Fix VSN700 leakage current reported 1,000,000× too high** (Reported in #64) — The
  VSN700 leakage-current points (`IleakInv`/`IleakDC`, i.e. the DC-AC and DC-DC leakage
  sensors) are reported by the datalogger in µA, but were being multiplied by 1000 as if
  they were Amps — yielding values a million times too large (e.g. ~11.89 mA displayed as
  ~11,890,000 mA). They are now correctly converted µA → mA (÷1000). This affects all
  VSN700 installations.

### Documentation

- Documented the datapoint relationship model (predominantly 1:1:1 VSN700:VSN300:SunSpec,
  with N:1 exceptions handled by the normalization layers) in `CLAUDE.md`.

Thanks to @truonganvna for the detailed report and datalogger data (#64).

## [1.5.5] - 2026-06-08

### Bug Fixes

- **Fix periodic energy sensors stuck on `unknown` since v1.5.3** (Reported in #61) — The
  cold-restart stale-value guard added in v1.5.3 ("Guard 2") was gated on
  `accumulation_mode`, so it also caught **periodic** (today/week/month) and **runtime**
  counters that are supposed to reset. After the inverter slept overnight the entity went
  `unknown`, the restored baseline stayed at yesterday's end-of-day total, and the next
  morning's reset to ~0 was discarded on every poll — locking sensors like "Energy AC –
  Produced (Today)" on `unknown` for the whole day (a cold HA restart below the persisted
  value hit the same trap). The guard is now correctly scoped to **lifetime** sensors only,
  restoring the documented v1.5.1 design where `sensor_scope` (not `accumulation_mode`)
  drives the stale-value guard. Periodic and runtime counters now reset freely; Home
  Assistant handles their `total_increasing` resets natively. Thanks to @nonth for the
  detailed root-cause analysis.
- **Extend the lifetime stale-value guard to integer-formatted counters** — Lifetime
  battery cycle counters (`chc`, `dhc`, `cycle_num`) hit an `int()` early-return in
  `native_value` before the guard ran, so they were not protected against cold-restart
  warm-up zeros (a transient `0` could be read as a meter reset). The guard now runs before
  display formatting, so these counters get the same protection as energy totals.

### Documentation

- **Document a lifetime-sensor guard limitation** — Added a Troubleshooting entry for the
  rare case where a lifetime total sticks on `unknown` (a corrupt high reading poisoning the
  guard reference, or a genuine counter reset). The guard intentionally does not auto-recover
  — that would re-admit the energy double-count it prevents — so the documented workaround is
  to reload the integration.

## [1.5.4] - 2026-05-31

### Bug Fixes

- **Fix inability to clear the Recovery Script via the Options flow** — Clearing the
  Recovery Script field and submitting left the old value attached to the config entry, and
  the script kept running on the next connection failure. The field used
  `vol.Optional(..., default=saved_value)`; when a user clears it, Home Assistant omits the
  key from the submission and voluptuous refilled it with the saved default, resurrecting
  the value. The schema now uses `description={"suggested_value": ...}`, which pre-fills the
  form for display without resurrecting the value on an empty submission. The same fix was
  applied to the per-device name prefix fields, which had the identical clear-vs-pre-fill
  bug.

## [1.5.3] - 2026-05-21

### Bug Fixes

- **Fix energy doubling after HA cold restart for accumulating sensors** — After a cold
  restart, the datalogger may report 0 or stale values before inverter communication is
  fully established. The existing stale-value guard (PR #42 by @bryanyork) only protected
  lifetime sensors during normal operation and could not compare against the previous
  reading after a restart because `hass.states.get()` returns `None`/unavailable until the
  entity is restored. The sensor now extends `RestoreSensor` and uses the last persisted
  `native_value` as a fallback baseline for all accumulating sensors (lifetime, runtime,
  and periodic — 74 sensors total, gated by `accumulation_mode`), preventing
  `TOTAL_INCREASING` from interpreting the 0-to-real pattern as a meter reset.

## [1.5.2] - 2026-05-20

### Bug Fixes

- **Remove `last_updated` sensor attribute to stop recorder database growth** (Fixes #56) -
  Every sensor exposed a `last_updated` attribute sourced from the coordinator timestamp,
  which changed on every poll. This defeated the recorder's `state_attributes`
  deduplication, forcing a new attributes row per state write for every entity (368 MB
  `state_attributes` table in the reporter's setup). The attribute is now removed; Home
  Assistant already tracks update timing natively via the core
  `last_changed`/`last_updated`/`last_reported` state fields. Thanks to @fabioquarantini
  for the detailed report.
- **Fix unsatisfiable dependency resolution in CI** - Dependabot updates had tightened
  `pyproject.toml` dev constraints to `aiohttp>=3.13.5` and `pytest>=9.0.3`. On Python
  3.13, the installable Home Assistant versions pin `aiohttp==3.13.3` and
  `pytest-homeassistant-custom-component` pins `pytest==9.0.0`, making the `[dev]` extra
  unresolvable. The constraints are realigned to `aiohttp>=3.13.3` and `pytest>=9.0.0`.

### Breaking Changes

- The `last_updated` attribute is no longer present on integration sensors. Automations or
  templates reading `state_attr('sensor.x', 'last_updated')` should use the core state
  property `states.sensor.x.last_updated` (or `last_changed`) instead.

### Dependencies

- Update `pip` requirement to `>=26.1.1,<26.2`
- Update dev dependencies: `pytest` (`>=9.0.3`), `pytest-asyncio`, `ruff` (`>=0.15.10`),
  `pytest-homeassistant-custom-component`
- Bump `softprops/action-gh-release` to `3.0.0` and `dependabot/fetch-metadata` to `3`

### Documentation

- Fix pre-existing MD032 markdown violations in older CHANGELOG and README sections

## [1.5.1] - 2026-03-30

### Bug Fixes

- **Fix negative energy values on periodic counter reset** (Fixes #43) - 32 periodic energy
  sensors (DayWH, WeekWH, MonthWH, YearWH, all `_7D`/`_30D`/`_1Y` series) had
  `state_class: "total"` instead of `"total_increasing"`, causing negative values on the
  HA Energy Dashboard when counters reset at period boundaries. Thanks to @nonth for
  reporting this issue.

### Added

- **Accumulation Mode attribute** - New `accumulation_mode` field in sensor mapping
  (`"monotonic"` or `"bidirectional"`) drives `state_class` derivation in the generator.
  Separation of concerns: `accumulation_mode` determines state_class, `sensor_scope`
  determines stale-value guard behavior.

## [1.5.0] - 2026-03-29

### Added

- **Known devices persistence** - The integration now remembers all discovered devices across
  restarts in `config_entry.data["known_devices"]`
- **Partial discovery repair notification** - When known devices are missing at startup
  (e.g., inverter off at night), a warning notification lists the missing devices
- **Automatic re-discovery** - The coordinator re-discovers missing devices every poll cycle
  and automatically reloads when they come back online
- **Idempotent device detection** - Unknown devices appearing in data trigger automatic reload
  for seamless device creation
- **Datalogger livedata_device_id** - Added `livedata_device_id` field to `DiscoveredDevice`
  for consistent device matching when livedata key differs from device_id (e.g., MAC vs S/N)

### Changed

- **Device deletion always allowed** - Users can always delete devices via HA UI; deleted
  devices are removed from the known list but re-added if still physically connected
- **Removed automatic orphan cleanup** - Devices are never auto-deleted; only manual removal
  via HA UI
- **Client device sync on re-discovery** - `client.update_discovered_devices()` keeps client
  device list and device_type map in sync with coordinator after re-discovery
- **Device type map optimized** - Built lazily on first poll as a dict lookup, not rebuilt
  every cycle. Invalidated on re-discovery via `update_discovered_devices()`
- **Known devices device_type sync** - Existing entries with `"unknown"` device_type
  (from v8 migration) are updated from discovery results on each startup

### Refactored

- **client.py** - Extracted `update_discovered_devices()`, `_ensure_device_type_map()`,
  `_inject_device_types()` helpers
- **coordinator.py** - Extracted `_update_discovery_state()`, `_sync_known_devices()`,
  `_handle_full_recovery()`, `_handle_partial_recovery()` from `_attempt_rediscovery()`
- **\_\_init\_\_.py** - Extracted `_sync_known_devices()`, `_detect_missing_devices()` from
  `async_setup_entry()`

### Migration

- **Config entry v7 → v8** - Populates `known_devices` from existing device registry

## [1.4.5] - 2026-03-25

### Bug Fixes

- **Fix object_id_base migration** - v1.4.4 incorrectly cleared `object_id_base` to `None`,
  causing HA to generate entity IDs with only the device name (e.g., `sensor.abb_fimer_datalogger`
  instead of `sensor.abb_fimer_datalogger_product_number`). v7 migration sets `object_id_base`
  to `original_name` (the correct value).

## [1.4.4] - 2026-03-25

### Bug Fixes

- **Stale Entity ID Rename Preview (actual fix)** - Fixed HA's "rename device entity IDs"
  preview proposing wrong entity IDs with old category prefixes. Root cause: the `object_id_base`
  field in HA's entity registry (verified via `.storage/core.entity_registry`) retained old
  prefixed names (e.g., "Device - Product Number") while `original_name` was already correct.
  HA's rename preview uses `object_id_base` as priority over `original_name`. New v6 config
  entry migration clears stale `object_id_base` values. v1.4.3 incorrectly targeted
  `suggested_object_id` which was already `None`.

## [1.4.3] - 2026-03-25

### Bug Fixes

- **Stale Entity ID Rename Preview** - Fixed HA's "rename device entity IDs" preview showing
  wrong entity IDs with old category prefixes (e.g., proposing `device_product_number` instead
  of `product_number`). Root cause: HA uses the persisted `suggested_object_id` field in the
  entity registry for rename computation, which is only updated when the entity platform loads.
  New v5 config entry migration clears stale values so HA falls through to the corrected
  `original_name` field.

## [1.4.2] - 2026-03-25

### Bug Fixes

- **Entity ID Migration Fix** - Fixed buggy `endswith` shortcut in entity ID migration
  that could skip entities needing rename
- **Stale Entity Names** - Fixed stale `original_name` in entity registry after category
  prefix removal. HA's "rename device entity IDs" feature was proposing wrong IDs based
  on old cached names (e.g., "Device - Product Number" instead of "Product Number").
  New v4 config entry migration fixes this automatically on startup.
- **Test Fix** - Fixed pre-existing test failure in `test_migrate_skips_already_translated_suffix`
  (missing `dr.async_get` mock)

### Documentation

- Fixed sensor count in README (246 translated sensors, 253 mapped points)
- Updated README and CLAUDE.md for v1.4.1 entity naming changes

## [1.4.1] - 2026-03-25

### Breaking Changes

- **Sensor Names Cleaned** - Removed category prefixes ("Inverter - ", "Device - ", "System - ",
  "Battery - ", "Grid - ") from 57 sensor display names. The device already provides that context.
  Examples: "Inverter - Configuration Options" → "Configuration Options",
  "Device - Manufacturer" → "Manufacturer", "System - Uptime" → "Uptime"
- **Entity IDs Changed** - Entity IDs derived from display names are updated accordingly.
  Automatic one-time migration renames existing entity IDs on first startup after update.

### Bug Fixes

- **Redundant Entity ID Prefixes** - Fixed entity IDs containing redundant category prefixes
  when users set custom device names (e.g., `sensor.abb_fimer_inverter_inverter_configuration_options`
  → `sensor.abb_fimer_inverter_configuration_options`)
- **Wrong Category in Entity IDs** - Fixed datalogger entities incorrectly containing "inverter"
  prefix (e.g., `sensor.abb_fimer_datalogger_inverter_type` → `sensor.abb_fimer_datalogger_type`)

### Infrastructure

- **One-Time Entity ID Migration** - Config entry version bump (1→2) triggers automatic entity ID
  migration on first startup. Preserves dashboards, automations, and history.
- **Removed Dead Code** - Removed non-functional `_attr_suggested_object_id` assignment in sensor.py
  (`suggested_object_id` is not a settable attribute in HA core)
- **Removed Old Migration** - Replaced per-startup `_async_migrate_entity_ids` with one-time
  version-gated migration that won't overwrite user customizations

**See**: [v1.4.1 Release Notes](docs/releases/v1.4.1.md)

## [1.4.0] - 2026-03-25

### New Features

- **Sensor Scope Field** - New "Sensor Scope" metadata field (lifetime/runtime/periodic)
  classifies all 40 `total_increasing` sensors by their reset behavior
- **Stale-Value Guard** - Lifetime sensors reject values lower than current HA state,
  preventing dashboard spikes from stale datalogger startup data (PR #42 by @bryanyork)
- **Display Name Standardization** - All display names standardized to "Type - Details" pattern
- **Local Brand Assets** - Added local brand assets for HA 2026.3 brands proxy API

### Bug Fixes

- **Display Name Consistency** - Removed parentheses from "Lifetime" suffix across 7 sensors,
  standardized ECt/EDt display names to follow "Energy - ..." pattern

### Infrastructure

- **Devcontainer Consolidation** - Removed old `.devcontainer/` folder, unified configuration
- **CI Lint Enhancements** - Added yamllint and pymarkdown to CI lint workflow
- **ty Type Checker** - Added ty type checker to pre-commit config
- **Coverage Flags** - Moved coverage flags from pytest addopts to CI-only

**See**: [v1.4.0 Release Notes](docs/releases/v1.4.0.md)

## [1.3.7] - 2026-03-01

### Bug Fixes

- **SysTime Timezone Double-Offset** - Fixed `sys_time` sensor showing wrong time due to
  double timezone offset. Inverter returns local time, not UTC.
- **Ghost Datalogger Device** - Auto-cleanup orphaned devices from device registry during
  setup (e.g., beta.1 duplicate datalogger leftover)
- **Smart Device Deletion** - `async_remove_config_entry_device()` now allows deletion of
  orphaned devices while protecting actively discovered devices

**See**: [v1.3.7 Release Notes](docs/releases/v1.3.7.md)

## [1.3.6] - 2026-03-01

### New Features

- **Per-Device Custom Name Prefixes** - Users with multiple devices of the same type
  (e.g., 2 batteries) can now set individual custom names for each device (Fixes #36)
  - Single device per type: unchanged behavior (backward compatible)
  - Multiple devices per type: indexed fields (`prefix_battery_1`, `prefix_battery_2`)
  - Devices sorted by `device_id` for stable, deterministic ordering
- **`strings.json` as Canonical Source** - Following HA convention; generator syncs to
  `translations/en.json`
- **Collision Safety Net** - Entity ID regeneration/migration uses two-phase approach:
  pre-compute all renames, detect collisions before executing
- **Automated `strings.json` Sync** - `convert_to_json.py` auto-updates sensor entries
  from mapping data

### Bug Fixes

- **Inverted Device Prefixes** - Fixed custom name prefixes assigned to wrong devices
  in multi-device setups. Created shared `build_prefix_by_device()` helper.
- **`via_device` Deprecation Warnings** - Fixed two issues: sensor creation before
  datalogger device registration, and raw `logger_sn` vs cleaned `device_id` mismatch
- **Entity ID Collisions** - Fixed 3 mapping collision groups with distinct display names
- **Duplicate Datalogger in Discovery** - Fixed VSN700 datalogger appearing twice

### UX Improvements

- **Options Flow** - Step description guiding users to check S/N for multi-device setups;
  clearer indexed field descriptions showing device S/N

### Mapping Changes

- `VgridL1_N`: "Voltage AC - Phase A-N" → "Voltage AC - Grid L1-N"
- `VgridL2_N`: "Voltage AC - Phase B-N" → "Voltage AC - Grid L2-N"
- `PbaT`: "Power - Battery Total" → "Power - Battery Aggregate"

### Translations

- Full translation coverage for all 10 languages with per-device indexed prefix strings

### Refactoring

- Shared `TYPE_TO_CONF_PREFIX` mapping and `build_prefix_by_device()` helper
- Removed backward-compatible aliases from `sensor.py`
- Debug logging for prefix mapping traceability

**See**: [v1.3.6 Release Notes](docs/releases/v1.3.6.md)

## [1.3.5] - 2026-02-16

### Bug Fixes

- **Entity ID Regeneration** - Fixed "Regenerate entity IDs" using raw point_names (`watts`) instead of translated names
  (`power_ac`) as suffixes
- **No-Prefix Regeneration** - Fixed entity regeneration skipping entities when no custom prefix was set
- **Domain Preservation** - Fixed entity regeneration hardcoding `sensor.` domain instead of preserving original domain
- **Custom Entity Names** - "Regenerate entity IDs" now clears user-set custom entity names so HA uses translation-based
  defaults

### New Features

- **Auto-Migration** - Automatic entity ID migration for users who previously used the buggy regeneration

### Refactoring

- **HA Translation API** - Replaced manual file I/O with HA's built-in `async_get_translations()` API for loading entity
  translations
- **Shared Helper** - Added `async_get_entity_translations()` in `helpers.py` for reuse across modules

**See**: [v1.3.5 Release Notes](docs/releases/v1.3.5.md)

## [1.3.4] - 2026-02-16

### Bug Fixes

- **Datalogger Device Name** - Fixed datalogger device name not updating when custom name set via options flow
- **Wrong Manufacturer** - Fixed Device Info showing "WIFI LOGGER CARD" as manufacturer instead of "ABB"/"FIMER"
- **Default Device Name** - Fixed datalogger using ugly technical name instead of friendly format (e.g., "ABB Datalogger
  VSN300 (110033-3A16-1234)")

### Refactoring

- **Shared Helpers** - Moved `format_device_name` and `compact_serial_number` to `helpers.py` for reuse across modules

**See**: [v1.3.4 Release Notes](docs/releases/v1.3.4.md)

## [1.3.3] - 2026-01-13

### Bug Fixes

- **Unsupported Device Error Handling** - Added user-friendly error for devices without VSN REST API (Fixes #31)
  - New `VSNUnsupportedDeviceError` exception for HTTP 404 responses
  - Clear error message explaining device requirements (VSN300/VSN700 dataloggers)
  - Suggests Modbus integration as alternative for unsupported devices

### Improvements

- **Debug Logging** - Added error logging for unsupported device detection in config flow
- **Translations** - Added `unsupported_device` error message in all 10 languages

**See**: [v1.3.3 Release Notes](docs/releases/v1.3.3.md)

## [1.3.2] - 2026-01-09

### Breaking Changes

- **Home Assistant 2026.1.0 Required** - Minimum HA version updated to 2026.1.0 (first version with security-patched aiohttp)

### Security

- **aiohttp Updated** - Updated to `>=3.13.3` to address Dependabot security vulnerabilities

### Maintenance

- **Removed urllib3** - Removed from manifest.json (transitive dependency managed by HA)
- **Ruff Updated** - Standardized to `>=0.14.11` across all configuration files

**See**: [v1.3.2 Release Notes](docs/releases/v1.3.2.md)

## [1.3.1] - 2026-01-04

### Bug Fixes

- **Config flow fix** - Fixed "already_configured" detection not working correctly
  - AbortFlow exceptions were being caught by broad exception handler
  - Users now correctly see "already_configured" message when adding duplicate devices

### New Features

- **Configurable failure notifications** - Enable/disable repair and startup notifications
- **Recovery script support** - Configure a script to run when device recovers
- **Configurable failures threshold** - Set consecutive failures before notification

### UI Improvements

- **Compact options dialog** - Eliminated unnecessary scrollbar on smaller screens
- **Startup notifications disabled by default** - Reduced notification noise

### Test Infrastructure

- **Full HA integration tests** - Tests now run with complete HA test framework
- **97% code coverage** - Comprehensive test coverage for all components

**See**: [v1.3.1 Release Notes](docs/releases/v1.3.1.md)

## [1.3.1-beta.5] - 2026-01-04

### UI Improvements

- **Compact options dialog** - Removed unnecessary text to eliminate scrollbar
  - Removed dialog description text at top
  - Removed regenerate entity IDs warning text
  - Kept checkbox descriptions for clarity

**See**: [v1.3.1-beta.5 Release Notes](docs/releases/v1.3.1-beta.5.md)

## [1.3.1-beta.4] - 2026-01-04

### New Features

- **Startup failure notifications** - New option to notify when device is unreachable at HA startup/restart
- **Separate runtime vs startup notifications** - Users can enable/disable each type independently

### Configuration Changes

- **Renamed option**: "Enable connection failure notifications" → "Enable runtime failure notifications"
- **New option**: "Enable startup failure notifications" (default: disabled)
- **Compact UI**: All option descriptions shortened to single lines

### Documentation

- **README updated** with comprehensive Configuration Options section

**See**: [v1.3.1-beta.4 Release Notes](docs/releases/v1.3.1-beta.4.md)

## [1.3.1-beta.3] - 2026-01-04

### Documentation

- **README updated** - Added documentation for connection failure notifications and recovery scripts

### UI Improvements

- **Compact options dialog** - Shortened description text to single line
- **Shorter warning text** - Regenerate entity IDs warning is now more concise

### Code Quality

- **Test updates** - Updated repair tests for notification-based recovery pattern
- **Markdown fixes** - Fixed line length issues in documentation

**See**: [v1.3.1-beta.3 Release Notes](docs/releases/v1.3.1-beta.3.md)

## [1.3.1-beta.2] - 2026-01-03

### New Features

#### Configurable Repair Notifications

- **Enable/disable repair notifications** - Option to turn off failure notifications (default: enabled)
- **Configurable failures threshold** - Set consecutive failures (1-10) before notification (default: 3)
- **Recovery script execution** - Configure a Home Assistant script to run when threshold is reached

#### Recovery Script Support

- Execute any HA script on failure (e.g., `script.restart_router`)
- Script execution time tracked and shown in notification
- Automate recovery of intermittent network issues

#### Improved Notifications

- Uses `persistent_notification` instead of repair issues
- Full message with timestamps displayed immediately
- No duplicate notifications after acknowledging

### Code Quality

- **Ruff formatting** - All Python code formatted
- **Yamllint compliance** - All YAML files pass linting
- **Markdown linting** - 60 documentation files pass pymarkdown

**See**: [v1.3.1-beta.2 Release Notes](docs/releases/v1.3.1-beta.2.md)

## [1.3.1-beta.1] - 2026-01-03

### Test Coverage Improvements

This beta release focuses on improving test coverage to 97%, matching the quality standards of our other integrations.

**Coverage Statistics**:

- Overall coverage: 95% → **97%**
- sensor.py coverage: 86% → **97%**
- Total tests: 416 tests passing

**New Test Classes**:

- `TestAsyncSetupEntry`: Tests for platform setup function
- `TestVSNSensorNativeValueEdgeCases`: Edge cases for native_value property
- `TestVSNSensorStateMapping`: State code translation tests
- `TestVSNSensorDeviceInfoEdgeCases`: Device info edge cases
- `test_fetch_from_github_success`: GitHub fallback download test

**See**: [v1.3.1-beta.1 Release Notes](docs/releases/v1.3.1-beta.1.md)

## [1.3.0] - 2025-12-06

### New Feature: Custom Device Name Prefixes

**This release adds the ability to customize device names for each device type through the integration options.**

Thanks to **@ivanfmartinez** for the feature request in [Issue #19](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/issues/19).

**Features**:

- Custom name prefixes for each device type in Options flow
- Dynamic options form - only shows prefix fields for discovered device types
- Optional entity ID regeneration with warning about breaking automations
- Full translation support for 9 languages (DE, ES, ET, FI, FR, IT, NB, PT, SV)

**How It Works**:

- Leave prefix empty → default naming (e.g., "Power-One Inverter PVI-10.0-OUTD (076543-3F71-2345)")
- Set custom prefix → completely replaces device name (e.g., "My Solar Inverter")
- Entity IDs preserved by default (automations keep working)
- Optional checkbox to regenerate entity IDs (breaks automations)

**Bug Fixes**:

- Fixed "Unknown error" on first options submit (async_reload_entry was sync instead of async)

**See**: [v1.3.0 Release Notes](docs/releases/v1.3.0.md)

## [1.2.2] - 2025-12-05

### Bug Fix: Complete Support for Devices Without Authentication

**This release completes the fix for Issue #25 that was only partially fixed in v1.2.1.**

Thanks to **@wannabuy** for continued testing and feedback on [Issue #25](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/issues/25).

**Problem in v1.2.1**: Detection was fixed to handle HTTP 200 responses, but subsequent data fetching still failed with:
`Client error: Expected 401 challenge response, got 200`

**Root Cause**: The `requires_auth` state was detected but not tracked through the data flow:

- Detection: HTTP 200 → correctly detected VSN300 ✅
- Data fetch: Called auth functions → expected 401 → got 200 → failed ❌

**Complete Fix Applied**:

- `detect_vsn_model()` now returns tuple: `(model, requires_auth)`
- Added `requires_auth` field to `DiscoveryResult` dataclass
- All fetch functions (`_fetch_status()`, `_fetch_livedata()`, `get_livedata()`) accept `requires_auth` parameter
- When `requires_auth=False`, authentication is skipped entirely
- Client stores `requires_auth` attribute for runtime use
- Config entry stores `requires_auth` for persistence

**Files Modified**:

- `const.py`: Added `CONF_REQUIRES_AUTH` constant
- `auth.py`: Return tuple from `detect_vsn_model()`
- `discovery.py`: Pass `requires_auth` through fetch functions
- `client.py`: Store and use `requires_auth` attribute
- `config_flow.py`: Store in config entry data
- `__init__.py`: Pass `requires_auth` to client
- `scripts/vsn-rest-client/vsn_rest_client.py`: Same pattern for standalone script
- `scripts/test_vsn_client.py`: Same pattern for test script

**See**: [v1.2.2 Release Notes](docs/releases/v1.2.2.md)

## [1.2.1] - 2025-12-04

### Bug Fix: Support for Devices Without Authentication

**This release fixes setup failures for VSN devices that have authentication disabled.**

Thanks to **@wannabuy** for reporting this in [Issue #25](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/issues/25).

**Problem**: Users with unauthenticated VSN devices could not complete integration setup. Error message:
`Client error: Expected 401 response for detection, got 200`

**Root Cause**: The `detect_vsn_model()` function only handled HTTP 401 responses for model detection.
When a device returns HTTP 200 (no authentication required), detection failed.

**Fix Applied**:

- Added HTTP 200 response handling in `detect_vsn_model()`
- Added new helper function `_detect_model_from_status()` that analyzes status data structure
- VSN300 detection: `logger.board_model = "WIFI LOGGER CARD"`, serial format `XXXXXX-XXXX-XXXX`, or many keys (>10)
- VSN700 detection: `logger.loggerId` in MAC format, or few keys (<=3)

**Refactoring**: Consolidated 9 duplicate translation scripts (96% code duplication) into modular structure under `scripts/generate-translations/`.

**See**: [v1.2.1 Release Notes](docs/releases/v1.2.1.md)

## [1.2.0] - 2025-11-23

### BREAKING CHANGE: Fix Incorrect Entity IDs for "Since Restart" Energy Sensors

**This release fixes 15 energy sensors that were incorrectly named with `_lifetime` suffix when they actually track
"since restart" values.**

**Breaking Change - 15 Entity IDs Renamed**:

| Old Entity ID | New Entity ID |
|---------------|---------------|
| `*_e0_lifetime` | `*_e0_since_restart` |
| `*_e1_lifetime` | `*_e1_since_restart` |
| `*_e2_lifetime` | `*_e2_since_restart` |
| `*_e3_lifetime` | `*_e3_since_restart` |
| `*_e4_lifetime` | `*_e4_since_restart` |
| `*_e5_lifetime` | `*_e5_since_restart` |
| `*_e6_lifetime` | `*_e6_since_restart` |
| `*_e7_lifetime` | `*_e7_since_restart` |
| `*_e8_lifetime` | `*_e8_since_restart` |
| `*_e15_lifetime` | `*_e15_since_restart` |
| `*_ein_lifetime` | `*_ein_since_restart` |
| `*_e_charge_lifetime` | `*_e_charge_since_restart` |
| `*_e_discharge_lifetime` | `*_e_discharge_since_restart` |
| `*_e_tot_charge_lifetime` | `*_e_tot_charge_since_restart` |
| `*_e_tot_discharge_lifetime` | `*_e_tot_discharge_since_restart` |

**Root Cause**: The VSN700 REST API uses `_runtime` suffix (e.g., `E0_runtime`) for "since restart" data, not lifetime.
The generator script incorrectly mapped `runtime` → `Lifetime` instead of `runtime` → `Since Restart`.

**Evidence**: `E0_runtime` value (32,821 Wh) is ~400x smaller than `ETotal` (13,341,652 Wh), confirming it resets on
device restart.

**Additional Display Name Fixes**:

- E2 series: "Energy AC Apparent - (X)" → "Energy AC - Apparent (X)"
- `ein1/ein2`: "DC energy (String X) - Lifetime" → "Energy DC - String X (Lifetime)"
- `power_peak_today`: "Power - Peak Today" → "Power - Peak (Today)"
- `watthours`: "Energy AC - Lifetime" → "Energy AC - Produced (Lifetime)"

**See**: [v1.2.0 Release Notes](docs/releases/v1.2.0.md)

## [1.1.15] - 2025-11-23

### 🐛 Bug Fix: Translation Files Updated for Energy Sensor Names

**This release fixes entity display names not updating in Home Assistant UI.**

Thanks to **@ivanfmartinez** for reporting this in [Discussion #7](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/discussions/7#discussioncomment-15053980).

**Bug: Energy Sensor Names Not Changing (Fixed)**:

- v1.1.14 changed energy sensor display names (e.g., "Last 7 Days" → "(Current Week)")
- Mapping file was updated but **translation files were not regenerated**
- Entity names in HA come from `translations/*.json`, not the mapping file
- Users saw old names because HA uses `_attr_translation_key` for entity names

**Fix Applied**:

- Regenerated all 10 translation files from mapping data
- Updated 246 entity translations in each language file (de, en, es, et, fi, fr, it, nb, pt, sv)
- Added translation verification step to release process in CLAUDE.md

**Files Modified**:

- `custom_components/.../translations/*.json` (all 10 language files)
- `CLAUDE.md` (added release process verification step)

**See**: [v1.1.15 Release Notes](docs/releases/v1.1.15.md)

## [1.1.14] - 2025-11-23

### Features: M101/M102 Single-Phase Support + Energy Display Names

**This release adds full support for single-phase (M101) and split-phase (M102) inverters,
fixing missing sensors for users with these systems.**

Thanks to **@SidShetye** for reporting [Issue #14](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/issues/14)
and providing test data from their PVI-4.2-OUTD single-phase inverter.

**Feature #1: M101/M102 Single-Phase Inverter Support**:

- Single-phase inverters (e.g., PVI-4.2-OUTD) now have all 253 sensors working
- Runtime normalization converts M101/M102 point prefixes to M103 for mapping lookup
- SunSpec M101/M102/M103 models have identical point definitions - only phase count differs
- Zero mapping file changes needed - leverages SunSpec model equivalence
- Temperature correction now works for M101 cabinet temperature (`m101_1_TmpCab`)

**Feature #2: Improved Energy Display Names**:

- Changed time period naming pattern for better clarity:
  - "Last 7 Days" → "(Current Week)"
  - "Last 30 Days" → "(Current Month)"
  - "Last Year" → "(Current Year)"
  - Added "(Today)" for daily energy
- Examples: "Energy AC - Produced (Current Week)", "Energy - Battery Charge (Current Month)"

**Files Modified**:

- `custom_components/.../normalizer.py` (M101/M102 normalization logic)
- `scripts/vsn-mapping-generator/generate_mapping.py` (display name updates)
- `vsn-sunspec-point-mapping.json` and `.xlsx` (regenerated)

**See**: [v1.1.14 Release Notes](docs/releases/v1.1.14.md)

## [1.1.13] - 2025-11-23

### 🐛 Bug Fixes: Log Spam Prevention

**This release fixes excessive logging during device offline periods (e.g., inverter offline at night).**

**Bug #1: Log Spam During Connection Failures (Fixed)**:

- When inverter is offline (nighttime), integration was logging WARNING/ERROR messages every poll interval
- Result: 800+ log entries overnight causing log spam
- Root cause: Redundant manual logging in addition to HA's built-in coordinator logging

**Fix Applied**:

- Removed redundant `_LOGGER.warning` and `_LOGGER.error` calls from `coordinator.py`
- Removed redundant `_LOGGER.error` calls from `__init__.py` before `ConfigEntryNotReady`
- Now follows [HA Integration Quality Scale: log-when-unavailable](https://developers.home-assistant.io/docs/core/integration-quality-scale/rules/log-when-unavailable/)
- DataUpdateCoordinator handles logging automatically with built-in spam prevention

**Result**:

- ✅ Coordinator logs ONCE when device goes offline
- ✅ No repeated logging during overnight offline periods
- ✅ Coordinator logs ONCE when device comes back online
- ✅ Follows Home Assistant best practices

**Files Modified**:

- `custom_components/.../coordinator.py` (removed redundant logging)
- `custom_components/.../__init__.py` (removed redundant logging)

**See**: [v1.1.13 Release Notes](docs/releases/v1.1.13.md)

## [1.1.12] - 2025-01-17

### 🐛 Bug Fixes: Duplicate Sensor Resolution

**This release resolves duplicate sensor entries by implementing VSN name normalization that prioritizes VSN300
(SunSpec-based) names as canonical.**

**Bug #1: Duplicate Sensor Entries with Inconsistent Metadata (Fixed)**:

- Merged 5 duplicate sensor pairs (265 points → 253 unique points)
- Insulation Resistance: `Isolation_Ohm1` (VSN300) + `Riso` (VSN700) → Single sensor with omega icon
- Leakage Current Inverter: `ILeakDcAc` (VSN300, mA) + `IleakInv` (VSN700, A) → Standardized to mA
- Leakage Current DC: `ILeakDcDc` (VSN300, mA) + `IleakDC` (VSN700, A) → Standardized to mA
- Ground Voltage: `VGnd` (VSN300) + `Vgnd` (VSN700) → Single sensor
- Battery SoC: `Soc` (VSN300) + `TSoc` (VSN700) → Single sensor

**Bug #2: Leakage Current Unit Mismatch (CRITICAL - Fixed)**:

- VSN700 leakage current sensors had 1000x incorrect values (A instead of mA)
- Added runtime value conversion: A→mA for VSN700 `IleakInv` and `IleakDC` sensors
- Result: ✅ Consistent mA units across both VSN300 and VSN700 models

**Bug #3: Insulation Resistance Icon Regression (Fixed)**:

- Insulation resistance icon not displaying after duplicate entries
- Merged entries preserve omega icon from VSN700 entry
- Result: ✅ mdi:omega icon displays correctly

**Implementation**:

- Added `VSN_NAME_NORMALIZATION` dictionary in generator script (VSN700→VSN300 mapping)
- Added `A_TO_MA_POINTS` registry in normalizer for runtime conversion
- VSN300 (SunSpec) names are canonical, VSN700 names normalize to them
- All merged sensors have both VSN300 and VSN700 REST names

**Files Modified**:

- `scripts/vsn-mapping-generator/generate_mapping.py` (VSN name normalization)
- `custom_components/.../normalizer.py` (A→mA conversion for VSN700)
- `custom_components/.../sensor.py` (MΩ Unicode variant added to exceptions)
- All mapping files regenerated (JSON, Excel - 3 copies)
- `CLAUDE.md` (architecture documentation)

**See**: [v1.1.12 Release Notes](docs/releases/v1.1.12.md)

## [1.1.11] - 2025-01-17

### 🔍 Features: Attribute Validation + 🐛 Bug Fixes

**This release adds comprehensive attribute validation to catch mapping file bugs at runtime, and fixes bugs in the
standalone test script.**

**Feature #1: Attribute Validation in sensor.py**:

- Added validation logic to ensure mapping file attributes are correct for Home Assistant
- `DEVICE_CLASS_VALID_UNITS` constant: Maps device_class to valid units per official HA documentation
- `DEVICE_CLASS_EXCEPTIONS` constant: Defines units without valid HA device_class (MOhm, kVAh)
- Validation checks unit matches device_class before applying to entities
- Logs ERROR if invalid unit detected (indicates mapping file bug)
- Applies defensive fix: uses first valid unit for device_class
- Handles exceptions: removes incorrect device_class for MOhm/kVAh sensors
- Result: Catches mapping file bugs at runtime with detailed error logs

**Bug #1: Insulation Resistance Icon Not Displaying (Fixed)**:

- Fixed insulation resistance (MOhm) sensors showing generic icon instead of mdi:omega
- Root cause: Mapping file had `device_class="current"` for MOhm sensors (invalid - current only supports A, mA)
- HA was overriding custom icon when device_class is set
- Fix: Exception handling removes incorrect device_class with WARNING log
- Result: ✅ Insulation resistance sensors now display `mdi:omega` icon correctly

**Bug #2: vsn_client.py Mapping URL Wrong (Fixed)**:

- Fixed test script couldn't load mapping file (404 error)
- Root cause: URL missing `abb_fimer_vsn_rest_client` directory in path
- Fix: Corrected URL path in line 53
- Result: ✅ Users can now successfully load mapping file

**Bug #3: vsn_client.py Missing Energy Conversion (Fixed)**:

- Fixed normalized JSON output showing energy values in Wh instead of kWh
- Root cause: `normalize_livedata()` function didn't apply Wh→kWh conversion
- Fix: Added energy conversion logic matching normalizer.py (lines 481-485)
- Result: ✅ Normalized JSON now shows correct kWh values

**Files Modified**:

- `custom_components/.../sensor.py` (attribute validation + exception handling)
- `scripts/vsn_client.py` (mapping URL + energy conversion)
- Version bump to v1.1.11

**Impact**: Better error detection for mapping file bugs, insulation resistance icon displays correctly, test script
works properly.

**Upgrade Priority**: 🔧 **RECOMMENDED** - Upgrade when convenient for improved validation and bug fixes.

**Full release notes**: [v1.1.11](docs/releases/v1.1.11.md)

---

## [1.1.10] - 2025-11-17

### 🐛 Critical Bug Fix (v1.1.9 Hotfix)

**This is a critical hotfix release fixing energy sensors still showing Wh instead of kWh after v1.1.9.**

**Bug: Energy Sensors Still Showing Wh (Critical)**:

- Fixed energy sensors still displaying Wh instead of kWh even after v1.1.9 fix and fresh installation
- User reported: "Energia - Oggi: 8.606 Wh" (should be "8.606 kWh") - confirmed NOT a cache issue
- Root cause: normalizer tried to modify PointMapping dataclass attribute `mapping.units = "kWh"` which didn't work
- The modification was either ignored or lost before being used in `normalized_point["units"]`
- normalizer.py fix: Use local variable `unit_to_use` instead of modifying dataclass attribute
  - `unit_to_use = mapping.units` (default)
  - `unit_to_use = "kWh"` (after energy conversion)
  - `normalized_point["units"] = unit_to_use` (always correct)
- Result: Energy sensors now correctly display in kWh after fresh installation

**Files Modified**:

- `custom_components/.../normalizer.py` (use local variable pattern)
- Version bump to v1.1.10

**Impact**: v1.1.9 users had 4 energy sensors displaying Wh instead of kWh (confusing data presentation).

**Upgrade Priority**: 🚨 **CRITICAL** - All v1.1.9 users should upgrade immediately.

**Full release notes**: [v1.1.10](docs/releases/v1.1.10.md)

---

## [1.1.9] - 2025-11-17

### 🐛 Critical Bug Fixes (v1.1.8 Hotfix)

**This is a critical hotfix release addressing 2 remaining bugs from v1.1.8.**

**Bug #1: Energy Sensors Showing Wh Instead of kWh (Critical)**:

- Fixed 4 energy sensors displaying wrong unit labels (DayWH, WeekWH, MonthWH, YearWH)
- Examples: "Energia - Oggi: 7.262.065 Wh" should be "7.262 kWh"
- Root cause: v1.1.8 fixed normalizer conversion (Wh→kWh) but generator still had `unit="Wh"` for these 4 sensors
- Normalizer converted values correctly (`7262065 / 1000 = 7262.065`) but unit label was wrong
- Generator fix: Changed 4 energy sensors from `unit="Wh"` to `unit="kWh"` (lines 976-980)
- Result: Energy sensors now display with correct kWh unit labels

**Bug #2: SysTime Sensor Precision Error (Critical)**:

- Fixed SysTime sensor unavailable with ValueError about numeric vs string value
- Error: "has suggested precision '0' thus indicating it has a numeric value; however, it has the non-numeric value:
  '2025-11-17 14:30:13'"
- Root cause: v1.1.8 removed `device_class="timestamp"` but forgot to remove `precision=0`
- Same issue as state sensors - precision makes HA expect numeric value but sensor returns formatted string
- Generator fix #1: Added TIMESTAMP_SENSORS check in `_get_suggested_precision()` (lines 3061-3067)
- Generator fix #2: Removed `precision: 0` from SysTime metadata (lines 1791-1796)
- Result: SysTime loads without errors and displays formatted date/time string

**Files Modified**:

- `scripts/vsn-mapping-generator/generate_mapping.py` (3 changes: energy units, TIMESTAMP_SENSORS, SysTime precision)
- Regenerated all mapping files (Excel + 3 JSON copies)
- Version bump to v1.1.9

**Impact**: v1.1.8 users had 4 energy sensors with confusing unit labels and 1 unavailable timestamp sensor.

**Upgrade Priority**: 🚨 **CRITICAL** - All v1.1.8 users should upgrade immediately.

**Full release notes**: [v1.1.9](docs/releases/v1.1.9.md)

---

## [1.1.8] - 2025-11-17

### 🐛 Critical Bug Fixes (v1.1.7 Hotfix)

**This is a critical hotfix release addressing 3 serious bugs introduced in v1.1.7.**

**Bug #1: State Sensors Unavailable (Critical)**:

- Fixed state sensors (GlobalSt, AlarmSt, DcSt1, DcSt2, InverterSt) returning error and unavailable
- Root cause: Empty string precision (`precision=""`) made HA think sensors were numeric, but they return text values
- Error: "has suggested precision '' thus indicating it has a numeric value; however, it has the non-numeric value: 'Run'"
- Generator fix: Changed `_get_suggested_precision()` to return `None` (not `""`) for state sensors
- Generator fix: Removed `"precision": ""` from all 6 state sensor metadata entries
- sensor.py fix: Added defensive check `if precision is not None and precision != ""`
- Result: State sensors now load correctly and display text values ("Run", "MPPT", "No Alarm")

**Bug #2: SysTime Showing "2 hours ago" Instead of Formatted Date/Time**:

- Fixed SysTime sensor displaying relative time ("2 hours ago") instead of formatted date/time string
- Root cause: v1.1.7 added `device_class="timestamp"` which triggers HA's relative time display
- Error: "Invalid datetime: ...system_time has timestamp device class but provides state 2025-11-17 13:52:14:<class 'str'>"
- Generator fix: Changed SysTime `device_class` from `"timestamp"` to `None`
- Result: SysTime now displays formatted string "2025-11-17 13:52:14" (not "2 hours ago")

**Bug #3: Energy Sensors Wrong Values by 1000x (Critical)**:

- Fixed energy sensors showing incorrect values (either in Wh instead of kWh, or Wh values with kWh unit = 1000x error)
- Examples from user report:
  - Some sensors: `7.240 Wh` (should be `7.240 kWh`)
  - Some sensors: `108.892.416 kWh` (should be `108.892 kWh` - WRONG by 1000x!)
- Root cause: normalizer.py checked `if mapping.units == "Wh"` to convert, but v1.1.7 set some sensors to `unit="kWh"`
  in mapping, so they skipped conversion
- VSN API always returns Wh values → sensors with `mapping.units="kWh"` displayed Wh as kWh = 1000x error
- normalizer.py fix: Changed from unit-based to device_class-based conversion
  - Old (BROKEN): `if mapping.units == "Wh"`
  - New (FIXED): `if mapping.device_class == "energy"`
- Result: ALL energy sensors now convert correctly and display in kWh with proper values

**Files Modified**:

- `scripts/vsn-mapping-generator/generate_mapping.py` (4 changes: state sensor precision, SysTime device_class)
- `custom_components/.../sensor.py` (defensive precision check)
- `custom_components/.../normalizer.py` (device_class-based energy conversion)
- Regenerated all mapping files (Excel + 3 JSON copies)
- Version bump to v1.1.8

**Impact**: v1.1.7 users experienced 6 unavailable sensors, 1 timestamp display issue, and 70+ energy sensors with wrong
values (critical data error).

**Upgrade Priority**: 🚨 **CRITICAL** - All v1.1.7 users should upgrade immediately.

**Full release notes**: [v1.1.8](docs/releases/v1.1.8.md)

---

## [1.1.7] - 2025-11-17

### 🏗️ Internal Improvements

**Generator Script: Single Source of Truth for Sensor Metadata**:

- Extended generator script with precision field support and ALL fixes from v1.1.3-v1.1.7
- Added `_get_suggested_precision()` helper function with intelligent precision rules
- Extended SUNSPEC_TO_HA_METADATA dictionary with 50+ new sensor entries:
  - 6 state sensors (GlobalSt, DcSt1, DcSt2, InverterSt, AlarmState, AlarmSt)
  - 3 cycle counters (Chc, Dhc, CycleNum)
  - 10 state/flag sensors (BatteryMode, BattExtCtrlState, etc.)
  - 3 integer count sensors (BattNum, NumOfMPPT, CountryStd)
  - 1 resistance sensor (Riso with omega icon)
  - 33 incomplete sensors with full metadata (v1.1.3 fixes)
- Updated metadata application logic to handle entity_category and precision
- Added "Suggested Display Precision" column to Excel output (28 columns)
- Fixed convert_to_json.py path (added missing abb_fimer_vsn_rest_client directory)
- Documented Wh→kWh conversion in normalizer.py as defensive code
- Regenerated all mapping files: 258 sensors with precision field
  - 6 sensors: precision="" (state sensors)
  - 175 sensors: precision=0 (power, energy, cycles)
  - 40 sensors: precision=1 (voltage, temperature)
  - 37 sensors: precision=2 (current, frequency)
- Commit: [d4181c9](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/d4181c9)

**Documentation: Mandatory Sensor Mapping Workflow**:

- Added CRITICAL session startup checklist (read CLAUDE.md, review commits, check git status)
- Added comprehensive "MANDATORY: Sensor Mapping Workflow" section (150+ lines)
- Explained single source of truth principle and why manual edits are forbidden
- Provided wrong vs right examples with code snippets
- Updated "Don't Do" and "Do" sections with CRITICAL directives
- Updated current version to v1.1.7

**Benefits:**

- Generator is now single source of truth for ALL sensor metadata
- All fixes from v1.1.3-v1.1.7 permanently codified in generator
- No risk of manual edits being lost during regeneration
- Consistent precision rules across all 258 sensors
- Future sensor changes: Edit generator → Regenerate → Commit

**No Breaking Changes**: Internal improvement only, all sensor attributes remain the same.

**Full release notes**: [v1.1.7](docs/releases/v1.1.7.md)

---

## [1.1.6] - 2025-11-17

### 🏗️ Architecture

**Refactor: Move Protocol Constants to Client Library**:

- Moved protocol-level constants from integration layer to client library for proper architectural separation
- Created new `abb_fimer_vsn_rest_client/constants.py` with REST endpoints, Aurora epoch offset, and state mappings
- Updated client library files to use constants instead of hardcoded strings (10+ replacements)
- Integration `const.py` now imports and re-exports from client library (backward compatible)
- Benefits: Clean separation of concerns, DRY principle, client library now self-contained and reusable
- Commit: [ee5a66e](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/ee5a66e)

**No Breaking Changes**: Pure refactoring with full backward compatibility via re-exports.

**Full release notes**: [v1.1.6](docs/releases/v1.1.6.md)

---

## [1.1.5] - 2025-11-16

### 🐛 Bug Fixes

**Cycle Counter Decimal Display Fix**:

- Fixed cycle counters still showing decimals despite v1.1.4 precision fix
- Root cause: HA's suggested_display_precision doesn't work for sensors without units
- Applied manual int() rounding in native_value property (same as system_load workaround)
- Removed "cycles" unit from CycleNum (user feedback: unit shouldn't be displayed)
- Changed state_class to "total_increasing" for Chc, Dhc, CycleNum
- Commit: [df7557f](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/df7557f)

**Affected Sensors** (now display correctly without decimals):

- Chc → 82277504 (no decimals, no unit)
- Dhc → 183048368 (no decimals, no unit)
- CycleNum → 707 (no decimals, no unit)

**Technical Note**: Manual rounding required because Home Assistant ignores suggested_display_precision for unitless sensors.
This is a known limitation already documented in sensor.py for system_load.

**Full release notes**: [v1.1.5](docs/releases/v1.1.5.md)

---

## [1.1.4] - 2025-11-16

### 🐛 Bug Fixes

**Honor Suggested Display Precision from Mapping File**:

- Fixed cycle/counter sensors displaying decimals despite precision=0 in mapping file
- Root cause: Integration was ignoring "Suggested Display Precision" field from mapping
- Updated mapping_loader.py to read and pass precision field to sensors
- Updated sensor.py to prioritize mapping file precision over unit-based defaults
- Precision priority: 1) Mapping file, 2) Unit-based defaults, 3) Entity-specific overrides
- Commit: [12d0ea6](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/12d0ea6)

**Affected Sensors** (now display correctly with 0 decimals):

- Chc (Battery charge cycles counter)
- Dhc (Battery discharge cycles counter)
- CycleNum (Count - Battery Cycles)
- NumOfMPPT (Count - MPPT Channels)
- BattNum (Number of battery cells)
- DetectedBatteryNumber (Detected Battery Number)

**Riso Sensor Missing Unit**:

- Fixed Riso sensor (DC insulation resistance - VSN700) missing unit of measurement
- Added "MOhm" unit, "measurement" state_class, omega icon
- Precision automatically set to 2 decimals (from MOhm unit fallback rule)
- Matches Isolation_Ohm1 sensor configuration (VSN300 equivalent)
- Commit: [12d0ea6](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/12d0ea6)

**Full release notes**: [v1.1.4](docs/releases/v1.1.4.md)

---

## [1.1.3] - 2025-11-16

### 🐛 Bug Fixes

**Complete Mapping Metadata for 83 Sensors**:

- Fixed 83 sensors (43.7%) missing device_class
- Fixed 76 sensors (40%) missing unit_of_measurement
- Added Suggested Display Precision field to all 258 mapping entries
- Based on user feedback: REACT2-5.0 + 2 batteries + meter configuration
- Sensors now display with proper units, device_class, and decimal precision in Home Assistant
- Commit: [86c47dc](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/86c47dc)

**Sensors Fixed by Type**:

- Current (5): Iba, Iin1, Iin2, IleakInv, IleakDC → device_class=current, unit=A, precision=2
- Voltage (4): Vba, ShU, Vin1, Vin2 → device_class=voltage, unit=V, precision=1
- Power (5): Pba, MeterPgrid_L1/L2/L3 → device_class=power, unit=W, precision=0
- Energy (11): ECt, EDt, E4/E5 counters, Ein1/2, EBackup → device_class=energy, unit=Wh, precision=2
- Temperature (3): Tba, TcMax, TcMin → device_class=temperature, unit=°C, precision=1
- Battery SoC (1): TSoc → device_class=battery, unit=%, precision=0
- Plus: Frequency, Apparent Power, Timestamp sensors

### 🛠️ Tools Added

**Mapping Maintenance Scripts**:

- `scripts/update_mapping_metadata.py` - Systematic metadata updates
- `scripts/generate_mapping_analysis.py` - Generate XLSX analysis files

### 📚 Documentation

**README Improvements**:

- Updated shields/badges to match legacy integration style (reference-style, for-the-badge)
- Added HACS quick installation badge
- Added Coffee section
- Updated Community Forum link

**Full release notes**: [v1.1.3](docs/releases/v1.1.3.md)

---

## [1.1.2] - 2025-11-15

### ✨ Features

**REACT2 Inverter Support**:

- Added support for REACT2 inverters (e.g., REACT2-5.0-TL)
- REACT2 devices use VSN700 dataloggers with preemptive Basic authentication
- No configuration changes needed - automatic detection
- Commit: [ae4d617](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/ae4d617)

**Authentication Debug Logging**:

- Added comprehensive debug logging throughout authentication flow
- VSN detection, VSN300 digest auth, and client request logging
- Helps users diagnose connection and authentication issues
- Enable with: `logger: custom_components.abb_fimer_pvi_vsn_rest: debug`
- Commit: [e2bd91c](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/e2bd91c)

### 🔧 Improvements

**Simplified Authentication Detection**:

- Refactored detection logic: check for VSN300 (x-digest), else try preemptive Basic auth
- VSN700 and REACT2 now use unified code path
- Removed 21 lines of redundant code while maintaining functionality
- Same request count, simpler logic, better maintainability
- Commit: [dd6661d](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/dd6661d)

**Translation Quality**:

- Fixed translation quality issues in all 9 non-English languages
- 2,259 sensor translations (251 × 9 languages) now complete and professional
- No more mixed English/native language text
- All technical terms properly translated
- Commit: [e3001df](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/e3001df)

### 📚 Documentation

**Updated README**:

- Added detailed "VSN Authentication" section
- Explained detection process step-by-step
- VSN300 digest authentication details
- VSN700 preemptive Basic authentication details

**Full release notes**: [v1.1.2](docs/releases/v1.1.2.md)

---

## [1.1.1] - 2025-11-15

### 🐛 Bug Fixes

**Fixed GitHub Actions CI Failure**:

- Ruff was checking vendor directory containing third-party code
- Added `extend-exclude` configuration to .ruff.toml
- Excluded: vendor/, .vscode/, .devcontainer/, .github/
- Applied automatic formatting fixes to 3 files
- Commit: [5d0e292](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/5d0e292)

**Fixed Home Assistant Runtime Error**:

- AttributeError: 'VSNSensor' object has no attribute '_attr_name'
- Removed references to undefined `_attr_name` in debug logs
- Replaced with `self._point_name` and added translation_key to debug output
- With `has_entity_name=True`, HA uses `_attr_translation_key`, not `_attr_name`
- Commit: [dafba7d](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/dafba7d)

### 📝 Version Corrections

- Updated manifest.json version to 1.1.1 (was incorrectly 1.0.0 in v1.1.0)
- Updated const.py VERSION to 1.1.1 (was incorrectly 1.0.0 in v1.1.0)

**Full release notes**: [v1.1.1](docs/releases/v1.1.1.md)

---

## [1.1.0] - 2025-11-15

### 🌍 Multi-Language Support

**New Language Files (8 added)**:

- German (de), Spanish (es), Estonian (et), Finnish (fi)
- French (fr), Norwegian Bokmål (nb), Portuguese (pt), Swedish (sv)

**Translation Coverage**:

- 251 sensors per language with professional electrical/solar terminology
- Consistent naming patterns across all languages
- Complete file structure (config, options, entities)

**Updated Translations**:

- English (en.json): Updated with 251 sensor translations
- Italian (it.json): Updated with 251 sensor translations

### 🏗️ Architecture Improvements

**Mapping File Relocation**:

- Moved from: `data/vsn-sunspec-point-mapping.json`
- Moved to: `abb_fimer_vsn_rest_client/data/vsn-sunspec-point-mapping.json`
- Better organization with mapping file co-located with client library

**Translation System**:

- sensor.py: Added `_attr_translation_key = self._point_name` for native HA translation
- mapping_loader.py: Updated path to new location in client library

### 📚 Documentation

**New Documentation**:

- docs/TRANSLATION_REPORT.md: Comprehensive report on translation generation

**Markdown Linting Fixes**:

- Fixed MD032 violations (blank lines around lists) in 30+ markdown files
- All release notes, README, CHANGELOG, and documentation files

**Full release notes**: [v1.1.0](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/releases/tag/v1.1.0)

**Note**: v1.1.0 was released with incorrect version strings in manifest.json and const.py (still showing "1.0.0"). This
has been corrected in v1.1.1.

---

## [1.0.0] - 2025-11-13

### 🎉 First Stable Release

This is the **first official stable release** of the ABB/FIMER PVI VSN REST integration!

After extensive testing through **29 beta releases**, the integration is now **production-ready** with:

- ✅ **Comprehensive Device Support**: VSN300, VSN700, single-phase and three-phase inverters, meters, batteries
- ✅ **258 Mapped Data Points**: Complete coverage of all VSN API endpoints with SunSpec normalization
- ✅ **Aurora Protocol Integration**: Accurate timestamp handling and state translations for 195 operational states
- ✅ **Stable Entity IDs**: Final entity naming pattern established (no more breaking changes)
- ✅ **Rich Metadata**: 14+ attributes per sensor for debugging and automation
- ✅ **Multi-Language Support**: English and Italian translations
- ✅ **Production-Ready**: All critical bugs resolved through beta testing

### Documentation

- **README**: Updated with donation badge and current entity naming scheme
- **Entity Naming**: Now documents the modern `has_entity_name=True` pattern with friendly device names
- **Examples**: Comprehensive examples for device names, entity IDs, and friendly names

### Technical Changes

- manifest.json: Version bump to 1.0.0 (from 1.0.0-beta.29)
- const.py: Version bump to 1.0.0
- README.md: Add "Buy Me a Coffee" donation badge
- README.md: Update Entity Naming section to reflect current implementation

**Full release notes**: [v1.0.0](docs/releases/v1.0.0.md)

### What's Next

This stable release marks the completion of the beta testing phase. Future releases will follow semantic versioning:

- **Patch releases** (1.0.x): Bug fixes and minor improvements
- **Minor releases** (1.x.0): New features and enhancements
- **Major releases** (x.0.0): Breaking changes (if needed)

Thank you to all beta testers who helped make this release possible! 🙏

---

## [1.0.0-beta.29] - 2025-11-13

### Fixed

- **device_type Still "unknown"**: Fixed beta.28 regression - datalogger entities still showing "unknown" device_type
  - Root cause: Discovery.py identified datalogger from livedata but didn't set `device_type = "datalogger"`
  - Line 355 gets device_type from livedata: `device_type = device_data.get("device_type", "unknown")`
  - Lines 359-361 check `if is_datalogger:` but only set device_model, not device_type
  - Beta.28 injection logic tried to inject but was injecting "unknown" from discovered_device
  - Solution: Add `device_type = "datalogger"` assignment in discovery.py line 362
  - Result: Datalogger entities now properly show `device_type: "datalogger"` in attributes
  - Location: discovery.py line 362

- **sys_time Relative Time Display**: Fixed beta.28 regression - sys_time showing "32 seconds ago" instead of actual date
  - Root cause: Home Assistant's timestamp device_class displays relative time BY DESIGN
  - Beta.28 added `device_class: "timestamp"` to enable conversion, but this triggers relative time formatting
  - Cannot have timestamp device_class AND formatted date display - it's a catch-22
  - Solution: Remove device_class, modify conversion to check `point_name == "sys_time"` instead
  - Return formatted string "2025-11-13 10:15:32" instead of datetime object
  - Result: Shows actual date/time string, not relative time
  - Locations: sensor.py lines 415-433; vsn-sunspec-point-mapping.json line 544

### Technical Changes

- abb_fimer_vsn_rest_client/discovery.py: Add device_type assignment for datalogger (line 362)
- sensor.py: Modified timestamp conversion to check point_name instead of device_class (lines 415-433)
- sensor.py: Return formatted string instead of datetime object (line 425)
- data/vsn-sunspec-point-mapping.json: Remove device_class timestamp (line 544)
- manifest.json: Version bump to 1.0.0-beta.29
- const.py: Version bump to 1.0.0-beta.29

**Full release notes**: [v1.0.0-beta.29](docs/releases/v1.0.0-beta.29.md)

## [1.0.0-beta.28] - 2025-11-13

### Fixed

- **sys_time Timestamp Display**: Fixed sys_time showing raw number instead of formatted date/time
  - Root cause: Mapping file had empty `device_class` field
  - Timestamp conversion code requires `device_class: "timestamp"` to execute
  - Solution: Set `"HA Device Class": "timestamp"` in mapping file
  - Result: Now displays as formatted date/time with proper timezone
  - Location: vsn-sunspec-point-mapping.json line 544

- **Datalogger device_type Still Unknown**: Fixed datalogger entities still showing "unknown" device_type after beta.27
  - Root cause: Synthetic datalogger device created in discovery but not propagated to normalized data
  - Discovery creates device with `device_type="datalogger"` but normalizer reads from livedata (which doesn't have device_type)
  - Solution: Inject device_type from discovered_devices into livedata before normalization
  - Modified client to accept and store discovered_devices list
  - In `get_normalized_data()`, inject device_type into raw data before normalization
  - Result: Datalogger entities now show `device_type: "datalogger"` in attributes
  - Locations: client.py lines 35, 56, 185-200; __init__.py line 116

### Technical Changes

- data/vsn-sunspec-point-mapping.json: Set device_class to "timestamp" for sys_time (line 544)
- abb_fimer_vsn_rest_client/client.py: Added discovered_devices parameter to __init__ (line 35)
- abb_fimer_vsn_rest_client/client.py: Store discovered_devices list (line 56)
- abb_fimer_vsn_rest_client/client.py: Inject device_type from discovery before normalization (lines 185-200)
- __init__.py: Pass discovered_devices to client initialization (line 116)
- manifest.json: Version bump to 1.0.0-beta.28
- const.py: Version bump to 1.0.0-beta.28

**Full release notes**: [v1.0.0-beta.28](docs/releases/v1.0.0-beta.28.md)

## [1.0.0-beta.27] - 2025-11-13

### Fixed

- **system_load Sensor Precision**: Fixed sensor showing too many decimals (e.g., 0.05419921875)
  - Root cause: `suggested_display_precision = 2` not working for sensors without units
  - Solution: Round value to 2 decimals in `native_value` property before returning
  - Result: Now displays `0.05` instead of `0.05419921875`
  - Location: sensor.py lines 446-448

- **isolation_ohm1 Sensor Icon**: Added omega icon for insulation resistance sensor
  - Changed from empty icon to `mdi:omega` (Ω symbol)
  - Appropriate icon for resistance measurement in megaohms (MΩ)
  - Location: vsn-sunspec-point-mapping.json line 1328

- **model Sensor Value Cleanup**: Strip leading/trailing dashes from model identifier
  - Issue: Model values showing with dashes like `-3G82-`
  - Solution: Added `C_Md` to `STRING_STRIP_POINTS` registry in normalizer
  - Result: Now displays `3G82` instead of `-3G82-`
  - Location: normalizer.py lines 38-41

- **serial_number Description**: Changed from "Device serial number" to "Serial number"
  - Cleaner, more concise description
  - Location: vsn-sunspec-point-mapping.json lines 217-218

- **Datalogger device_type**: Fixed datalogger showing "unknown" device type in entity attributes
  - Root cause: Datalogger doesn't appear in livedata.json (only in feeds.json)
  - Solution: Create synthetic datalogger device from status.json data during discovery
  - Result: Datalogger now properly identified with device_type "datalogger"
  - Location: discovery.py lines 291-322

- **VSN REST Name Attributes**: Changed "unknown" to "N/A" for non-applicable VSN REST API names
  - Issue: VSN300 devices showing "Vsn700 rest name: unknown" (and vice versa)
  - Solution: Use "N/A" for None/missing VSN REST names instead of empty string → "unknown"
  - Result: Cleaner attribute display (e.g., VSN300 shows "N/A" for vsn700_rest_name)
  - Location: sensor.py lines 482-483

- **VSN Model Case Consistency**: Changed VSN constants to uppercase
  - Changed `VSN_MODEL_300 = "vsn300"` to `VSN_MODEL_300 = "VSN300"`
  - Changed `VSN_MODEL_700 = "vsn700"` to `VSN_MODEL_700 = "VSN700"`
  - Consistent uppercase usage throughout codebase
  - Location: const.py lines 19-20

### Technical Changes

- sensor.py: Added value rounding for system_load (line 446-448)
- sensor.py: Changed VSN REST name attributes to use "N/A" (lines 482-483)
- data/vsn-sunspec-point-mapping.json: Set icon for isolation_ohm1 (line 1328)
- data/vsn-sunspec-point-mapping.json: Changed serial_number description (lines 217-218)
- abb_fimer_vsn_rest_client/normalizer.py: Added C_Md to STRING_STRIP_POINTS (line 40)
- abb_fimer_vsn_rest_client/discovery.py: Create synthetic datalogger device (lines 291-322)
- const.py: VSN constants uppercase (lines 19-20)
- manifest.json: Version bump to 1.0.0-beta.27
- const.py: Version bump to 1.0.0-beta.27

**Full release notes**: [v1.0.0-beta.27](docs/releases/v1.0.0-beta.27.md)

## [1.0.0-beta.26] - 2025-11-12

### Fixed

- **system_uptime Sensor ValueError**: Fixed sensor failing to load due to value type mismatch
  - Root cause: Sensor was configured with `device_class: duration`, `state_class: total_increasing`, and `unit: s`
    (numeric sensor)
  - But code was returning formatted string "10 hours 9 minutes" instead of numeric seconds
  - Home Assistant rejected the sensor: "ValueError: sensor has numeric indicators but non-numeric value"
  - **Solution**: Return raw numeric value (seconds) as `native_value`, add `formatted` attribute for beautiful display
  - Native value: `36600` (numeric seconds) → works with statistics and history
  - Formatted attribute: `"10 hours 9 minutes"` → available for Lovelace UI via `attribute: formatted`
  - Users can now display uptime beautifully in dashboards while preserving statistics

- **Device Names and Entity Friendly Names**: Switched from technical to friendly device names for beautiful UI
  - Beta.25 had ugly technical device names: `abb_fimer_pvi_vsn_rest_datalogger_1100333a161234`
  - Beta.25 had ugly entity friendly names: `abb_fimer_pvi_vsn_rest_datalogger_1100333a161234 Firmware Version`
  - Now uses friendly format: `ABB Datalogger VSN300 (110033-3A16-1234)`
  - Entity friendly names now beautiful: `ABB Datalogger VSN300 (110033-3A16-1234) Firmware Version`
  - Follows Home Assistant best practices for modern integrations

### Technical Changes

- sensor.py: Removed uptime formatting from `native_value` property (lines 446-449)
- sensor.py: Added `formatted` attribute to `extra_state_attributes` for system_uptime (lines 511-515)
- sensor.py: Changed device name generation to use `_format_device_name()` helper (line 552-557)
- sensor.py: Device names now friendly format instead of technical

### Breaking Changes

⚠️ **IMPORTANT**: This release contains breaking changes requiring manual migration:

1. **Entity IDs will change** (friendly device name is slugified by Home Assistant):
   - FROM: `sensor.abb_fimer_pvi_vsn_rest_datalogger_1100333a161234_firmware_version`
   - TO: `sensor.abb_datalogger_vsn300_110033_3a16_1234_firmware_version`
   - FROM: `sensor.abb_fimer_pvi_vsn_rest_inverter_0765433f712345_power_peak_lifetime`
   - TO: `sensor.power_one_inverter_pvi_10_0_outd_076543_3f71_2345_power_peak_lifetime`

2. **Device names and friendly names now beautiful** in UI

3. **Migration**: Remove integration via UI (auto-deletes entities) → Use "Recreate Entity IDs" feature on device page
   OR reinstall

4. Update all dashboards and automations with new entity IDs

**Why the change from Beta.25**: Technical device names produced ugly UI everywhere.
The new entity IDs are still technical (contain manufacturer, model, serial) but slightly friendlier format.
The beautiful device names make the integration much more pleasant to use.

**This is the FINAL entity ID format.** We're now following HA best practices with `has_entity_name=True` + friendly
device names.

**Full release notes**: [v1.0.0-beta.26](docs/releases/v1.0.0-beta.26.md)

## [1.0.0-beta.25] - 2025-11-12

### Fixed

- **Entity ID Generation - THE REAL FIX**: Properly fixed entity ID generation by using `has_entity_name=True` with
  technical device names
  - Beta.24's fix was incorrect: `suggested_object_id` is ONLY used when `has_entity_name=True`
  - When `has_entity_name=False`, Home Assistant completely ignores `suggested_object_id`
  - Implemented correct approach: `has_entity_name=True` + technical device names + simplified `suggested_object_id`
  - Entity IDs now: `sensor.abb_fimer_pvi_vsn_rest_datalogger_1100333a161234_wlan0_essid` ✅
  - Entity names on device page: "WiFi SSID" ✅ (clean and friendly)
  - Device names: Technical format but acceptable trade-off for predictable entity IDs

### Technical Changes

- Set `has_entity_name = True` (required for `suggested_object_id` to work)
- Changed `suggested_object_id` to just point name (e.g., `"wlan0_essid"`)
- Use technical device names: `abb_fimer_pvi_vsn_rest_datalogger_1100333a161234`
- Home Assistant combines device_name + suggested_object_id for predictable entity IDs

### Breaking Changes

⚠️ **IMPORTANT**: This release contains breaking changes requiring manual migration:

1. All entity IDs will change (again - final format this time)
2. **Migration**: Remove integration via UI (auto-deletes entities) → Reinstall
3. Update all dashboards and automations with new entity IDs

**Why the change from Beta.24**: After deeper investigation, we discovered `has_entity_name=False` causes HA to ignore
`suggested_object_id` entirely. This is the correct implementation based on HA core source code.

**This is the final entity ID format.** No more changes after this.

**Full release notes**: [v1.0.0-beta.25](docs/releases/v1.0.0-beta.25.md)

## [1.0.0-beta.24] - 2025-11-12

### Fixed

- **Entity ID Generation**: Fixed critical bug where `has_entity_name` was incorrectly set to `True` (introduced in beta.13)
  - Entity IDs were not following the intended format due to Home Assistant ignoring `suggested_object_id` when `has_entity_name=True`
  - Users were seeing: `sensor.abb_fimer_datalogger_vsn300_110033_3a16_1234_system_load_average`
  - Now correctly generates: `sensor.abb_fimer_pvi_vsn_rest_datalogger_1100333a161234_system_load_average`
  - Reverted `has_entity_name` from `True` back to `False` (beta.12 behavior)
  - Corrected misleading comments about how `has_entity_name=True` interacts with `suggested_object_id`

### Breaking Changes

⚠️ **IMPORTANT**: This release contains breaking changes requiring manual entity registry cleanup:

1. All entity IDs will change to correct format with compacted serial numbers
2. Entity history will not be transferred to new entity IDs
3. **Manual cleanup required**: Delete integration → Clean `.storage/core.entity_registry` → Re-add integration
4. Update all dashboards and automations with new entity IDs

**Apology**: We apologize for this back-and-forth with entity ID changes. The bug was introduced in beta.13 and this fix
restores correct behavior from beta.12.

**Full release notes**: [v1.0.0-beta.24](docs/releases/v1.0.0-beta.24.md)

## [1.0.0-beta.23] - 2025-11-12

### Developer Tools

- **Linting Compliance**: Fixed all 22 ruff linting errors in VSN mapping generator scripts
  - Package structure (INP001): Added `__init__.py` to scripts package
  - Performance issues (9 errors): PERF403, PERF102, B007, RUF005
  - Code style (5 errors): RET504, RET505
  - Data correctness (F601): Removed duplicate dictionary key
  - Dead code (F841): Removed unused variable
  - Code complexity (C901): Refactored complex function

- **Code Refactoring**: Reduced complexity of `generate_mapping_excel_complete()` function
  - Function length: 537 lines → 74 lines (86% reduction)
  - Cyclomatic complexity: 71 → <25 (below threshold)
  - Created 10 focused helper functions with single responsibilities
  - Improved testability, maintainability, and readability

- **Mapping Files**: Regenerated all VSN-SunSpec point mapping files (258 unique points)
  - Verified refactored code produces correct output
  - Added missing `docs/vsn-sunspec-point-mapping.json`
  - Updated all copies in docs/, output/, and integration data folders

### Technical

- All scripts now pass 100% of ruff linting checks
- Improved code quality without changing integration functionality
- No user-facing changes - developer tooling release only

**Full release notes**: [v1.0.0-beta.23](docs/releases/v1.0.0-beta.23.md)

## [1.0.0-beta.22] - 2025-11-11

### Changed

- **Entity ID Format**: Added domain prefix to all entity IDs for namespace isolation
  - Format changed from `sensor.{device_type}_{serial}_{point}` to `sensor.abb_fimer_pvi_vsn_rest_{device_type}_{serial}_{point}`
  - Prevents conflicts with other integrations and provides clear ownership indication
  - Domain dynamically sourced from manifest.json instead of hardcoded value

- **Unique ID Format**: Aligned unique IDs with entity ID format
  - Changed from `abb_vsn_rest_{device_type}_{serial}_{point}` to `abb_fimer_pvi_vsn_rest_{device_type}_{serial}_{point}`
  - Ensures consistency between unique_id and entity_id formats

- **Display Name Standardization**: Standardized 187 entity display names to TYPE-first pattern `[Type] [AC/DC] -
  [Details] - [Time Period]`
  - Energy entities (75): "Inverter AC energy produced - Lifetime" → "Energy AC - Produced Lifetime"
  - Power entities (24): "AC Power" → "Power AC", "House Power A" → "Power AC - House Phase A"
  - Voltage entities (27): "AC Voltage A-N" → "Voltage AC - Phase A-N"
  - Current entities (19): "AC Current" → "Current AC"
  - Temperature entities (9): "Cabinet Temperature" → "Temperature - Cabinet"
  - Frequency entities (6): "Grid Frequency" → "Frequency AC - Grid"
  - Reactive Power entities (5): "Reactive power at grid connection point" → "Reactive Power - Grid Connection"
  - Other entities (22): Various measurement types
  - Enables superior grouping in Home Assistant's entity lists and UI

### Technical

- Updated sensor.py to use DOMAIN constant for entity_id and unique_id generation
- Added DISPLAY_NAME_STANDARDIZATION dictionary (187 entries) in generate_mapping.py
- Updated apply_display_name_corrections() to apply both corrections and standardization
- Regenerated all mapping files (Excel and JSON) with standardized display names

### Breaking Changes

⚠️ **IMPORTANT**: This release contains breaking changes requiring manual entity registry cleanup:

1. All entity IDs will change due to domain prefix addition
2. All unique IDs will change from `abb_vsn_rest` to `abb_fimer_pvi_vsn_rest` prefix
3. Entity history will not be transferred to new entity IDs
4. Manual cleanup required: Delete integration → Clean `.storage/core.entity_registry` → Re-add integration

**Full release notes**: [v1.0.0-beta.22](docs/releases/v1.0.0-beta.22.md)

## [1.0.0-beta.21] - 2025-11-10

### Fixed

- **Diagnostic Entity Icons**: Fixed icons not displaying for diagnostic and VAh entities
  - Implemented complete icon support across data flow (mapping_loader.py, normalizer.py, sensor.py)
  - 51 diagnostic entities now display information icon (ℹ️ `mdi:information-box-outline`)
  - 3 VAh entities now display lightning bolt icon (⚡ `mdi:lightning-bolt`)

- **State Entity Mappings**: Fixed state entities showing numeric codes instead of descriptive text
  - Updated STATE_ENTITY_MAPPINGS dictionary keys to match actual SunSpec normalized names
  - `global_st` now shows "Run" instead of 6
  - `dc_st1` and `dc_st2` now show "MPPT" instead of 2
  - `inverter_st` now shows "Run" instead of 2

- **System Time Display**: Changed `sys_time` entity to show formatted date/time instead of relative time
  - Removed timestamp device_class to display "2025-11-05 12:04:30" instead of "1 minute ago"
  - Timestamp conversion (Aurora epoch → datetime) continues to work correctly

- **Unit Validation Errors**: Fixed Home Assistant validation error for `wlan0_link_quality`
  - Removed signal_strength device_class (percentage is not compatible with signal_strength)
  - Entity now correctly displays as percentage without inappropriate device_class

- **M1 Entity Names**: Removed redundant "Device" prefix from diagnostic entity display names
  - "Device manufacturer name" → "Manufacturer name"
  - "Device model identifier" → "Model identifier"
  - "Device firmware version" → "Firmware version"
  - "Device configuration options" → "Configuration options"

### Technical

- Added `icon` field to PointMapping dataclass with complete data flow support
- Fixed STATE_ENTITY_MAPPINGS keys: "GlobState"→"GlobalSt", "DC1State"→"DcSt1", "DC2State"→"DcSt2", "InvState"→"InverterSt"
- Updated DESCRIPTION_IMPROVEMENTS in generate_mapping.py for cleaner M1 entity names
- Regenerated mapping files with all fixes applied

**Full release notes**: [v1.0.0-beta.21](docs/releases/v1.0.0-beta.21.md)

## [1.0.0-beta.20] - 2025-11-05

### Fixed

- **Device Name Serial Number**: Fixed device names to show full serial number (e.g., `110033-3A16-1234`) instead of
  truncated 8-character version (e.g., `110033-3A`)
  - Updated `_format_device_name()` to use full original serial number with dashes preserved
  - Affects both hub device name and all device names in Home Assistant UI
  - Better device identification and consistency

### Documentation

- **Aurora Protocol References**: Added comprehensive Aurora Communication Protocol v4.2 documentation references
  - Added online PDF reference to AURORA_EPOCH_OFFSET constant comments
  - Added online PDF reference to State Mappings comments
  - Added local copy of Aurora protocol PDF to `docs/AuroraCommunicationProtocol_4_2.pdf`
  - Updated CLAUDE.md with protocol documentation references

### Technical

- Updated `_format_device_name()` function in sensor.py (parameter renamed: `device_sn_compact` → `device_sn_original`)
- Enhanced const.py with Aurora protocol documentation links

**Full release notes**: [v1.0.0-beta.20](docs/releases/v1.0.0-beta.20.md)

## [1.0.0-beta.19] - 2025-11-04

### Added

- **Aurora Protocol Integration**:
  - Fixed SysTime timestamp conversion using Aurora epoch (Jan 1, 2000 instead of Unix epoch)
  - Added `AURORA_EPOCH_OFFSET` constant (946684800 seconds) for correct timestamp handling
  - Implemented state mapping for 6 status entities with 195 total state descriptions:
    - GlobState: 42 operational states (e.g., "Run", "Wait Sun / Grid", "Ground Fault")
    - DC1State/DC2State: 20 DC converter states each (e.g., "MPPT", "Ramp Start", "DcDc OFF")
    - InvState: 38 inverter states (e.g., "Run", "Stand By", "Checking Grid")
    - AlarmState/AlarmSt: 65 alarm codes (e.g., "No Alarm", "Ground Fault", "Grid Fail")
  - Status entities now display human-readable text instead of raw integer codes
  - Raw state codes preserved in `raw_state_code` entity attribute for debugging
  - Unknown codes display as "Unknown (code)" for visibility

- **Icon Support** (27 columns total in mapping):
  - Energy icon (`mdi:lightning-bolt`) for 3 VAh apparent energy entities (E2_runtime, E2_7D, E2_30D)
  - Diagnostic icon (`mdi:information-box-outline`) for all 51 diagnostic entities

- **Device Class Improvements**:
  - Added device_class for 59 measurement entities (182 → 123 without device_class)
  - Fixed 39 energy entities (Wh) with proper energy device_class and state_class
  - Fixed 10 power entities (W) with correct power device_class
  - Added data_size device_class for bytes entities
  - Added duration device_class for uptime measurements
  - Added signal_strength device_class for wlan0_link_quality

### Fixed

- **Timestamp Display**: SysTime now shows correct dates (2023) instead of incorrect dates (1993)
- **Isolation Resistance Unit**: Changed from Ω to MΩ (verified from feeds data)
- **Battery Metrics**: Fixed capitalization (Soc, Soh)
- **House Metrics**: Fixed HousePgrid_L1/L2/L3, HouseIgrid_L1/L2/L3

### Technical

- Added Aurora protocol state mappings to const.py (GLOBAL_STATE_MAP, DCDC_STATE_MAP, INVERTER_STATE_MAP, ALARM_STATE_MAP)
- Added STATE_ENTITY_MAPPINGS configuration dictionary
- Implemented state translation logic in sensor.py native_value property
- Enhanced mapping generator with icon support and diagnostic entity auto-assignment
- Updated mapping to 258 unique data points

**Full Release Notes**: [v1.0.0-beta.19](docs/releases/v1.0.0-beta.19.md)

**Credits**: Special thanks to
[xreef/ABB_Aurora_Solar_Inverter_Library](https://github.com/xreef/ABB_Aurora_Solar_Inverter_Library) for Aurora
protocol documentation.

## [1.0.0-beta.15] - 2025-11-03

### Fixed

- **Temperature Units**: Changed from "degC" to "°C" for all temperature sensors
- **Temperature Precision**: Changed from 2 decimals to 1 decimal for better readability
- **Timestamp Sensor**: Fixed sys_time sensor to convert Unix timestamp to datetime with HA timezone
  - Now uses `ZoneInfo(hass.config.time_zone)` instead of returning raw integer
  - Fixes `AttributeError: 'int' object has no attribute 'tzinfo'`

### Changed

- **Standardized Energy Point Time Periods** (90+ points):
  - Removed word "counter" from all energy descriptions for conciseness
  - Standardized time period suffixes:
    - "- Total" for cumulative totals
    - "- Lifetime" for lifetime/runtime values (was "Runtime", "lifetime total")
    - "- Week" for weekly periods (was "last week", "last 7 days", "7D")
    - "- Month" for monthly periods (was "last month", "last 30 days", "30D")
    - "- Year" for yearly periods (was "last year", "1Y")
    - "- Today" for daily periods (was "today", "day")
  - Examples:
    - "Export energy counter lifetime total" → "Export energy - Lifetime"
    - "Battery discharge energy last 7 days" → "Battery discharge energy - Week"
    - "Meter active power total" → "Meter active power - Total"

- **Improved Point Descriptions** (20+ points):
  - store_size: "Flash storage used" (improved capitalization)
  - PF: "Power factor" (simplified)
  - PowerPeakToday: "Peak power output today"
  - GlobState: "Global operational state"
  - sys_load: "System load average"
  - Fcc: "Central controller frequency"
  - FRT_state: "Fault Ride Through (FRT) status"
  - ECt/EDt: Added "(CT)"/"(DT)" acronyms
  - ETotalApparent: Removed "in kVAh" (unit shown separately)
  - cosPhi: Display "Power Factor" (removed "Cos φ")
  - mfg_week_year: "Manufacturing Week/Year" (restored prefix)

- **Standardized Phase Naming**: All phase-related points now use A/B/C/N notation (40+ points)
  - Phase voltages: "AC Voltage Phase A-N" (was "Grid voltage phase A (L1) to neutral")
  - Line-to-line: "AC Voltage Phase A-B" (was "AC line-to-line voltage phase A-B (L1-L2)")
  - Currents: "AC Current Phase A" (was "Phase A AC current")
  - Frequency: "AC Frequency Phase A" (was "AC frequency for phase A")
  - Meter: "Meter Power Phase A" (was "Meter active power phase L1")
  - House: "House Power Phase A" (was "House consumption phase L1 power")

- **Removed Redundant Words**: Cleaned up descriptions
  - Removed word "measurement" from descriptions (was "DC current measurement for string 1")
  - Standardized string references to "(String #)" format (was "from MPPT string 1")
  - Fixed "Combined DC input power from all strings" → "Total DC Input Power"

- **Fixed Specific Points**: Corrected inconsistencies
  - GlobalSt: "Global inverter status"
  - logger_loggerId: "Logger ID" (fixed repeated word)
  - InverterSt: Properly capitalized "Inverter Status"
  - free_ram/flash_free: Improved descriptions

**Summary**: 180+ point descriptions improved (70% of all 258 points), focusing on consistency, conciseness, and
professional naming conventions.

[Full release notes](docs/releases/v1.0.0-beta.15.md)

## [1.0.0-beta.14] - 2025-10-31

### Changed

- **Mapping Column Cleanup**: Removed duplicate non-HA-prefixed columns
  - Removed: "Units", "State Class", "Device Class" (kept HA-prefixed versions)
  - Cleaner structure emphasizes these are Home Assistant concepts
  - Zero functional impact (duplicates were never used by code)
  - Excel now 26 columns (down from 29)

- **Updated All Code References**: All scripts and integration code now use HA-prefixed columns
  - `scripts/generate_mapping_excel.py`: Updated headers and data assignments
  - `scripts/analyze_and_deduplicate_mapping.py`: Removed duplicate column references
  - `scripts/vsn_client.py`: Changed .get() calls to HA-prefixed names
  - `mapping_loader.py`: Updated data extraction to use HA-prefixed columns
  - Consistent naming: "HA Unit of Measurement", "HA State Class", "HA Device Class"

- **Regenerated JSON Files**: Mapping JSON now only contains HA-prefixed fields
  - Removed duplicate keys from all 210 entries
  - Smaller file size and cleaner structure
  - Both copies updated (docs/ and custom_components/.../data/)

### Documentation

- **Updated MAPPING_FORMAT.md**: Comprehensive documentation refresh
  - Updated field table with HA-prefixed columns
  - Corrected statistics (210 unique mappings)
  - Updated script references (convert_excel_to_json_v2.py)
  - Added model distribution statistics
  - Updated workflow and maintenance sections

[Full release notes](docs/releases/v1.0.0-beta.14.md)

## [1.0.0-beta.13] - 2025-01-29

### ⚠️ BREAKING CHANGES

- **Complete Restructuring**: Major changes to mapping structure, entity naming, and attributes
  - ALL entity IDs will change again (simplified template without model)
  - Mapping file restructured from 277 to 210 unique points
  - Modern `has_entity_name=True` pattern implemented
  - Rich attributes added to all sensors

### Changed - Phase 1: Mapping File Restructuring

- **Deduplicated Mapping**: Reduced from 277 to 210 unique points (24.2% reduction)
  - Removed duplicate rows for same SunSpec points across multiple models
  - Added model flag columns: M1, M103, M160, M203, M802, M64061, VSN300_Only, VSN700_Only, ABB_Proprietary
  - Each point now has `models` array instead of single model field
  - Generated new Excel structure: `docs/vsn-sunspec-point-mapping-v2.xlsx`

- **Improved Descriptions**: Fixed 31 points with meaningless descriptions
  - Priority fixes: Tc Max/Min, E Ct/Dt, house grid sensors
  - Phase-specific descriptions for L1/L2/L3 variants
  - SunSpec-compliant descriptions for standard models

- **Fixed Categories**: Categorized 23 "Unknown" points
  - Energy counters properly categorized
  - House meters identified
  - System monitoring points grouped

- **Updated Mapping Loader**: Handle new JSON structure with models array
  - `PointMapping.models` now list[str] instead of single string
  - Backward compatible model display (comma-separated)

### Changed - Phase 2: Modern Entity Naming Pattern

- **Simplified Template**: Removed model from entity IDs for cleaner naming
  - Old: `sensor.abb_vsn_rest_inverter_0765433f712345_m103_watts`
  - New: `sensor.abb_vsn_rest_inverter_0765433f712345_ac_power`
  - Template: `sensor.abb_vsn_rest_{device_type}_{serial}_{entity_name}`

- **Modern Naming Pattern**: Implemented `has_entity_name=True`
  - Device name: `abb_vsn_rest_{device_type}_{serial}` (e.g., `abb_vsn_rest_inverter_0765433f712345`)
  - Entity name: Friendly display name (e.g., "AC Power", "DC Current #1")
  - Entity ID: Auto-generated by HA from device + entity name
  - Device card display: Just entity name (no redundant device prefix)

- **Unique ID Format**: Simplified without model
  - Format: `abb_vsn_rest_{device_type}_{serial}_{point_name}`
  - Example: `abb_vsn_rest_inverter_0765433f712345_ac_power`

### Added

- **Comprehensive Sensor Attributes**: Rich metadata for debugging and reference
  - Identity: device_id, device_type, point_name
  - Display names: friendly_name, label
  - VSN API names: vsn300_rest_name, vsn700_rest_name
  - SunSpec info: sunspec_model (comma-separated list), sunspec_name, description
  - Compatibility: vsn300_compatible, vsn700_compatible (boolean flags)
  - Category: inverter, meter, battery, energy counter, etc.
  - Timestamp: last_updated

### Removed

- **Obsolete Helper Functions**:
  - `_determine_model_for_entity_id()` - no longer needed
  - `_build_entity_id()` - replaced by inline construction

### Fixed

- **Beta.11 and Beta.12 Issues**: Both previous attempts at entity ID fixes were flawed
  - Beta.11: `self.entity_id` assignment doesn't work in modern HA
  - Beta.12: `_attr_name` set to template created ugly UI names
  - Beta.13: Correct approach using `has_entity_name=True` with device identifier

### Migration Notes

**From Beta.10, Beta.11, or Beta.12:**

1. **Entity IDs will change completely** - update dashboards/automations
2. **Entity friendly names** now clean and meaningful in device cards
3. **Model information** moved to attributes (`sunspec_model`)
4. **Clean up orphaned entities** after upgrade
5. **No backwards compatibility** - clean break for cleaner architecture

**Expected Results:**

```text
Entity ID: sensor.abb_vsn_rest_inverter_0765433f712345_ac_power
Friendly Name: "abb_vsn_rest_inverter_0765433f712345 AC Power" (auto by HA)
Device Card Shows: "AC Power" (clean, no prefix)
Unique ID: abb_vsn_rest_inverter_0765433f712345_ac_power

Attributes:
  friendly_name: "AC Power"
  sunspec_model: "M103"
  vsn700_rest_name: "Pgrid"
  vsn300_rest_name: "m103_1_W"
  category: "Inverter"
  vsn300_compatible: true
  vsn700_compatible: true
```text

### Technical Details

**Scripts Added:**

- `scripts/analyze_and_deduplicate_mapping.py` - Mapping analysis and deduplication
- `scripts/apply_mapping_fixes.py` - Automated description/category fixes
- `scripts/convert_excel_to_json_v2.py` - Excel→JSON converter for new structure

**Files Modified:**

- `sensor.py` - Complete rewrite of entity naming logic
- `mapping_loader.py` - Handle models array
- `normalizer.py` - Join models for display
- `docs/vsn-sunspec-point-mapping-v2.xlsx` - New mapping structure (210 rows)
- `docs/vsn-sunspec-point-mapping.json` - New JSON format with models arrays

## [1.0.0-beta.12] - 2025-01-29

### ⚠️ WARNING: Known Issue

**This release attempted a different fix but still has issues. Please upgrade to v1.0.0-beta.13.**

### Fixed

- **CRITICAL: Entity ID Generation Fix (Take 2)**: Corrected approach to setting custom entity IDs
  - **Issue:** Beta.11 fix didn't work - entity IDs still showed only point name (e.g., `sensor.dc_current_2`)
  - **Root Cause:** Setting `self.entity_id` directly doesn't work reliably in modern Home Assistant
  - **Correct Fix:** With `has_entity_name=False`, HA slugifies `_attr_name` to create entity_id
  - **Solution:** Set `_attr_name` to the full template string (e.g., `"abb_vsn_rest_inverter_0765433f712345_m160_dc_current_1"`)
  - **Result:** Entity ID now correctly displays as `sensor.abb_vsn_rest_inverter_0765433f712345_m160_dc_current_1`
  - **Friendly Name:** Moved to `extra_state_attributes["friendly_name"]` so users can still see "DC Current #1"

### Changed

- **Entity Display Name**: User-friendly names (e.g., "DC Current #1") now stored in `friendly_name` attribute instead of entity name
  - Entity name now shows full template format (what was intended all along)
  - Access friendly name via `extra_state_attributes["friendly_name"]`

## [1.0.0-beta.11] - 2025-01-29

### ⚠️ WARNING: Known Issue

**This release attempted to fix the entity_id bug but the fix didn't work. Please upgrade to v1.0.0-beta.12.**

### Fixed

- **CRITICAL: Entity ID Generation Bug**: Fixed entity IDs showing only point name instead of full template format
  - **Issue:** Entity IDs displayed as `sensor.dc_current_1` instead of `sensor.abb_vsn_rest_inverter_0765433f712345_m160_dc_current_1`
  - **Root Cause:** Template string was assigned to `_attr_unique_id` (internal registry ID) but not to `entity_id` property
  - **Fix:** Added explicit `self.entity_id = f"sensor.{entity_id}"` assignment in [sensor.py:243](custom_components/abb_fimer_pvi_vsn_rest/sensor.py#L243)
  - **Impact:** This hotfix corrects the beta.10 release which had non-functional entity IDs
  - **Note:** If you installed beta.10, all entities will be recreated with correct IDs after upgrading to beta.11

## [1.0.0-beta.10] - 2025-01-29

### ⚠️ WARNING: Known Issue

**This release has a critical bug where entity IDs only show the point name (e.g., `sensor.dc_current_1`) instead of the full template format. Please upgrade to v1.0.0-beta.11 immediately.**

### ⚠️ BREAKING CHANGES

- **Entity ID Template Redesign**: ALL entity IDs have changed to include full device context
  - **Old format:** `sensor.{serial}_{point}` (e.g., `sensor.0765433f712345_watts`)
  - **New format:** `sensor.abb_vsn_rest_{device_type}_{serial}_{model}_{point}`
  - **Examples:**
    - Inverter M103: `sensor.abb_vsn_rest_inverter_0765433f712345_m103_watts`
    - Inverter M160: `sensor.abb_vsn_rest_inverter_0765433f712345_m160_dc_current_1`
    - Datalogger: `sensor.abb_vsn_rest_datalogger_1100333a161234_vsn300_uptime`
  - **Reason:** Prevents entity ID collisions in multi-device systems, provides clear device identification
  - **Impact:** All existing entities will be recreated with new IDs
  - **Action Required:**
    - Update dashboards, automations, and scripts with new entity IDs
    - Entity history will not be preserved (fresh start)
  - **Note:** Entity friendly names (display names) remain unchanged

### Changed

- **Entity ID Generation**: Implemented dynamic entity ID generation with full device context
  - Added helper functions: `_compact_serial_number()`, `_simplify_device_type()`, `_determine_model_for_entity_id()`, `_build_entity_id()`
  - Serial numbers compacted (dashes/colons removed) and lowercased
  - Device types simplified: `inverter_3phases` → `inverter`, etc.
  - Model determination: SunSpec models (m103, m160) or VSN models (vsn300, vsn700) for VSN-only points
  - Template: `abb_vsn_rest_(device)_(sn)_(model)_(point)`

- **Mapping File Point Names**: Simplified point names to exclude device-specific prefixes
  - Old: `abb_m103_watts`, `abb_m160_dca_1`, `abb_vsn_uptime`
  - New: `watts`, `dc_current_1`, `uptime`
  - Point names now combined with device context at runtime

- **Unique ID Format**: Changed to match new entity ID template for consistency
  - Old: `abb_fimer_pvi_vsn_rest_{device_id}_{old_point_name}`
  - New: `abb_vsn_rest_{device_type}_{device_sn}_{model}_{simplified_point_name}`

### Added

- **Excel to JSON Conversion Script**: Created `scripts/convert_excel_to_json.py`
  - Automated conversion from Excel mapping to JSON format
  - Copies JSON to integration data folder automatically

### Technical Details

- **Files Modified:**
  - `sensor.py` - Added 4 helper functions, updated VSNSensor.__init__() with new entity ID logic
  - `generate_mapping_excel.py` - Updated to generate simplified point names
  - `convert_excel_to_json.py` - New conversion utility
  - All mapping files regenerated with simplified names

- **Code Changes:**
  - +150 lines in sensor.py (helper functions + entity ID logic)
  - ~100 lines modified in generate_mapping_excel.py
  - +70 lines in new convert_excel_to_json.py

- **Ruff Checks:** All passed ✓

## [1.0.0-beta.9] - 2025-01-29

### Fixed

- **STARTUP_MESSAGE Version String**: Fixed hardcoded version string in STARTUP_MESSAGE to use VERSION constant
  - Changed from regular string to f-string with {VERSION} interpolation
  - Startup message now dynamically shows current version instead of hardcoded "1.0.0-beta.8"
  - Commit: [c30e929](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/c30e929)

- **STARTUP_MESSAGE Log Pollution**: Fixed startup message logging on every coordinator poll
  - Added conditional check to log only once per Home Assistant session using hass.data
  - Prevents log pollution during normal operation
  - Uses STARTUP_LOGGED_KEY to track if message has been logged
  - Commit: [c30e929](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/c30e929)

- **Unit Conversion for Leakage Current**: Fixed microampere (uA) unit incompatibility with Home Assistant
  - Converted uA → mA for 4 leakage current sensors
  - Added value conversion in normalizer.py (divide by 1000)
  - Updated mapping files with correct mA units
  - Points fixed: m64061_1_ILeakDcAc, m64061_1_ILeakDcDc, Ileak 1, Ileak 2
  - Commit: [85ae392](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/85ae392)

- **Temperature Scale Factor Correction**: Fixed cabinet temperature showing 244°C instead of ~24°C
  - Added temperature correction for sensors with incorrect scale factor
  - Applies additional ÷10 correction when temp > 70°C
  - Points fixed: m103_1_TmpCab, Temp1
  - Commit: [bac10d1](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/bac10d1)

### Changed

- **Improved Entity Display Names**: Enhanced 19 entity names from cryptic abbreviations to descriptive labels
  - Removed unnecessary model prefixes (M 103, M 64061)
  - Examples: "M 103 1 Hz A" → "Frequency Phase A", "M 103 1 PF A" → "Power Factor Phase A"
  - Prefers user-friendly labels over cryptic abbreviations
  - Commit: [188ac76](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/188ac76)

- **Smart Cross-Reference System**: Added intelligent cross-referencing for VSN300-only points
  - VSN300-only points now borrow descriptions from VSN700 equivalents
  - Improved 7 points including Pin1 → "DC Power #1", Pin2 → "DC Power #2"
  - Build lookup table of VSN700 points with good descriptions
  - Priority 0 cross-reference in description system
  - Commit: [209e2b7](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/209e2b7)

- **Comprehensive Display Precision**: Added appropriate decimal precision for all sensor units
  - 0 decimals: W, Wh, kWh, var, VAR, VAh, s, B, Ω
  - 1 decimal: V, A, mA, %, Ah
  - 2 decimals: Hz, °C, °F, MOhm, MΩ, kΩ
  - Examples: 5.234567890 MOhm → 5.23 MΩ, 1234.567 var → 1235 var
  - Commit: [beb41b5](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/beb41b5)

- **Title Case Consistency**: Applied consistent Title Case to all labels and descriptions
  - Fixed lowercase descriptions starting with lowercase letters
  - Improved 11 VSN300-only and system monitoring point descriptions
  - Examples: "flash free space" → "Flash Free Space", "product number" → "Product Number"
  - Added system monitoring label map with proper casing
  - Commit: [3269a74](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/3269a74)

### Technical Details

- **New Registries**: UA_TO_MA_POINTS, TEMP_CORRECTION_POINTS in normalizer.py
- **New Functions**: build_vsn700_lookup() in generate_mapping_excel.py
- **New Features**: Cross-reference Priority 0, Title Case conversion, STARTUP_LOGGED_KEY
- **Files Modified**: 8 files (const.py, __init__.py, mapping_loader.py, normalizer.py, sensor.py, generate_mapping_excel.py, mapping files)
- **Code Metrics**: +210 lines added, -35 lines removed, net +175 lines
- **Ruff Checks**: All passed ✓

**Full Release Notes:** [docs/releases/v1.0.0-beta.9.md](docs/releases/v1.0.0-beta.9.md)

## [1.0.0-beta.8] - 2025-01-28

### Fixed

- **Mapping Loader Field Name Mismatch**: Fixed critical bug where mapping_loader.py was looking for "HA Entity Name" field but new mapping JSON has "HA Name" field
  - Caused 554 "Row missing HA entity name, skipping" warnings on startup
  - No mapping rows were being loaded, breaking the integration
  - Fixed by updating `mapping_loader.py` to use correct field name "HA Name"
  - Also updated expected fields comment to match new 20-column format
  - Commit: [d156ecc](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/d156ecc)

**⚠️ CRITICAL HOTFIX for v1.0.0-beta.7**

v1.0.0-beta.7 had a critical bug that prevented mapping rows from loading. All users on beta.7 should upgrade to beta.8 immediately.

**Full Release Notes:** Same as [v1.0.0-beta.7](docs/releases/v1.0.0-beta.7.md) with this critical fix applied.

## [1.0.0-beta.7] - 2025-01-28

### Added

- **Enhanced Entity Display Names**: Comprehensive mapping system with HA-specific metadata
  - Added 5 new columns to mapping (15→20 total): HA Display Name, HA Unit of Measurement, HA State Class, HA Device Class, Data Source
  - Implemented 4-tier description priority system (SunSpec Description → VSN Feeds → Enhanced Generation → SunSpec Label)
  - Entity names now human-readable instead of cryptic abbreviations
  - Examples: "Hz" → "Line Frequency", "PF" → "Power Factor", "Mn" → "Manufacturer"
  - Data source tracking for debugging and traceability
  - Commit: [77172a1](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/77172a1)

- **Fast Offline Detection**: Socket connectivity check before HTTP requests
  - Created `abb_fimer_vsn_rest_client/utils.py` with `check_socket_connection()` helper
  - Added socket check to 5 HTTP connection points (auth, discovery, client)
  - Fails fast (milliseconds) when device offline instead of waiting for HTTP timeout (10+ seconds)
  - Reduced network overhead during nighttime operation
  - Improved entity unavailability detection speed (100x faster!)
  - Commit: [eb57fd7](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/eb57fd7)

### Fixed

- **M1 Common Model User-Friendly Names**: M1 diagnostic entities now show user-friendly labels instead of generic SunSpec boilerplate
  - "Mn" → "Manufacturer" (was: "Well known value registered with SunSpec for compliance")
  - "Md" → "Model" (was: "Manufacturer specific value (32 chars)")
  - "SN" → "Serial Number" (was: "Manufacturer specific value (32 chars)")
  - Special handling in `get_description_with_priority()` to detect generic descriptions
  - Commit: [2babbe7](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/2babbe7)

- **Unit Detection Issues**: Fixed multiple sensors missing units of measurement
  - Fixed entity IDs and missing units for sensors
  - Added comprehensive unit detection for all VSN points
  - Properly preserve kW/kWh units from VSN feeds (no conversion - HA supports natively)
  - Fixed `HousePInverter` and `PacStandAlone` ABB Proprietary points to show proper units (W)
  - Commits: [e459ade](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/e459ade),
    [cb84183](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/cb84183),
    [1b66995](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/1b66995),
    [3427585](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/3427585)

### Changed

- **Mapping File Format**: Expanded from 15 to 20 columns
  - Added HA-specific columns for better entity metadata
  - Added data source tracking for debugging
  - Updated mapping files: 277 rows with complete metadata
  - Excel file: `docs/vsn-sunspec-point-mapping.xlsx`
  - JSON file: `docs/vsn-sunspec-point-mapping.json` (195.7 KB)

- **Code Refactoring**: Improved code organization and reusability
  - Refactored `config_flow.py` to use `check_socket_connection()` helper (removed 22 lines of duplicate code)
  - Added `ha_display_name` field to `PointMapping` dataclass
  - Updated sensor platform to use `ha_display_name` instead of `label`

### Development

- **Dependency Update**: Updated pip requirement from <25.3,>=21.0 to >=21.0,<25.4
  - Commit: [7a66c45](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/7a66c45)

- **Code Quality**: Added backup files to .gitignore (*.backup, *.bak, *~)
  - Commit: [dfd459e](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/dfd459e)

**Full Release Notes:** [docs/releases/v1.0.0-beta.7.md](docs/releases/v1.0.0-beta.7.md)

## [1.0.0-beta.6] - 2025-01-27

### Fixed

- **AttributeError in Sensor Initialization**: Fixed AttributeError when accessing `_attr_native_unit_of_measurement` in debug log ([sensor.py:182](custom_components/abb_fimer_pvi_vsn_rest/sensor.py#L182))
  - Error: `'VSNSensor' object has no attribute '__attr_native_unit_of_measurement'`
  - Root cause: Direct attribute access instead of using `getattr()` with default value
  - Fixed by using `getattr(self, "_attr_native_unit_of_measurement", None)` for consistent handling
  - Integration now loads properly without AttributeError
  - Commit: [51f9286](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/51f9286)

- **Ruff Linting (RET505)**: Removed unnecessary `else` after `return` statement ([generate_mapping_excel.py:917](scripts/generate_mapping_excel.py#L917))
  - Simplified code by removing redundant `else` clause
  - GitHub Actions Ruff check now passes
  - Commit: [20a24fd](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/20a24fd)

**Full Release Notes:** [docs/releases/v1.0.0-beta.6.md](docs/releases/v1.0.0-beta.6.md)

## [1.0.0-beta.5] - 2025-01-27

### Added

- **M1 Common Model Points as Diagnostic Entities**: Added SunSpec Common Model (M1) device identification points as diagnostic entities
  - `C_Mn` (Manufacturer) - Device manufacturer name
  - `C_Md` (Model) - Device model identifier
  - `C_Opt` (Options) - Device options/features
  - `C_SN` (Serial Number) - Device serial number
  - `C_Vr` (Version) - Firmware version
  - `C_DA` (Device Address) - Modbus device address
  - These are static metadata fields, excluded from HA Recorder history by default
  - Visible in advanced entity view for troubleshooting

- **VSN System Monitoring Points as Diagnostic Entities**: Added VSN datalogger system diagnostics as diagnostic entities
  - `fw_ver` - VSN firmware version
  - `uptime` - VSN datalogger uptime (seconds)
  - `sys_load` - System load percentage
  - `free_ram` - Available RAM (KB)
  - `flash_free` - Available flash storage (KB)
  - `store_size` - Data store size (KB)
  - Useful for monitoring VSN datalogger health
  - Excluded from HA Recorder history by default

- **Entity Category Support**: Added `entity_category` field to mapping system
  - New "Entity Category" column in Excel mapping file
  - Supports `diagnostic` category for M1 and system monitoring points
  - Integrated throughout mapping pipeline: Excel → JSON → normalizer → sensor platform
  - Diagnostic entities automatically hidden from standard entity lists

### Changed

- **Mapping File Updates**: Updated VSN-SunSpec mapping files with diagnostic points
  - Excel file: 260 → 277 rows (17 new diagnostic points)
  - JSON file: Added `entity_category` field
  - Updated `PointMapping` dataclass with `entity_category: str | None`
  - Updated normalizer to include `entity_category` in normalized points
  - Updated sensor platform to set `EntityCategory.DIAGNOSTIC` when specified

- **Removed Point Filters**: Removed filters that excluded M1 and system monitoring points
  - Previously skipped in `generate_mapping_excel.py` (lines 1311-1323)
  - Now included with `entity_category="diagnostic"`

- **Improved Sensor Labels and Entity IDs**: Enhanced label and entity ID generation for all sensors ([generate_mapping_excel.py:766-918](scripts/generate_mapping_excel.py#L766))
  - **BREAKING CHANGE**: ALL entity IDs updated for consistency and better readability
  - Labels: Replaced poorly formatted "(M103) PhVphBC" format with human-readable names
  - Entity IDs: Generated from human-readable labels with consistent prefixes
  - **Points WITH Model Number** → `abb_{model}_{label_id}`:
    - M103 phase voltages: `abb_m103_phase_voltage_bc` (was `abb_m103_phvphbc`)
    - M103 frequencies: `abb_m103_frequency_phase_a` (was `abb_m103_hza`)
    - M103 peak power: `abb_m103_peak_power_absolute` (was `abb_m103_powerpeakabs`)
    - M64061 states: `abb_m64061_alarm_state` (was `abb_m64061_alarmstate`)
    - M64061 energy: `abb_m64061_daily_energy` (was `abb_m64061_daywh`)
    - M1 Common Model: `abb_m1_mn` (was `abb_mn`)
  - **Points WITHOUT Model Number** → `abb_vsn_{label_id}`:
    - Energy counters: `abb_vsn_e0_energy_yearly` (was `abb_e0_energy_yearly`)
    - System monitoring: `abb_vsn_flash_free` (was `abb_flash_free`)
    - VSN totals: `abb_vsn_e_tot_charge` (was `abb_e_tot_charge`)
  - Enhanced `generate_label_from_name()` function with VSN300-specific patterns
  - Added `generate_entity_id_from_label()` function with `abb_vsn_` prefix for non-model points
  - Fixed M1 Common Model points missing `m1` prefix (early detection at line 1418-1422)
  - Fixed M64061 points using technical names instead of labels (line 1233, 1289)

- **Integration Title Format**: Changed hub/integration title to use parentheses for consistency with device names ([discovery.py:54](custom_components/abb_fimer_pvi_vsn_rest/abb_fimer_vsn_rest_client/discovery.py#L54))
  - Changed from: `VSN300 - 110033-3A16-1234` (hyphen separator)
  - Changed to: `VSN300 (110033-3A16-1234)` (parentheses)
  - Now matches device naming format: `VSN300 (110033-3A16-1234)`, `PVI-10.0-OUTD (076543-3F71-2345)`
  - Provides consistent naming across integration title, datalogger device, and inverter devices

### Fixed

- **VSN Datalogger Device Model**: Fixed datalogger device showing "Model: unknown" in Home Assistant Device Info ([discovery.py:317-319](custom_components/abb_fimer_pvi_vsn_rest/abb_fimer_vsn_rest_client/discovery.py#L317))
  - Root cause: `device_model` was never set for datalogger devices during discovery
  - VSN700: Only checked `device_data.get("device_model")` which returned None
  - VSN300: Explicitly skipped dataloggers with `and not is_datalogger` condition
  - Fix: Set `device_model = vsn_model` for dataloggers ("VSN300" or "VSN700")
  - Device Info now shows proper model: "VSN300" or "VSN700" instead of "unknown"

- **"No mapping found" Warnings Eliminated**: Fixed 12 unmapped point warnings in logs
  - M1 Common Model points no longer generate warnings
  - VSN system monitoring points no longer generate warnings
  - All previously unmapped diagnostic points now properly mapped

- **String Sensor Attributes**: Fixed string sensors being treated as numeric by explicitly setting all attributes to None ([sensor.py:122-168](custom_components/abb_fimer_pvi_vsn_rest/sensor.py#L122))
  - Explicitly set `_attr_device_class = None` for string sensors
  - Explicitly set `_attr_state_class = None` for string sensors
  - Explicitly set `_attr_native_unit_of_measurement = None` for string sensors
  - Refactored to check `is_numeric` once at initialization
  - Numeric sensors: set device_class, state_class, units, precision as available
  - String sensors: ALL numeric attributes explicitly None
  - Prevents HA from inferring numeric type from any attribute
  - Fixes: "Sensor has device class 'None', state class 'None' unit '' ... thus indicating numeric value; however, it has non-numeric value"

## [1.0.0-beta.4] - 2025-10-27

### Fixed

- **Options Flow Crash**: Fixed TypeError when opening integration configuration ([config_flow.py:295](custom_components/abb_fimer_pvi_vsn_rest/config_flow.py#L295))
  - Removed config_entry argument from ABBFimerPVIVSNRestOptionsFlowHandler() instantiation
  - Framework provides config_entry via property, no need to pass as argument
  - Fixes: "TypeError: ABBFimerPVIVSNRestOptionsFlowHandler() takes no arguments"
  - Regression from commit 47c8ead (beta.3) where __init__ was removed but caller wasn't updated
  - Commit: [580b63d](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/580b63d)
- **State Class for String Sensors**: Fixed crash when sensors with string values have state_class set ([sensor.py:132-154](custom_components/abb_fimer_pvi_vsn_rest/sensor.py#L132))
  - Only sets state_class if initial value is numeric (int or float)
  - Prevents ValueError: "sensor has state class 'measurement' thus indicating numeric value; however, it has non-numeric value"
  - Affects sensors like `type`, `sn`, `pn`, `wlan_0_essid`, `wlan_0_ipaddr_local`
  - Logs debug message when skipping state_class for non-numeric values
  - Commit: [6d4588d](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/6d4588d)
- **Device Registration Order**: Fixed device hierarchy registration to ensure datalogger device is created before inverter devices ([sensor.py:38-85](custom_components/abb_fimer_pvi_vsn_rest/sensor.py#L38))
  - Separates datalogger sensors from inverter sensors during creation
  - Adds datalogger sensors first, then inverter sensors
  - Prevents "via_device referencing non-existing device" warning (HA 2025.12)
  - Ensures proper device hierarchy: inverters → datalogger
  - Commit: [306541a](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/306541a)

**Full Release Notes:** [docs/releases/v1.0.0-beta.4.md](docs/releases/v1.0.0-beta.4.md)

**Note:** v1.0.0-beta.3 contained incorrect version strings (showed "1.0.0-beta.2"). This is corrected in v1.0.0-beta.4.

## [1.0.0-beta.3] - 2025-10-27

### Fixed

- **Blocking I/O Operations**: Converted synchronous file I/O to async using `asyncio.to_thread()` to prevent blocking event loop ([mapping_loader.py:127](custom_components/abb_fimer_pvi_vsn_rest/abb_fimer_vsn_rest_client/mapping_loader.py#L127))
  - Added `async_load()` method to `VSNMappingLoader` for deferred async loading
  - Added `async_load()` method to `VSNDataNormalizer` for deferred async loading
  - File operations now run in thread pool using `Path.read_text()` (HA recommended approach)
  - Follows [HA best practices](https://developers.home-assistant.io/docs/asyncio_blocking_operations/#open)
  - Commit: [ab9dc38](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/ab9dc38)
- **OptionsFlow Deprecation**: Removed manual `self.config_entry` assignment in `config_flow.py` to fix HA 2025.12 deprecation warning
  - Removed `__init__` method from OptionsFlowHandler (lines 301-303)
  - Framework now provides `self.config_entry` property automatically
  - Commit: [47c8ead](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/47c8ead)
- **Sensor AttributeError**: Fixed `AttributeError` in sensor debug logging when `device_class` or `state_class` not set
  - Uses `getattr()` with default value instead of direct attribute access
  - Safely handles sensors without device_class or state_class
  - Location: [sensor.py:132-133](custom_components/abb_fimer_pvi_vsn_rest/sensor.py#L132)
  - Commit: [47c8ead](https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/commit/47c8ead)

**Full Release Notes:** [docs/releases/v1.0.0-beta.3.md](docs/releases/v1.0.0-beta.3.md)

### Added

**Discovery Module:**

- Centralized device discovery system (`abb_fimer_vsn_rest_client/discovery.py`)
- Automatic VSN model detection (VSN300/VSN700)
- Complete device metadata extraction (model, manufacturer, firmware, S/N)
- Smart device ID handling:
  - VSN300 datalogger: Extract S/N from `sn` point
  - VSN700 datalogger: Strip colons from MAC address
  - Inverters: Use serial number directly
- `DiscoveredDevice` and `DiscoveryResult` dataclasses

**Device Info Enhancements:**

- Complete Home Assistant device_info implementation with all standard fields
- Device hierarchy using `via_device` (inverters linked to datalogger)
- Proper device naming: "Model (Serial)" format
- Configuration URL for datalogger web interface
- Firmware version extraction from `C_Vr` (inverters) and `fw_ver` (datalogger)
- Hardware version support (when available)

**Mapping and Normalization:**

- VSN-SunSpec point mapping (259 mappings) in JSON format
- Mapping conversion script (`scripts/generate_mapping_json.py`)
- Data normalization in `vsn_client.py` standalone test script
- Normalization loads mapping from GitHub URL on-demand
- Comprehensive documentation for mapping format and normalization
- `docs/DEV_NOTES.md` - Development progress tracking
- `docs/MAPPING_FORMAT.md` - Mapping workflow documentation

**Documentation:**

- Complete README.md with installation, configuration, troubleshooting
- Comprehensive CLAUDE.md developer guidelines
- Architecture documentation with data flow diagrams
- VSN300 vs VSN700 differences documented

**Internationalization:**

- Italian translation (it.json) - Complete translation of all UI strings
- Multi-language support infrastructure
- Automatic language detection based on Home Assistant settings

### Changed

**Integration Architecture:**

- Config flow now uses discovery module for validation
- Coordinator stores discovery result and discovered devices
- Integration setup performs discovery during initialization
- Sensor platform builds device_info from discovery data

**Device Identification:**

- Config entry unique_id based on logger serial number (stable)
- Device identifiers based on serial number or clean MAC
- Entity unique_ids: `{DOMAIN}_{device_id}_{point_name}`

**Device Info Fields:**

- Fixed `sw_version`: Now shows firmware version (was incorrectly showing VSN model)
- Added `serial_number`: Device S/N or clean MAC
- Added `configuration_url`: Datalogger web interface (datalogger only)
- Added `via_device`: Links devices to datalogger

**Testing:**

- `vsn_client.py` now performs 5 tests (added normalization)
- `vsn_client.py` creates up to 4 output files (added normalized JSON)
- Updated `VSN_CLIENT_README.md` with normalization documentation

### Technical Details

**Discovery Implementation:**

- VSN300: Model from `status["keys"]["device.modelDesc"]["value"]`
- VSN700: Model from `livedata["device_model"]`
- Firmware from SunSpec `C_Vr` point (inverters) or `fw_ver` point (datalogger)
- Manufacturer from SunSpec `C_Mn` point

**Normalization Implementation:**

- Mapping format: Dual Excel/JSON workflow (Excel for editing, JSON for runtime)
- Normalization adds HA entity metadata (units, labels, device_class, state_class)
- Graceful degradation when mapping unavailable (requires internet)

**Code Quality Improvements:**

- Type hints on all functions and dataclasses
- Proper async/await patterns throughout
- Comprehensive error handling
- Ruff linting compliance
- Home Assistant best practices

**Additional Fixes:**

- Device naming now includes proper model names instead of generic "VSN Device"
- Entity IDs now use device model in name (e.g., `sensor.pvi_10_0_outd_...`)
- Firmware version in device info (was showing VSN model)
- VSN700 datalogger ID: Strips colons from MAC without underscores
- VSN300 datalogger ID: Uses serial number from `sn` point

## [1.0.0-beta.2] - 2025-10-27

### Fixed (Critical Bug Fixes)

**Authentication Failure (VSN300):**

- Fixed critical parameter order bug in `discovery.py` when calling `get_vsn300_digest_header()`
- Parameters were passed as `(session, base_url, uri, username, password)` instead of correct order
- This caused URI to be used as username, making requests to wrong endpoint (root `/` instead of `/v1/status`)
- Error manifested as "Expected 401 challenge, got 200"
- Fixed in `_fetch_status()` and `_fetch_livedata()` functions
- **Impact:** VSN300 authentication was completely broken in v1.0.0-beta.1

**Mapping File Not Found:**

- Fixed "Mapping file not found: /config/docs/vsn-sunspec-point-mapping.json" error
- Root cause: Mapping file was in repository `docs/` directory, not bundled with integration
- **Solution:** Bundled mapping file in `custom_components/abb_fimer_pvi_vsn_rest/data/`
- Updated `mapping_loader.py` to look in bundled location
- **Impact:** Integration couldn't load at all in v1.0.0-beta.1

### Added

**GitHub Fallback for Mapping File:**

- Added automatic fallback to fetch mapping file from GitHub if local file not found
- Fetches from: `https://raw.githubusercontent.com/.../master/docs/vsn-sunspec-point-mapping.json`
- Caches downloaded file locally for future use
- Provides robustness against missing or corrupted bundled file

**CI/CD Improvements:**

- Fixed release workflow to dynamically discover integration directory name
- No longer hardcoded to legacy repository name
- Added `scripts/test_output_*.json` to `.gitignore`

### Changed

**Documentation:**

- Created comprehensive release notes in `docs/releases/v1.0.0-beta.1.md`
- Updated `docs/releases/README.md` for VSN REST integration

### Migration Notes

**⚠️ CRITICAL UPDATE REQUIRED:**

Users running v1.0.0-beta.1 MUST update to v1.0.0-beta.2. The previous version had critical bugs that prevented:

1. VSN300 authentication from working at all
2. Integration from loading due to missing mapping file

After updating:

1. Restart Home Assistant to load the new code
2. Reconfigure the integration if needed
3. Verify devices are discovered and data is being collected

## [1.0.0-beta.1] - 2025-10-26

### Added (v1.0.0-beta.1)

- Initial beta release
- VSN300/VSN700 REST API client implementation
- HTTP Digest authentication for VSN300 (X-Digest scheme)
- HTTP Basic authentication for VSN700
- Automatic device detection
- Support for `/v1/status`, `/v1/livedata`, and `/v1/feeds` endpoints
- Standalone `vsn_client.py` test script
- Comprehensive test coverage on real VSN300 device
- Config flow with setup, reconfigure, and options
- Coordinator for periodic data polling
- Sensor platform with dynamic entity creation
- Data normalizer with VSN→SunSpec mapping

### Technical (v1.0.0-beta.1)

- REST client with authentication handling
- Exception hierarchy (VSNConnectionError, VSNAuthenticationError, VSNClientError)
- Async/await throughout
- Type hints on all components
- Home Assistant integration framework

---

## Release Notes

### v1.0.0-beta.2 (Unreleased)

**Major Features:**

- Complete device discovery with metadata extraction
- Full Home Assistant device_info implementation
- Proper device hierarchy (via_device)
- Smart device identification for VSN300/VSN700

**Improvements:**

- Better device naming in HA UI
- Firmware version tracking
- Configuration URLs for datalogger
- Centralized discovery logic

**For Users:**

- Devices now show proper names: "PVI-10.0-OUTD (076543-3F71-2345)"
- Device hierarchy shows inverters connected through datalogger
- Firmware versions visible in device info
- Click datalogger device to access web interface

**For Developers:**

- New discovery module for device detection
- Complete device_info implementation example
- Comprehensive documentation updates
- VSN300/VSN700 differences documented

### v1.0.0-beta.1

**Initial Release:**

- Working VSN300/VSN700 REST API integration
- Automatic authentication and device detection
- Basic sensor platform with entity creation
- Standalone test script for debugging

---

[Unreleased]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.1.11...HEAD
[1.1.11]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.1.10...v1.1.11
[1.1.10]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.1.9...v1.1.10
[1.1.9]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.1.8...v1.1.9
[1.1.8]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.1.7...v1.1.8
[1.1.7]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.1.6...v1.1.7
[1.1.6]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.1.5...v1.1.6
[1.1.5]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.29...v1.0.0
[1.0.0-beta.29]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.28...v1.0.0-beta.29
[1.0.0-beta.28]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.27...v1.0.0-beta.28
[1.0.0-beta.27]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.26...v1.0.0-beta.27
[1.0.0-beta.26]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.25...v1.0.0-beta.26
[1.0.0-beta.25]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.24...v1.0.0-beta.25
[1.0.0-beta.24]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.23...v1.0.0-beta.24
[1.0.0-beta.23]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.22...v1.0.0-beta.23
[1.0.0-beta.22]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.21...v1.0.0-beta.22
[1.0.0-beta.21]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.20...v1.0.0-beta.21
[1.0.0-beta.20]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.19...v1.0.0-beta.20
[1.0.0-beta.19]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.15...v1.0.0-beta.19
[1.0.0-beta.15]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.14...v1.0.0-beta.15
[1.0.0-beta.14]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.13...v1.0.0-beta.14
[1.0.0-beta.13]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.12...v1.0.0-beta.13
[1.0.0-beta.12]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.11...v1.0.0-beta.12
[1.0.0-beta.11]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.10...v1.0.0-beta.11
[1.0.0-beta.10]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.9...v1.0.0-beta.10
[1.0.0-beta.9]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.8...v1.0.0-beta.9
[1.0.0-beta.8]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.7...v1.0.0-beta.8
[1.0.0-beta.7]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.6...v1.0.0-beta.7
[1.0.0-beta.6]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.5...v1.0.0-beta.6
[1.0.0-beta.5]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.4...v1.0.0-beta.5
[1.0.0-beta.4]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.3...v1.0.0-beta.4
[1.0.0-beta.3]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.2...v1.0.0-beta.3
[1.0.0-beta.2]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/compare/v1.0.0-beta.1...v1.0.0-beta.2
[1.0.0-beta.1]: https://github.com/alexdelprete/ha-abb-fimer-pvi-vsn-rest/releases/tag/v1.0.0-beta.1

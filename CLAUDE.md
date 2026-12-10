# OpenAlarm - Home Assistant integration

The official [OpenAlarm](https://www.openalarm.io/) integration for Home Assistant,
distributed through HACS. This repository is public: the code, the commit
history, and this file are all part of how OpenAlarm presents itself to the
Home Assistant community. Write everything here to that standard.

## What this is, and deliberately is not

OpenAlarm is the **alerting layer**. When an alarm fires, OpenAlarm decides who
gets told, in what order, until someone acknowledges. This integration exposes
that to Home Assistant - it is **not an alarm system** and must never grow into
one:

- **No arming engine.** No sensor configuration, no entry/exit delay logic, no
  bypass. Panels like [Alarmo](https://github.com/nielsfaber/alarmo) do that
  excellently; OpenAlarm sits underneath them. Shipping arming logic would move
  this project into the alarm-system comparison frame, which is the one frame
  it should never occupy. This is a closed decision - do not reopen it in
  response to feature requests; point them at Alarmo and the blueprint instead.
- The **panel entity is a courtesy control** for users with no panel
  integration at all, and the anchor for voice assistants. It reflects the
  service's real state; it does not decide anything.

## Layout

```
custom_components/openalarm/
  api.py                 thin client; every call carries traceId at debug level
  config_flow.py         key -> validate via describe -> pick location; reauth
  coordinator.py         inventory (describe, 6h) and state (60s) coordinators
  __init__.py            actions, device sync, dynamic mode dropdown options
  alarm_control_panel.py one panel entity per alarm, real state
  services.yaml          static action definitions (options patched at runtime)
  strings.json           source of truth; translations/en.json is a copy of it
  brand/                 icons HACS serves before the brands repo listing
tests/                   pytest, via pytest-homeassistant-custom-component
```

## Conventions

- **Every version bump ships as a GitHub release, in the same change.**
  `hacs.json` sets `hide_default_branch: true`, so HACS never serves `main` -
  it serves the latest tag and nothing else. A `manifest.json` bump without a
  matching `gh release create vX.Y.Z --target main` delivers nothing to anyone;
  1.9.0 was bumped and never tagged on 2026-09-08 and no install could have
  had it. Release notes are one prose paragraph in the user's terms, like
  v1.8.2 and v1.10.0.
- **Versioning is semver in `manifest.json`, bumped on every user-visible
  change**, because the manifest version is the only way to know what is
  running. **Minor** for a
  new capability a user can see or configure (a new action, entity, option, or
  a behaviour they could not get before); **patch** for anything that changes how
  the same capability behaves - a fix, a cadence, a threshold, a guard. The
  state-poll slowdown was a patch (1.8.2), not a minor: nothing new to use.
- **Action ids are noun-first** (`alarm_arm`, `panic_clear`) so they group;
  **labels are verb-first sentence case** ("Arm alarm") because that is Home
  Assistant core's register. Both were checked against core, not assumed.
- **Minimum HA is 2025.3** - `AddConfigEntryEntitiesCallback` does not exist
  before it. Raise the floor rather than importing around it.
- **`strings.json` and `translations/en.json` must stay identical** - edit
  strings.json and copy it over.
- **Verify against core source, not memory.** Every HA API claim in this repo's
  history that was written from memory was wrong at least once; the ones
  checked against `home-assistant/core` at the pinned floor were not.
- Ids from the API are opaque 32-character strings. Never parse them, never
  display them where a configured name exists.
- **The mode vocabulary is closed: `home`, `away`, `night`, `vacation`**
  (2026-09-08, see `reference/architecture/alarm-modes.md`). It is declared once
  in `const.py` as `MODES`; `SERVER_TO_HA`, `MODE_FEATURES` and the
  `services.yaml` selectors all follow it, and the dropdown rebuild filters to
  it so a stale record cannot offer an unarmable option. User-named modes were
  removed - there is no `armed_custom`, and the selectors do not set
  `custom_value`.
- **Vacation is visible in HA and shows as Away in HomeKit, by design.**
  `armed_vacation` is a first-class HA state with its own service and feature
  flag, and core's `homekit/type_security_systems.py` maps it to
  `HK_ALARM_AWAY_ARMED` on the way out; `HK_TO_SERVICE` has no way back, so a
  HomeKit user cannot select it. That is the correct degradation and the reason
  Vacation was acceptable where custom modes were not: `armed_custom_bypass` is
  in **neither** map, so the bridge wrote nothing and the tile went stale.
  **If a fifth mode is ever added, do not map it onto an existing HomeKit state
  to force visibility** - HomeKit has only stay / away / night / disarmed /
  triggered, and any invented mapping lies to every automation reading the
  panel state.

## Commands

```bash
python3 -m venv venv && venv/bin/pip install -r requirements_test.txt
venv/bin/pytest tests -q
```

CI runs the same tests plus `hacs/action` and hassfest on every push. All three
must be green before anything merges or releases.

## House rules

- No inline code comments beyond docstrings that explain *why*.
- No em or en dashes anywhere - use a plain hyphen.
- Commits are authored solely by the repository owner; no AI co-author
  trailers or generated-with footers.
- Commit messages explain why, not what.

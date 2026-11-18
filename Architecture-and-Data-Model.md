# Architecture and Data Model

This page describes the runtime behavior for users who build automations,
debug a plan or contribute to the integration.

## Home Assistant architecture

- Climate Planner uses one local Config Entry. A fixed unique ID prevents
  competing planner instances.
- The Config Entry creates one Home Assistant device per heating plan. Modes
  remain shared planner data; plan and assignment entities belong to the
  corresponding plan device.
- Home Assistant `helpers.storage.Store` persists the planner as versioned JSON
  with atomic writes.
- Every panel write sends a complete snapshot. The backend validates it and
  checks the revision so an older panel cannot silently overwrite a newer
  change.
- Runtime scheduling uses Home Assistant's
  `async_track_point_in_time` for the next relevant activation. There is no
  short-interval polling loop.
- Config-entry unload cancels timers and releases runtime resources. Stored
  data is not silently deleted during unload.

## Persistent planner schema

The current schema is version 1:

```text
Planner
├── schema_version
├── revision
├── modes[]
│   ├── id
│   ├── name
│   ├── target_temperature       # canonical Celsius value
│   ├── priority
│   ├── color?
│   └── icon?
└── schedules[]
    ├── id
    ├── name
    ├── climate_entity_ids[]
    ├── enabled
    └── assignments[]
        ├── id
        ├── mode_id
        ├── enabled
        ├── continuous?
        ├── auto_rules[]?
        └── weekday_rules
            └── weekday -> phases[]
                ├── id
                ├── time                 # HH:mm
                └── target_temperature?  # local Celsius override
```

Mode, schedule, assignment and phase IDs are stable within the stored planner.
When a heating plan is duplicated, the plan, assignment and phase IDs are
regenerated while mode references and values are retained. The duplicate is
paused before it can control the same climate entities as the original.

Older data using a single `climate_entity_id` is migrated to
`climate_entity_ids`. A legacy global mode-enabled value is migrated to the
corresponding assignment-level enabled value.

## Runtime mode selection

For a local, timezone-aware time, the runtime evaluates active rules from the
current day and the previous seven days. It selects matches in this order:

1. higher assignment priority;
2. most recent matching activation when priorities are equal; and
3. stable configuration order as the deterministic tie-breaker.

Only enabled heating plans and enabled mode assignments participate in normal
selection. A continuous assignment ignores its weekday phases and is valid all
day while enabled. Automatic events change the assignment's enabled state.
Manually enabling or pausing the assignment has the same effect as Auto on or
Auto off and is applied immediately; the next automatic event may change it
again. A direct mode activation is a separate temporary selection held in
runtime memory until the next scheduled change and is not saved as a permanent
plan edit.

When a selected mode's activation signature changes, the runtime sends the
target temperature once with `climate.set_temperature`. Multiple climate
entities in one plan receive the same target in one service call. A successful
call updates the separate runtime record containing:

- the last activated mode;
- the assignment and phase IDs;
- the requested target temperature; and
- the activation timestamp.

That runtime record is restored after an integration restart.

## Target reporting and the external marker

The panel keeps three values distinct:

- **Target ↗**: the last target requested by Climate Planner;
- **Target ↘**: the target reported by the climate entity; and
- **Current**: the measured temperature.

The reported target is compared with the last planner request using the
entity's target-temperature step. An old report that was already present just
after activation is not considered external. A later differing report marks
the last activated mode as **external**. This is display-only; there is no
automatic correction loop.

## Schedule preview versus execution

The week view is a configuration preview. It continues to show configured
phases for a paused heating plan, while paused mode assignments remain hidden
from that plan's matching. Runtime execution still respects the plan's enabled
state.

The final phase without a following start is displayed through 24:00. Actual
temperature changes remain driven by configured start times; the preview's
end boundary does not create an additional service call.

## Climate service scope

Climate Planner changes only the target temperature. It does not change HVAC
mode, HVAC action, current temperature, the device's feedback value or any
ioBroker state/device-manager structure. Direct external
`climate.set_temperature` calls do not contain a Climate Planner mode ID and
therefore cannot be attributed to a specific mode.

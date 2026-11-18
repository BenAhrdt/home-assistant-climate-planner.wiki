# Automations and Entities

Climate Planner exposes services and per-plan Home Assistant entities for
automation. All IDs in the examples are placeholders; use the stable IDs from
your planner data.

## Services

### `climate_planner.activate_mode`

Temporarily activate an assigned mode until the next scheduled change. This
also works while automatic evaluation of the heating plan is paused.

```yaml
service: climate_planner.activate_mode
data:
  schedule_id: schedule_living_room
  mode_id: mode_comfort
```

When the same mode is assigned more than once, specify the assignment:

```yaml
service: climate_planner.activate_mode
data:
  schedule_id: schedule_living_room
  mode_id: mode_comfort
  assignment_id: assignment_comfort_weekdays
```

The planner records the mode as the last successfully activated mode after
the target-temperature service call succeeds.

### `climate_planner.clear_override`

Immediately return a plan to automatic schedule evaluation:

```yaml
service: climate_planner.clear_override
data:
  schedule_id: schedule_living_room
```

### Apply matching modes

These services evaluate the currently matching phase and apply its target
temperature. The optional `schedule_id` limits the action to one plan; omit it
to evaluate all heating plans.

```yaml
service: climate_planner.apply_matched
data:
  schedule_id: schedule_living_room
```

The three variants have different enable semantics:

| Service | Heating-plan switch | Assignment switch |
| --- | --- | --- |
| `apply_matched` | ignored | ignored |
| `apply_enabled_matching` | must be enabled | must be enabled |
| `apply_enabled_mode_matching` | ignored | must be enabled |

The matching mode becomes a runtime override and, after a successful target
temperature call, the last-activated mode shown in the panel. The Apply button
also exposes how many target-temperature calls succeeded in its
`last_applied_count` attribute.

## Buttons

Climate Planner creates entities in the Home Assistant device for each
heating plan:

- one activation button for each mode assignment;
- one `Apply matched` button;
- one `Apply enabled matching` button; and
- one `Apply enabled mode matching` button.

Pressing an assignment activation button is equivalent to a temporary
`activate_mode` call. The button attributes include the related `schedule_id`,
`assignment_id` and `mode_id`.

Apply buttons include `schedule_id`, the action name and
`last_applied_count`.

## Switches

Each heating-plan device contains:

- an **Automatic** switch for enabling or pausing the whole plan; and
- one **Automatic** switch per mode assignment.

Turning the plan switch on ends a temporary manual override, evaluates the
phase that is valid now and applies that mode immediately. Turning the plan
switch off pauses automatic execution; the configured phases remain visible in
the week view.

Turning an assignment switch off removes that assignment from normal matching
for this plan only. Turning it on adds it immediately again. This manual
switching has the same effect as the corresponding automatic **Auto off** or
**Auto on** event. For a continuous assignment, the mode is then valid all day;
otherwise its weekday phases still apply. A later automatic event can change the
state again. Other heating plans and the central mode library are not changed.

## Automation patterns

### Activate a mode after an event

```yaml
alias: Warm the nursery after school
trigger:
  - platform: state
    entity_id: binary_sensor.school_day_finished
    to: "on"
action:
  - service: climate_planner.activate_mode
    data:
      schedule_id: schedule_nursery
      mode_id: mode_comfort
mode: single
```

### Return to the timetable

```yaml
alias: Return nursery to schedule
trigger:
  - platform: time
    at: "22:00:00"
action:
  - service: climate_planner.clear_override
    data:
      schedule_id: schedule_nursery
mode: single
```

### Apply all enabled matches

```yaml
alias: Apply all enabled heating plans
trigger:
  - platform: time_pattern
    minutes: "/30"
action:
  - service: climate_planner.apply_enabled_matching
mode: single
```

The last example is technically valid, but a short recurring automation is
usually unnecessary: Climate Planner already schedules the next relevant
activation and does not require short-interval polling.

## What automations do not change

Climate Planner only sends target temperatures with Home Assistant's
`climate.set_temperature` service. It does not set HVAC mode, HVAC action,
current temperature or the device's reported target value. Direct external
temperature changes are shown as **external** when the reported target differs
from the planner's last request.

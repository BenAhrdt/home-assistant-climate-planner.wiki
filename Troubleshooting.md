# Troubleshooting

## The panel is not visible

1. Confirm that **Climate Planner** appears as a loaded Config Entry under
   **Settings → Devices & services**.
2. Restart Home Assistant after installing or updating the integration.
3. Refresh the browser with a hard reload so the versioned panel module is
   fetched again.
4. Check Home Assistant logs for `climate_planner` setup errors.

The integration is local and does not need credentials or a third-party
connection.

## A plan does not change the climate entity

Check all of the following:

- the heating plan is enabled;
- the relevant mode assignment is enabled;
- the weekday phase has a valid start time;
- the selected entity is still a `climate` entity and available; and
- the entity accepts `climate.set_temperature`.

Climate Planner does not set HVAC mode. A thermostat may therefore remain in a
device-specific HVAC state while its target temperature changes.

Use the plan's **Apply matched** button or the corresponding service to test a
match explicitly. The Apply button's `last_applied_count` attribute reports
how many target-temperature calls succeeded.

## The card still shows an old mode

The card intentionally shows the last mode successfully activated by Climate
Planner, not merely the mode that would currently match. The record is updated
only after the target-temperature service call succeeds and is restored after
an integration restart.

If a plan was just enabled, Climate Planner evaluates the mode valid at the
current time and applies it immediately. If no valid enabled assignment exists,
there is no mode to activate.

## The card shows `external`

`external` means that the climate entity later reported a target different from
the last target requested by Climate Planner, after the planner activation.
It does not mean that the mode was activated outside the integration. An old
device report that had not caught up immediately after activation is ignored.

The marker is informational and does not trigger automatic re-application.

## A phase cannot be moved

- Open the plan with **Open details**; the normal card itself is not the week
  timeline.
- Use the visible start-time handle at the boundary. The handle belongs to the
  mode below the line and changes that mode's start time.
- Use a 15-minute grid position. The next phase limits the latest valid start.
- Hard-refresh the browser after an update to ensure the latest panel module is
  loaded.

Dragging the body of a phase moves the phase while preserving its duration.
The start handle is the control for moving only the following mode's start.

## A duplicate is paused

That is intentional. A duplicated heating plan starts disabled so it cannot
immediately control the same climate entities as its source. Enable it only
after reviewing its assignments and phases.

## A mode is missing from the plan

Check the assignment's play/pause state. A paused assignment remains in the
plan configuration but is excluded from normal matching and direct quick-mode
selection. The central mode library and other plans are unaffected.

## Changes are rejected or the panel reloads

Climate Planner validates complete snapshots and uses a revision number to
prevent stale panels from overwriting newer changes. If another browser tab or
automation changed the planner, reload the panel and repeat the edit.

Do not edit Home Assistant's storage files while Home Assistant is running.
Use a normal Home Assistant backup before making storage-level recovery
changes.

## Getting useful logs

Enable debug logging temporarily for the integration in Home Assistant and
reproduce the problem. Include the error text, the affected plan and the
relevant entity availability in an issue. Never include access tokens,
passwords or private Home Assistant URLs.

Report reproducible problems in the
[GitHub issue tracker](https://github.com/BenAhrdt/home-assistant-climate-planner/issues).

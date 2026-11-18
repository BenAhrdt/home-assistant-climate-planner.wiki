# Climate Planner

Climate Planner is a local Home Assistant custom integration for time-based
heating plans. It lets you maintain a reusable library of heating modes and
apply those modes to one or more Home Assistant `climate` entities on a weekly
schedule.

The integration does not require an external service, cloud account or
credentials. It only uses Home Assistant's authenticated frontend/WebSocket
connection and the `climate.set_temperature` service.

## Start here

1. Read [[Installation]] to install and configure the integration.
2. Follow [[User Guide]] to create modes, heating plans and weekly phases.
3. Use [[Automations and Entities]] for service calls, switches and buttons.
4. Use [[Calendar Event Blueprint]] for filtered calendar-event automations.
5. Read [[Architecture and Data Model]] when you need the exact runtime and
   persistence semantics.
6. See [[Troubleshooting]] for common setup and runtime problems.

## Main concepts

- **Mode**: a reusable name, target temperature, priority, color and optional
  icon.
- **Heating plan**: a named plan linked to one or more `climate` entities.
- **Mode assignment**: a mode enabled or paused within one heating plan.
- **Phase**: a weekday-specific start time for an assigned mode. A phase has
  no independent end time; it ends when the next phase starts.
- **Continuous assignment**: an assignment that ignores weekday phases and is
  valid all day while enabled.

## Important behavior

- The last mode successfully activated by Climate Planner is shown on each
  heating-plan card and is persisted across integration restarts.
- `Target ↗` is the last target requested by Climate Planner, `Target ↘` is
  the target reported by the climate device, and `Current` is the measured
  temperature.
- A temporary manual mode selection lasts until the next scheduled change.
- Manually enabling or pausing an assignment has the same effect as automatic
  Auto-on or Auto-off evaluation; continuous assignments are valid all day
  while enabled.
- The integration never changes HVAC mode, HVAC action or device operating
  state, and it does not run a feedback-control loop.

## Project links

- [Source code](https://github.com/BenAhrdt/home-assistant-climate-planner)
- [Issues](https://github.com/BenAhrdt/home-assistant-climate-planner/issues)
- [Releases](https://github.com/BenAhrdt/home-assistant-climate-planner/releases)

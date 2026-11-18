# Calendar Event Blueprint

The repository provides a reusable Home Assistant automation blueprint for
calendar events:

[`Blueprint/calendar_event_filter.yaml`](https://github.com/BenAhrdt/home-assistant-climate-planner/blob/main/Blueprint/calendar_event_filter.yaml)

It monitors one or more Home Assistant `calendar` entities and compares the
event title (`summary`) with a configurable filter. Separate action sequences
can be configured for a matching event and for the point at which the matching
period ends.

## Install the blueprint

### Import into Home Assistant

[Import Calendar Event Blueprint](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FBenAhrdt%2Fhome-assistant-climate-planner%2Fmain%2FBlueprint%2Fcalendar_event_filter.yaml)

Alternatively, copy the YAML file to:

```text
/config/blueprints/automation/climate_planner/calendar_event_filter.yaml
```

Then open **Settings → Automations & scenes → Blueprints** and create an
automation from **Kalenderereignis mit Textfilter**.

## Configure the blueprint

The blueprint provides the following inputs:

- one or more calendar entities;
- a filter text;
- either **Contains** or **Exact** matching;
- the event point and offset for **Matched**;
- actions for **Matched**;
- the event point and offset for **No longer matched**; and
- actions for **No longer matched**.

Matching is case-insensitive and applies to the event title only. An empty
filter intentionally matches nothing.

The two timing sections are independent. Each uses the Home Assistant duration
selector, so the offset can be configured before or after the event point in
seconds, minutes, hours or days.

## Example: vacation calendar event

For an event whose title contains `Urlaub`:

1. Select the calendar or calendars to monitor.
2. Enter `Urlaub` as the filter text.
3. Select **Contains**.
4. Set **Matched** to **At start**, with an offset of **4 hours before**.
5. Add an action that turns the desired entity on.
6. Set **No longer matched** to **At end**, with an offset of **2 days before**.
7. Add an action that turns the desired entity off.

This turns the entity on four hours before the matching event starts and turns
it off two days before the scheduled end of that event.

## Important behavior

- The blueprint only reads calendar events. It does not create or modify
  events, so it is suitable for a read-only iCal calendar.
- **No longer matched** normally means the configured event end (or other
  configured event point) is reached. Deleting an event early from the
  external iCal source does not automatically create a normal calendar-end
  trigger. Detecting deletions requires separate polling and state tracking.
- If the no-longer-matched offset occurs before the matched offset, the actions
  run in that actual chronological order. Choose offsets that fit the event's
  duration.
- The automation uses `queued` mode so simultaneous calendar events are not
  discarded while actions are running.
- Home Assistant refreshes calendars periodically rather than continuously;
  allow enough time for the calendar integration to see an event before
  testing its trigger.

See the official Home Assistant documentation for [calendar triggers](https://www.home-assistant.io/integrations/calendar),
[calendar trigger data](https://www.home-assistant.io/docs/automation/trigger-data/)
and [blueprint selectors](https://www.home-assistant.io/docs/blueprint/selectors/).

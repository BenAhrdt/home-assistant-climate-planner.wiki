# Calendar event filter and actions

This blueprint is trigger-based. It watches one or more Home Assistant
calendar entities, compares each event title with one or more configurable filters and
executes separate action sequences when the filter matches and when the
matching period ends.

It is suitable for read-only iCal calendars because it only reads calendar
events. It does not create, edit or delete appointments.

## Requirements

- Home Assistant 2026.2 or later, providing the current
  `calendar.event_started` and `calendar.event_ended` triggers. If the
  purpose-specific triggers are still listed under **Settings → System →
  Labs**, enable them there.
- One or more calendar entities exposed as `calendar.*` in Home Assistant.
- The calendar integration must provide the event title (`summary`), start and
  end values.
- The filter is applied to the event title. Descriptions and locations are not
  searched by this blueprint.

## Step-by-step setup

### 1. Check the calendar entities

Open **Settings → Devices & services → Entities** and confirm that the
calendar or calendars you want to use are available as `calendar.*` entities.
The same calendars should also be visible in the Home Assistant calendar
dashboard.

### 2. Import the blueprint

Use the import button below, then create an automation from the blueprint.

### 3. Configure the calendar and filter

Select one or more calendar entities. Add one or more filter texts and choose
whether one or all of them must match. Then choose one of the two comparisons:

| Setting | Purpose |
| --- | --- |
| Filter texts | Texts searched in the event title; use **Add another filter text** for additional values |
| Filter logic | **One text filter must match (OR)** or **All text filters must match (AND)** |
| Contains | Matches titles such as `Familienurlaub` when the filter is `Urlaub` |
| Exact | Matches only a title equal to the filter text |

Matching is case-insensitive and applies to every entered filter text. Empty
filter values are ignored. Leave all filter texts empty to match every calendar
event.

### 4. Configure the “Matched” branch

Choose whether the automation should use the event **start** or **end** as its
reference point. Then choose whether it should run before or after that point
and enter the duration in seconds, minutes, hours or days.

Under **Actions when matched**, configure the actions in the normal Home
Assistant automation editor.

### 5. Configure the “No longer matched” branch

The second timing section is independent from the first one. It can therefore
use a different event point and offset.

Under **Actions when no longer matched**, configure the actions that should run
when the matching period ends.

### 6. Check the first run

Open the automation's **Traces** after a real calendar trigger. The trace shows
the matched event and the action sequence that was selected.

## Blueprint import link

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FBenAhrdt%2Fhome-assistant-climate-planner%2Fmain%2FBlueprint%2Fcalendar_event_filter.yaml%3Fversion%3D40ddcf1)

Alternatively, open **Settings → Automations & scenes → Blueprints → Import
blueprint** and enter:

```text
https://raw.githubusercontent.com/BenAhrdt/home-assistant-climate-planner/main/Blueprint/calendar_event_filter.yaml?version=40ddcf1
```

The current title is **Kalenderereignis mit Textfilter** (“Calendar event with
text filter”).

## Example: vacation calendar event

For an event whose title contains `Urlaub`, configure:

| Branch | Event point | Offset | Example action |
| --- | --- | --- | --- |
| Matched | Start | 4 hours before | Turn entity `xy` on |
| No longer matched | End | 2 days before | Turn entity `xy` off |

This turns the entity on four hours before the matching event starts and turns
it off two days before the scheduled end of that event.

The two offsets must fit the event duration. If the “no longer matched” time is
chronologically earlier than the “matched” time, Home Assistant executes the
actions in that actual order.

## How it works

1. Home Assistant fires a `calendar.event_started` or
   `calendar.event_ended` trigger for the selected calendar entities.
2. The blueprint reads `trigger.calendar_event.summary`.
3. It compares the title using the selected exact or contains mode.
4. The matching branch runs its configured actions when its trigger reacts.
5. The no-longer-matched branch runs its configured actions when its trigger
   reacts.

The automation uses `queued` mode so simultaneous calendar events are not
discarded while an action sequence is running.

## Monitoring and troubleshooting

Open the automation's **Traces** to inspect the trigger and event data. Test
with a real calendar trigger; manually running the automation does not provide
`trigger.calendar_event` data.

Home Assistant refreshes calendars periodically rather than continuously. When
testing, allow enough time for the calendar integration to read the event and
avoid scheduling a test event only a few minutes in the future.

If an event is deleted early from the external iCal source, that deletion does
not automatically create a normal calendar-end trigger. Detecting early
deletions requires separate polling and state tracking.

## Updating an existing blueprint

An existing automation keeps its previous behavior after the blueprint is
updated. Re-import the blueprint from the link above to receive a newer
version. Back up local blueprint modifications first, since re-importing
overwrites the blueprint file.

Updating the Climate Planner integration does not automatically update an
already imported blueprint; re-import it when a newer repository version
changes the blueprint.

See the official Home Assistant documentation for [calendar triggers](https://www.home-assistant.io/integrations/calendar),
[calendar trigger data](https://www.home-assistant.io/docs/automation/trigger-data/)
and [blueprint selectors](https://www.home-assistant.io/docs/blueprint/selectors/).

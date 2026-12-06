# User Guide

## The overview

The Climate Planner panel has three areas:

1. **Mode library**: the reusable modes available to all heating plans.
2. **Heating plans**: the plans, their climate entities, assignments and
   quick activation buttons.
3. **Week view**: the detailed timeline for the heating plan selected with
   **Open details**.

Only **Open details** opens the week view. The rest of a heating-plan card is
not a navigation target, so play/pause, duplicate, edit and delete buttons can
be used without accidentally opening the details view.

Each heating-plan card shows the next effective transition under **Next
change**. The mode that will apply at that time appears directly below the
timestamp without a second label.

## Create a mode

Choose **Add mode** and provide:

- a name;
- the target temperature;
- an optional priority. Higher numbers win only when the modes are both
  valid at the same time;
- an optional color; and
- an optional Home Assistant icon.

Modes are stored once in the central library. Editing a mode updates every
assignment that references its stable mode ID.

## Create a heating plan

Choose **Add heating plan** and provide a name. Select one or more `climate`
entities with the normal Home Assistant entity picker. The picker keeps the
provider integration, area and device visible, which helps distinguish
similarly named thermostats. Only selected entities are shown after saving.

All selected entities receive the same target temperature when the plan
activates a mode.

## Assign modes

Drag a mode from the library onto a heating-plan card, or use **Add mode** in
the plan editor. A mode assignment can be enabled or paused independently in
each heating plan. Pausing an assignment does not change the mode in the
central library or in other plans.

The play/pause control on an assignment controls whether that assignment is
considered by normal schedule evaluation. A direct activation button can still
activate a paused assignment manually.

When **Ignore weekdays and daily times for this mode assignment** is enabled,
an enabled assignment is valid for the whole day and participates in priority
selection regardless of its stored weekday phases. Manually turning the
assignment on or off has the same immediate effect as **Auto on** or **Auto
off**. A later automatic event can change the assignment state again. Without
this option, the weekday phase remains an additional time condition.

## Automatic rules and priorities

An automatic rule enables or disables a mode assignment for a date or a
recurring occasion. The assignment's daily phase time is an additional
condition: the mode affects the temperature on that day only after the
configured phase start has been reached. Use **00:00** when the mode should
take effect immediately after **Auto on**.

Priority is not an on switch and it does not replace a time. It only resolves
an overlap between modes that are already valid. The mode with the higher
number wins; if priorities are equal, the most recent matching phase wins.

Example:

- Normal mode: 21 °C, priority 0, daily phase at 06:00.
- Birthday mode: 22 °C, priority 10, daily phase at 07:00.
- Birthday rule: **Auto on** on the birthday and **Auto off** at 21:30.

The normal mode remains at 21 °C until 07:00. From 07:00 until **Auto off**,
the birthday mode wins with 22 °C. After **Auto off**, the normal mode takes
over again. If the birthday mode should start immediately with Auto on, set
its daily phase to 00:00.

For an annual birthday, choose **Cyclic** and **Yearly**, enter the first
occurrence as the start date, and leave the end date empty for an unlimited
annual recurrence. Configure both **Auto on** and **Auto off** when the mode
should apply only during a defined part of the day.

For a continuous assignment, enable the ignore-weekday-times option instead of
using a weekday phase as the second boundary. The assignment then remains
valid all day while enabled. The assignment switch is deliberately equivalent
to an automatic state change: manually enabling it can temporarily override a
current Auto-off state until the next automatic event, and manually disabling
it immediately removes it from normal matching.

The explicit **Apply matched** action is a manual operation. It applies the
currently matching mode, including the daily phase-time condition, while
ignoring enable switches; **Apply enabled matching** also requires the heating
plan and assignment to be enabled.

## Duplicate a heating plan

Use the duplicate icon in the upper-right controls of a heating-plan card. A
duplicate includes:

- the selected climate entities;
- all mode assignments;
- weekday rules and phases; and
- local phase temperature overrides.

The duplicate receives new stable IDs, is named `<original> (Copy)` and starts
paused. This prevents the copy from immediately controlling the same climate
entities as the original.

## Configure weekly phases

Open **Details** for a plan. A phase is a mode start time on one weekday. The
end of a phase is not stored separately: it is the start of the next phase,
or 24:00 for the final phase of the day.

### Move a transition

The visible time handle at the boundary belongs to the mode below it. Dragging
that handle changes the start time of the lower mode in 15-minute increments.
The lower mode cannot be moved into the preceding mode or past the next mode;
at least 15 minutes remain between adjacent starts.

This is intentionally a start-time operation, not an independent end-time
operation.

### Move an entire phase

Dragging the body of a phase moves its start while preserving its existing
duration. The following boundary is moved with it when appropriate. Use the
start handle when only the next transition should change.

New phase entries use an eight-hour duration as a guideline. The final phase
of a day extends to 24:00 in the preview.

### Add and edit phases

Click **Add phase** or drag a mode to a day and time. Before saving, each rule
must have a weekday and a valid `HH:mm` time. A phase may override the mode's
temperature locally; without an override it inherits the mode temperature.

Clicking a phase opens its editor. The global mode remains unchanged when a
local phase override is edited.

### Duplicate a phase

The duplicate icon on a phase creates a copy one hour before the selected
phase, keeping its mode and local temperature. When that time crosses midnight,
the copy is placed on the previous weekday. If the calculated start is already
occupied, choose another time in the dialog. Duplicate start times are not
allowed.

You can also hold Alt/Option (or Ctrl/Cmd) while dragging a phase to copy it to
another weekday or time.

## Activate modes directly

Each plan card lists its assigned modes. Clicking a mode activates it
temporarily for the plan's climate entities. The manual selection has priority
until the next scheduled change, when automatic evaluation resumes.

The card shows the last mode successfully activated by Climate Planner, not
merely the currently matching rule. This record is restored after an
integration restart.

## Read target and current temperatures

For every selected climate entity, the card shows:

- **Target ↗**: the last target requested by Climate Planner;
- **Target ↘**: the target temperature reported by the climate entity; and
- **Current**: the measured current temperature.

If the reported target later differs from the last planner request, the last
activated mode is marked **external**. The comparison respects the climate
entity's target-temperature step. An old device report that was already
present immediately after activation is not treated as an external change.

The external marker is informational. Climate Planner does not continuously
re-apply the target and does not implement a feedback controller.

## Units and priorities

Temperatures are stored internally in degrees Celsius. The panel displays and
accepts the unit configured in Home Assistant, including Fahrenheit. Higher
priority values win when multiple enabled assignments match at the same time.
Equal priorities are resolved by the most recent matching activation and then
by the stable configuration order.

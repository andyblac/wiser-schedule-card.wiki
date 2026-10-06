# Wiser Schedule Card

Wiser Schedule Card provides a Home Assistant interface for viewing, assigning, importing, exporting, and editing schedules supplied by the Wiser integration.

The card is installed and updated by [wiserHomeAssistantPlatform](https://github.com/asantaga/wiserHomeAssistantPlatform). Add **Wiser Schedule Card** from the dashboard card picker, then select the Wiser hub in the visual editor.

## Schedules and Overview

The top navigation switches between two views:

- **Schedules** groups schedules by type: Heating, Hot water, Lighting, Shutters, and On/Off.
- **Overview** groups rooms and devices by type and shows their assigned schedules and upcoming changes.

Installations with multiple Wiser hubs use a separate tab for each configured hub.

Open a schedule from the Schedules view to inspect its weekly timeline and assigned rooms or devices. Open a room or device from Overview to choose a compatible schedule and edit it without leaving that room or device.

Changing the schedule in a room or device chooser does not apply it immediately. Use **Save** to confirm the assignment.

## Schedule toolbar

The detail toolbar stays in the same position while viewing and editing. Buttons that cannot currently be used remain visible but dimmed.

From left to right, the toolbar can contain:

- **Back** — returns to the previous screen. While editing, it cancels the current edits.
- **Export** — downloads the selected schedule as JSON.
- **Import** — loads a compatible JSON export as an editable draft.
- **Undo / Redo** — step through changes made during the current editing session.
- **Edit** — opens the timeline editor.
- **Copy** — duplicates the schedule.
- **Trash** — deletes the schedule while viewing, or deletes the selected period while editing.
- **Plus** — creates a schedule while viewing a room or device, or adds a period while editing.

Undo and redo history is limited to the current editing session. Saving or cancelling clears it.

## Editing periods

Select a period on the weekly timeline to edit it. The selected-period panel shows its start and end time and the controls appropriate to that schedule type:

- Heating schedules use a temperature slider.
- Lighting and shutter schedules use a level slider.
- On/Off schedules use state buttons.
- Supported schedule types can use fixed, Sunrise, or Sunset boundaries.

Drag either boundary handle to resize a period. Drag the period itself left or right to move it while preserving its duration. Drag a period to another day to copy it; a preview follows the pointer and shows the destination before it is dropped.

When a period is selected, toolbar **Plus** splits or adds a period and toolbar **Trash** removes it. Copy-day buttons can copy the selected day to another day, weekdays, the weekend, or the full week.

Sunrise and Sunset boundaries are marked with sun and moon icons on the normal timeline. Their clock times are resolved from Home Assistant's location data and are preserved as special times when schedules are exported and imported.

## Editing context

The editor uses the same timeline and period controls whether it is opened from Schedules or from a room/device. Screen-specific controls remain in place so editing does not appear as a separate screen:

- Assigned rooms/devices remain visible but dimmed while a schedule is being edited.
- A room or device schedule chooser remains visible but disabled while editing.
- The Selected period panel remains visible but dimmed until a period is selected.
- The toolbar and timeline keep their positions when edit mode starts.
- Navigation keeps the card visible and preserves its height, preventing the dashboard from jumping when opening or closing a schedule.
- The schedule name remains editable in the header.

Use **Save** to apply the draft or **Cancel** (including toolbar Back) to discard it.

## Import and export

The Schedules view has an **Export all schedules** button beside Plus. It downloads a ZIP containing one JSON file per schedule. Filenames include the schedule type so schedules with the same name remain distinguishable.

The schedule detail toolbar exports or imports one schedule. Import validates the file type and schedule compatibility, then opens the result as a draft. Nothing is sent to the hub until Save is pressed. The current schedule identity and assignments are retained.

## Mobile layout

On narrow screens:

- Toolbar icons remain on one row.
- The selected-period panel uses the available width.
- Redundant labels such as Temperature and Level are hidden to leave more room for controls.
- The Fixed / Sunrise / Sunset selector spans the editor width.
- Copy-day actions wrap into touch-friendly rows.

## Permissions

Display-only mode hides editing actions. The optional admin-only setting limits schedule management to Home Assistant administrators. Home Assistant and the Wiser integration remain responsible for authorising service calls.

## Development builds

For development testing, run:

```sh
npm ci
npm run build:dev
```

Copy `dist/wiser-schedule-card.js` over the integration's `config/custom_components/wiser/frontend/wiser-schedule-card.js`, then reload the Wiser integration or restart Home Assistant. The integration detects the embedded development version and updates the existing dashboard resource automatically.

See the [repository README](https://github.com/andyblac/wiser-schedule-card#readme) for configuration and contributor commands.

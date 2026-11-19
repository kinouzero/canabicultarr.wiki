# Plants and strains

A strain stores shared descriptive information and defaults. A plant tracks one individual of that strain throughout its life, with its own location, dates, actions, attachments and history.

## Create a strain

Open **Culture → Strains** and use the plus button. Enter its name and available descriptive information, including genetics/classification and theoretical yield in **g/m²**. These are descriptive values; theoretical yield is separate from actual recorded harvest weights. Link an inventory item of type **Seeds** when tracking seed stock. Only compatible seed items appear in that selector.

Set stage-duration and flush overrides where the strain differs from global defaults. Blank overrides inherit the defaults. Duration controls accept days or weeks independently; the database stores whole days. Strain flowering summaries display weeks.

![Strain list with genetics, duration and stock information](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/strains.png)

Open the strain record to inspect its details and gallery. Use the create-plant action to preselect that strain. Search and sort can help find records by name, seed stock or theoretical yield.

![Strain details and shared defaults](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/strain-record.png)

## Create and locate a plant

Use the plus button on the Dashboard or Plants page, or create from a strain. Choose the strain and location using inline selectors; locations show the site/room/zone hierarchy. A zone is optional. Give the plant an optional display name. Its UUID reference remains its identity.

The plant editor has three tabs: **General** for identity, strain and location; **Hardware** for device associations and summary channels; and **Notes** for free text. Switching tabs preserves changes. Save applies the whole form, and validation opens the tab containing an invalid field.

Create an awaiting-sowing plant when tracking has not begun. Start it with the sowing action when appropriate; do not invent a past start date. Duration defaults are captured for that plant, so changing a global default does not silently rewrite existing deadlines.

![Plant list with filters and view controls](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/plants.png)

## Read a plant record

Click a plant to open its detail dialog. The header groups stage, genetics, strain and age tags. Summary tiles show known sowing and stage dates, the expected stage end, the current pot and harvest weight where applicable. Unknown dates are omitted. Click the strain tag on a card, table row or plant record to open its complete record in another dialog. Closing it returns to the plant workspace. The record combines its own photos with inherited strain photos. The photo control sits on the primary image; see [files and photos](https://github.com/kinouzero/canabicultarr/wiki/documents).

Measurements from linked hardware can appear in the summary and details. In the plant editor, the Hardware tab groups summary channels by device and shows the measurement type, unit, latest plant reading and its date when available. Manual selection controls which channels appear on the summary. On the card, expand the other-channel count to reveal more. Selected channels remain visible with a “No measurement” state until a usable observation is attributed to the plant. Observations made before the hardware was linked are not reassigned to the plant. The detailed record shows all linked channels, regardless of the summary selection. A recent reading has a green check beside its date; a warning indicates an older reading. Click a reading to inspect its history.

**Strain and durations**, **Linked hardware** and **Plant history** can be expanded independently. History is newest first and retains action dates, comments, transitions and accessible attachments. Notes support visual editing and Markdown, with formatted display.

![Plant record with care actions, upcoming work and collapsible sections](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/plant-record.png)

## Record watering

Click Watering. Choose with or without fertilizer, confirm occurrence time and water volume, and add a comment or attachments if needed. Stage settings prefill water volume; configured products and active dosage periods prefill fertilizer quantities. You can correct the proposal before saving. A product's dose per liter multiplied by water volume determines consumption in its stock unit.

![Watering form with explicit fertilizer choice](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/watering.png)

Saving records the event and applicable stock movements together. Insufficient stock prevents the operation. Recording without fertilizer does not consume fertilizer. The next-watering indication follows the recorded choice and configured flush window; flush suppresses fertilizer suggestions. No watering or maintenance control is offered for stages that disable it.

A watering reminder uses the location's configured delay, initially three days. When an exploitable recent substrate-moisture reading is linked, it takes priority: low moisture can trigger the reminder early, and sufficient moisture suppresses a delay-only reminder. The initial threshold is 35%. Without an exploitable reading, elapsed time is the fallback. Configure these values for your installation.

## Record maintenance and progression

Maintenance offers built-in and reusable custom types, including a free-entry option. Add the occurrence date, comment and files, then save. Manage reusable types in Settings → Templates and types.

Watering, maintenance, and lifecycle dialogs organize the form into Action, Comment, and Attachments tabs. Save submits the entire draft, and validation opens the tab that needs attention. Use a lifecycle action to change stages. For repotting and other actions with inventory settings, the Stock tab separates substrate quantities and sources from the choice of a new pot and what to do with the previous one. Enter harvest weight when required to start maturation. Archiving is an explicit action. Delete is a separate permanent operation; review its confirmation carefully.

The available actions and destinations come from the [configured lifecycle](https://github.com/kinouzero/canabicultarr/wiki/lifecycle). Weeks advance with time, while actions confirm actual stage changes. Changing a plant's strain requires an explanation and preserves history.

# Hardware and measurements

Open **Monitoring → Hardware** to find a device. Open **Monitoring → Measurements** to see what it reported.

For example, one thermometer can report both temperature and battery level. That is **one device** with **two channels**. A **reading** is a value and the time it was measured.

![Hardware list with categories and assignment summaries](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/hardware.png)

## Measure light live

Open **Tools → Light** on your phone. The reading updates as you move.

- **Ambient light sensor** shows illuminance in lux (lx) directly when your browser can access the sensor. Keep the sensor uncovered. Accuracy depends on your phone.
- **Camera** starts if the sensor is unavailable. Use HTTPS and allow camera access. Aim the center square at the same matte white surface each time. The percentage shows image brightness. Automatic exposure can hide changes in the actual light level.

To estimate lux from the camera, hold a light meter at the same spot. Tap **Calibrate** next to **Illuminance** and enter the meter reading. The app uses the signal captured when you tapped the button, so you can move your phone to type.

For **PPFD**, tap its own **Calibrate** button and enter a reading from a quantum meter in µmol/m²/s. Recalibrate when the light spectrum changes. If the camera image is too dark or overexposed, estimates pause until the image is usable again.

The tool processes readings locally. Stopping, changing sources, or leaving the page clears your readings and references.

## Add hardware and channels

1. If your device is already in Home Assistant or Homebridge, [import it](https://github.com/kinouzero/canabicultarr/wiki/integrations) first. Import creates the device and its channels for you.
2. Otherwise, add the device under **Hardware**. Choose its category, name, and status. You can list ordinary equipment without connecting it.
3. For each value you want to collect manually through a source, add a channel with its type, unit, and how often the device should report.
4. Assign the device to a location or plant. All its channels follow that assignment. Moving it leaves earlier readings with their original location.

## Choose and order channels on a plant

On **Dashboard** or **Culture → Plants**, select the gear beside **Channels** on a plant card. In the table, use the gear in the **Measurements** column. The gear appears when you can edit the plant and it has linked channels. It stays available if you collapse the section or hide every reading. You can also open **Edit plant → Hardware**.

With **Automatic selection** on, the card shows the first four channels. Expand the list to see more.

1. Turn off **Automatic selection**. The first four channels stay selected.
2. Select the channels you want. The numbers next to their icons show their positions. Clear every selection to hide readings on the card.
3. With at least two channels selected, choose **Reorder**. Drag its position number or use the up and down arrows, even if it belongs to a different device.
4. Save your changes. The card and table row use your order. The full record still shows all channels grouped by device, with your selections first within each group.

## Unlink or delete

To stop showing a device on one plant or in one place, edit that record and unlink the device under **Hardware**. This keeps the readings.

To permanently remove data, go to **Monitoring → Hardware**. Use the trash button on a device or a single channel. Check the name in the confirmation window before choosing **Delete**.

To delete several channels while keeping the devices, select the channels, choose **Delete**, and confirm. This removes their sources and readings. A protected channel blocks the entire selection.

To delete multiple devices, select their cards or table rows, then choose **Delete** in the selection toolbar. **Select all** includes only the visible page, up to 100 devices. Review the names and channel counts before confirming. If a device is protected, no device in the batch is deleted. Close the dialog, uncheck the blocked device, and try again.

- Deleting a channel removes its sources and readings. The device and other channels remain.
- Deleting a device also removes all its channels, readings, assignments, and local command records. The physical device is unchanged.
- Linked documents, journal entries, alert rules, and operations in progress can block deletion. If you want to keep those links, retire the hardware or disable the channel instead.

## Connect a source

To receive readings from a manual device, link each channel to its [MQTT](https://github.com/kinouzero/canabicultarr/wiki/integrations#mqtt) or [HTTP](https://github.com/kinouzero/canabicultarr/wiki/integrations#http) source. For imported devices, check that collection is enabled. Look for a value and time under **Measurements** before choosing the channels to show in **Edit plant → Hardware**.

## Explore readings

Open **Monitoring → Measurements**. Select a status counter to filter **Latest readings**. Select it again to remove that filter. The counters still show the full status breakdown for the other filters you have set.

Search for a channel or choose a site and measurement type. On a phone, open **Filters** to see those choices. Use the star to mark favorites, then choose the favorites view to narrow the list. Each row shows the device, assignment, latest value and time when available. Choose **Customize → Sensor health** to add the status chart below the readings. Your account remembers which sections to show.

![Measurement overview with state chart and latest data](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/measurements.png)

### See how readings change

The small line on a plant or location tile shows up to 12 usable readings from the last 24 hours, oldest first. They all come from the same assignment and use the same unit. You need at least two readings to see a line. Each point represents a reading, even if the device reports at irregular intervals.

Select a reading or a tile with a chart icon to open its history. Choose the period and grouping. A gap means there is no data for that interval. Expand the device name to check its assignments.

- **Alert thresholds** appear as dashed lines. They show the current limits for the first channel, including when you view an earlier period. If several rules are active, the chart shows the highest lower limit and the lowest upper limit.
- **Heatmap by day and hour** is available with **Hourly** grouping. Expand it and select a colored cell to see the average and reading count. The arrow keys move between populated cells. A dash means no reading. The date and hour use the time zone shown below the grid. If the clock moves back, the average includes both occurrences of the repeated hour.
- **Compare with** adds a second channel. Use **Third sensor** to add another. All three share the same time range. Choices must measure the same thing in the same unit. Battery level and humidity both use percentages, but they measure different things.

**A switch can operate real equipment.** The badge shows the current state. Only the separate **Turn on** or **Turn off** button sends a command. For a pump, **Control** opens a dialog first. [Check how controls work](https://github.com/kinouzero/canabicultarr/wiki/integrations#control-linked-equipment) before using one.

![Channel history with period controls, statistics and trends](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/measurement-history.png)

## Export history and the culture overview

Use the export icon in a channel's history header. Choose CSV for raw measurements or PDF for the readable report. Small CSV exports can download immediately; larger exports show queued progress and provide a private download when ready. You can cancel pending work. Downloads expire 24 hours after the request. Narrow the period if an export exceeds its limits; oversized CSV exports fail rather than silently truncating.

**Culture → Overview** provides site and period summaries of plants, work due, environmental information and stock. Customize its displayed sections, then use its export action for PDF or CSV. These overview exports are queued and use the accessible data when the job runs.

![Culture overview for the demonstration site](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/culture-overview.png)

## Understand old or missing data

1. Check the time beside the last reading. A green check means recent. A warning means the value may be old.
2. If the plant shows **No reading**, check its hardware assignment. Readings collected before the link was made stay with their original assignment.
3. Open **Integrations → Diagnostics → Sources to check**. Check the last collection and the device’s usual reporting interval. A sleeping device can report less often.
4. After correcting a connection or assignment, wait for the next report and verify that the timestamp changes.

## Compare the same channel over time

Open the channel history and turn on **Compare with previous period** below the trend heading. Clear other comparison channels first. Choose a day, a week, 30 days or a custom interval of up to 31 days. The chart uses the same channel and unit for both lines. The previous range is shown above the chart.

The comparison aligns the local clock in the instance time zone. A gap stays empty, including a skipped hour when clocks change. The difference is the average change across intervals with data on both sides. A positive value means the current period is higher. The table and export still refer to the selected period.

## Schedule equipment maintenance

Open **Monitoring → Hardware**, choose a device and expand **Equipment maintenance**. Select **Schedule**, enter a short task and a due date, and optionally enter the number of days between occurrences. The bell shows due maintenance with a link back to the device.

**Postpone** changes the same task. Choose a later date in the future. **Complete** starts the next interval from today for recurring tasks. **Cancel task** stops further reminders. Select **History** to review previous changes.

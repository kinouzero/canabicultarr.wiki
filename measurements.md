# Hardware and measurements

**Monitoring → Hardware** combines physical equipment and its measurement channels. A sensor channel belongs to hardware; it is not a separate physical-equipment category. Manual hardware does not need a smart-home entity.

![Hardware list with categories and assignment summaries](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/hardware.png)

## Add hardware and channels

Create a hardware record and choose its physical category, such as sensor, pump, light, socket, fan or humidifier. Set a name, declared status and assignments. Use the channel action to add numeric readings with a measurement type, unit and expected reporting interval. Types distinguish meaning as well as units: battery percentage and humidity percentage are different types.

Assign hardware to plants or locations as needed. All its channels inherit those assignments. On plant records, select which channels should appear in the summary. Existing measurements retain the assignment context captured at ingestion.

## Connect a source

Import entities from Home Assistant or accessories from Homebridge, or bind an existing manual channel to MQTT/HTTP. Import can create hardware and channels directly; placeholder devices are unnecessary. See [integrations](https://github.com/kinouzero/canabicultarr/wiki/integrations).

## Explore readings

Open **Monitoring → Measurements**. Filter by location, type or state, select favorites and customize the visible information. The page combines current statistics, channel states and latest readings.

![Measurement overview with state chart and latest data](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/measurements.png)

Click a channel or a reading on a plant to open its history. Select the period, UTC grouping and an optional comparison. Only channels with the same measurement nature and unit can be compared. Charts preserve gaps instead of implying measurements between missing reports. Read the displayed data cutoff when interpreting statistics.

![Channel history with period controls, statistics and trends](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/measurement-history.png)

## Export history and the culture overview

Use the export icon in a channel's history header. Choose CSV for raw measurements or PDF for the readable report. Small CSV exports can download immediately; larger exports show queued progress and provide a private download when ready. You can cancel pending work. Downloads expire 24 hours after the request. Narrow the period if an export exceeds its limits; oversized CSV exports fail rather than silently truncating.

**Culture → Overview** provides site and period summaries of plants, work due, environmental information and stock. Customize its displayed sections, then use its export action for PDF or CSV. These overview exports are queued and use the accessible data when the job runs.

![Culture overview for the demonstration site](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/culture-overview.png)

## Understand old or missing data

The displayed timestamp is part of the reading. Freshness depends on reporting expectations, not merely the fact that the page loaded successfully. An old reading can reflect a sleeping device, a delayed source or a failed collection. Open Diagnostics and inspect the source and last collection separately. Do not change a threshold just to hide a broken feed.

Channels with no measurement do not appear in plant summaries. A disabled channel and a temporarily stale channel are distinct states. Refreshing a display is not the same operation as collecting from the provider.

Click a hardware status tag to choose its declared state, or a channel status tag to enable or disable collection directly. These controls follow editing permissions and do not send on/off commands to external devices. The same controls are available in cards and tables.

Dashboard location tiles load twenty channels initially. Use **Load more** to display or choose further channels. Visibility and ordering remain saved per account and location; loading another page does not reset hidden choices. Live refreshes after a command update successful batches even if another batch is unavailable.

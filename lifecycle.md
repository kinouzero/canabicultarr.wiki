# Configure the lifecycle

A **stage** tells you where a plant is in its history. An **action** records what happened. When a deadline passes, the app reminds you. It waits for you to confirm the action before changing stages.

To record work on one plant, [open its card](https://github.com/kinouzero/canabicultarr/wiki/plants#record-maintenance-and-progression). To change the shared rules for new plants, open **Administration → Settings → Lifecycle**. To change only the timing for a particular strain, [edit that strain](https://github.com/kinouzero/canabicultarr/wiki/plants#create-a-strain).

![Lifecycle editor with ordered stages and their actions](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/lifecycle.png)

## Initial workflow

The table shows the default path for plants started from seed. You can change these settings in the editor.

Drag stage numbers or use the arrows to change the display order. Check the destination on each action to see which stage it opens. The first and last stages stay in place. The progress counter uses calendar days in the instance time zone and starts at day one.

[Cuttings](https://github.com/kinouzero/canabicultarr/wiki/plants#cuttings-and-mother-plants) follow a separate path. They start in **Cutting**, then join the main cycle at **Growth** when you select **Start growth**. **Cutting** has no deadline by default. You can set a duration and a destination for it independently of **Growth**.

| Stage | Duration | Next action |
| --- | --- | --- |
| Awaiting sowing | Indefinite | Start sowing |
| Sowing | 3 days | Plant |
| Germination | 7 days | Repot before growth |
| Growth | 21 days | Repot before flowering |
| Flowering | 56 days | Harvest |
| Hanging drying | 7 days | Transfer to racks |
| Rack drying | 7 days | Transfer to containers |
| Curing | 14 days | Start maturation, with required harvest weight |
| Maturation | Indefinite | Archive |
| Archived | Final | No ordinary care action |

The initial flush window is 14 days, with strain overrides available. Sowing and drying stages do not offer maintenance; sowing also disables watering. Actual availability follows the saved stage configuration.

## Edit a stage

1. Open its edit action and set a readable name, icon and duration. Choose days or weeks; storage remains in whole days. An indefinite stage has no deadline.
2. Enable watering and maintenance only where appropriate.
3. Configure watering volume, fertilizer planning and any flush window for a watering stage.
4. Add transition or same-stage actions. Choose **After this action** from all configured stages, including earlier stages.
5. Apply the stage dialog to save the stage. Changes to the cycle outside the dialog save automatically after a short pause.

Several actions can lead to different stages, producing branches that later rejoin. Same-stage care actions do not reset stage dates. A return to an earlier stage starts that stage again using the plant's retained duration. Every stage must retain a possible route to archival; a stage in use cannot be removed. Awaiting and Archived remain structural boundaries.

Changing defaults does not bulk-rewrite existing plant dates. New plants capture the effective global and strain values. Historical events retain their recorded names and transitions. Stage ages and weeks advance automatically; deadlines indicate work due and do not perform physical actions or automatically confirm progression.

## Plan fertilizer and custom actions

Choose fertilizer inventory products and their dose per liter. Define periods in days, weeks or a percentage of the stage duration. Percentages follow the plant's effective duration. For overlapping periods of the same product, the active period with the latest start supplies the dose; doses are not added together. Flush clips fertilizer suggestions.

Timed custom-action planning produces upcoming work. It does not execute code or command devices. Review actual suggestions in the plant record and record completion explicitly. Settings changes do not rewrite saved care events or stock movements.

## Automatic location changes

Each stage shows its configured destination and enabled care options. When enabled, entering a stage can move a plant to that stage's configured destination. With no destination, its location stays unchanged. Review cross-site destinations and account access before enabling automatic moves.

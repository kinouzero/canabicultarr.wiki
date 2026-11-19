# Configure the lifecycle

Open **Administration → Settings → Lifecycle** to edit the shared workflow. Stage definitions control durations, available care operations, transition actions, icons and optional destination locations. Strains can override durations without requiring a separate workflow.

![Lifecycle editor with ordered stages and their actions](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/lifecycle.png)

## Initial workflow

These are application defaults, not mandatory operating instructions. The editor can change them.

| Stage | Initial duration | Action that leaves it |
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

A strain’s Active/Archived tag can be clicked to archive or restore the strain when you have editing permission, including from its card, table row or details. Plant stage tags continue to describe lifecycle progress.

Plant creation is blocked when the strain has a linked seed stock with no available seeds. The creation button is disabled on its card and details, and the empty-stock strain cannot be chosen for a new plant. The server checks the current accessible quantity again. Untracked seed stock and editing existing plants remain supported; creating a record does not reserve or consume seeds.

# Plants and strains

A **strain** describes a variety. A **plant** is one individual you track. If you have three plants of the same variety, create one strain and three plant records. [Follow the first-plant example](https://github.com/kinouzero/canabicultarr/wiki/getting-started) if you’re starting with an empty dashboard.

[Create a strain](#create-a-strain) · [Edit several strains](#edit-several-strains-together) · [Add plants](#create-and-locate-a-plant) · [Cuttings](#cuttings-and-mother-plants) · [Observe trichomes](#observe-trichomes) · [Record watering](#record-watering) · [Record maintenance or a stage change](#record-maintenance-and-progression)

## Create a strain

1. Open **Culture → Strains → Add a strain** and enter a name.
2. Fill in the details you know. Leave unknown fields blank. **Theoretical yield** is an estimate in grams per square meter. Actual harvest weight belongs on the plant.
3. If you track seeds, link a [seed stock item](https://github.com/kinouzero/canabicultarr/wiki/inventory#link-stock-to-care). Otherwise skip the stock field.
4. Keep default durations unless this strain needs a different schedule. You can enter days or weeks for each stage and for the flush period. The app stores whole days and shows flowering duration in weeks.
5. Choose **Create**. Select the new card to check its details and photos.

![Citrus Dawn CBD and Velvet Berry CBD with their CBD percentages and seed stock](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/strains.png)

Search by name or sort by seed count or theoretical yield. In the strain editor, set **Triploid** and **F1** independently. You can turn on either, both, or neither. Choose **Feminized**, **Regular**, or **Auto** for the seed type, or leave it unspecified. Plants inherit these details from their strain. Look below each card title for the badges, or combine the filters on either list.

With editing permission, select **Active** or **Archived** on a strain to change its availability. On a plant card, select the strain name in the tags below the title to open its record. On a strain card, the same row shows its status and flowering duration. Below the location, the stage name appears next to the current week and day. For timed stages, the bar shows the current day out of the scheduled number of days. If the stage runs over, the bar stays full and the day count keeps increasing. Overdue stages and watering reminders appear in orange for the first 72 hours after their respective deadlines, then red. The badge counts full days past the deadline.

![Strain record showing shared characteristics, seed stock and photos](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/strain-record.png)

## Edit several strains together

1. Open **Culture → Strains**. Select individual cards or rows, or use the checkmark in the header to select the current page.
2. Choose **Characteristics**. Set only the fields that should be the same across the selection. For example, choose **Yes** for **F1** and keep **Triploid** unchanged to preserve each strain’s existing triploid setting.
3. Check the number of strains and the list of fields, then choose **Apply**. Blank text and number fields keep their old values. If a record has changed since you selected it, the entire edit stops. Reload the list and review your selection before trying again.

Open a single strain to check its stage durations in lifecycle order. Individual plant records keep their own schedules.

## Customize the dashboard

Choose **Customize dashboard** in the dashboard toolbar. Use the arrows to move **Counters**, **Filters and sorting**, and **Rooms and zones**. Switch off the sections you don’t use. At least one stays visible. Turn on **Compact cards without photos** to save space or turn off **Location channels** to hide the channel rows for rooms and zones.

Your account remembers the layout, selected site, and filters. Opening a link with explicit filters uses the search in the link and leaves your saved choices intact. **Reset** beside the filters clears the search and sorting. **Reset** in **Customize dashboard** also restores the original layout.

## Create and locate a plant

Plants count as active from sowing through curing. Once a plant enters maturation, it leaves the active list. Choose **Maturation** in the stage filter on the dashboard or in **Culture → Plants** to find it again. Its history and harvest weight stay available.

1. On the strain card, choose **Add a plant** to fill in the strain automatically. You can also use **+** on **Dashboard** or **Culture → Plants**.
2. In **General**, check the strain and location. The initial stage can suggest a destination you have access to. You can select a site, room, or zone instead. A name is optional. On phones the location list shows names without reference codes.
3. To plan ahead, turn on **Plan this plant for later sowing**. Otherwise enter the sowing date and time, or leave it blank to start now.
4. Choose **Number of plants** from 1 to 20. A batch uses the same settings for each plant and adds a number to the name you provide.
5. Choose **Create**. For a planned plant, select **Awaiting sowing** on the dashboard and use **Start sowing** when it actually starts.

**Add a plant is unavailable?** Check that the strain is active and any linked seed stock is above zero. Each plant uses one linked seed when sowing starts. An immediate batch needs enough seeds for the entire group. If there are too few, no plants in that batch are created.

![Plants list with search, filters and display options](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/plants.png)

## Cuttings and mother plants

An administrator can turn **Enable cuttings** on or off under **Settings → Lifecycle**. The branch joins Growth separately from the seed path. Finish any plants still in Cutting and turn off their mother status where applicable before disabling the branch. Disabling it removes the branch settings.

Open a plant in **Growth** and select **Cutting**. Check the location, choose a name and quantity (1–20), and select **Create**. Leave the date blank to use the current time. The first new record opens after creation.

Each new record starts in **Cutting** and keeps the source plant’s strain. When you are ready, open the cutting and select **Start growth**. The growth timer starts when you confirm that action. Other cuttings from the same batch stay in **Cutting** until you move them.

A cutting has no deadline by default. To set a reminder, edit **Cutting** in **Settings → Lifecycle** or set a duration for that strain. A reminder never moves a cutting automatically.

A cutting uses no seeds, even if the linked stock is empty. The new record starts without the source plant’s equipment, notes or history. Select the name under **Source plant** to return to the original record when you have access. That record shows how many of its direct cuttings you can see. If that record is deleted, the cutting stays in your list. The strain is locked on cuttings and on plants that have cuttings.

**Mother plant** is optional. In a plant’s **Growth** stage, select **Edit**, enable **Mother plant** and save. The plant stays active in Growth with no deadline. You can still record care and create cuttings. To resume the cycle, turn off **Mother plant** and save. The full growth duration starts again on that date.

## Read a plant record

Use the arrows beside the close button to move through the plants or strains on the current page in the order shown. On the dashboard, the arrows follow the visible groups. On a keyboard, use **Tab** to focus an arrow and **Enter** to move. A new plant opens on the first page of its history.

Select a card to open it. On a phone, check **Next** for upcoming work before scrolling to dates and photos. Select the strain tag to see the shared record. Close that view to return to the plant.

![Plant record showing dates, upcoming work and expandable sections](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/plant-record.png)

| Where to look | What you’ll find |
| --- | --- |
| Top of the record | Stage, strain, age, known dates, expected end, current pot and recorded weight when available. The short reference distinguishes plants with similar names. |
| Photo | [Manage photos](https://github.com/kinouzero/canabicultarr/wiki/documents#manage-record-galleries) for this plant. Shared strain photos appear alongside its own. |
| Next | Work still to do. Passing a deadline alone does not confirm the action. |
| Equipment and channels | All channels grouped by device, including those waiting for their first reading. Select a measurement for its history. |
| Strain and durations | Shared traits and the schedule saved for this plant. Changing global defaults leaves existing deadlines in place. |
| Plant history | Completed actions, dates, comments, duration changes and attachments, newest first. Use the arrows below the list to move between pages. |

To [choose and order readings](https://github.com/kinouzero/canabicultarr/wiki/measurements#choose-and-order-channels-on-a-plant), select the gear next to the channels on the card or in the table. The full record still shows all linked channels. **No reading** means there is no usable reading for this plant yet. Older readings stay with their original assignment. A green check marks a recent reading and a warning marks an older one.

### Correct an action

1. Open **Plant history** and choose the pencil next to an entry on an unarchived plant.
2. Correct the date, comment, maintenance type, water volume, fertilizer choice, dose, or substrate amount as applicable. Enter a reason and select **Save**.
3. Reopen the entry and select **View corrections** to compare earlier values and see when each change was made.

For example, correcting a recorded volume of 2 L to 1.5 L at 3 mL/L returns 1.5 mL to the original stock location. Changing the entry to water only returns all recorded fertilizer. Only products recorded with the original action can be adjusted. An insufficient balance or a concurrent change prevents the entire correction. Reload the record and review the current values before trying again. If someone has counted the same stock at that location since the action, the new count takes precedence. You can still correct the comment.

You need permission to edit the plant and any affected stock. A date correction changes the history and calendar. It leaves the stage, its schedule, attachments, and pot in place. Correcting an entry never runs a pump. Editors can review existing corrections on archived plants.

To remove an entry, select **Delete**, explain why, then select **Confirm deletion**. It disappears from the timeline, calendar, and watering history. The app keeps an audit record, the files, stock movements, and current lifecycle state. Correct any stock discrepancy in Inventory.

### Change a stage duration for one plant

1. Open the plant and expand **Strain and durations**. The current stage is highlighted.
2. Select the pencil beside **Durations**, or choose **Edit → Durations**.
3. Enter the **total** length of the stage in days or weeks and save. For example, to extend an eight-week stage by one week, enter nine weeks.

The app counts from the original start of the stage. It updates the due date and any related flush window. The strain, other plants, and past events stay unchanged. To undo an adjustment, select **Original duration** under the field and save again.

## Observe trichomes

Open **Tools → Trichome** for a temporary inspection. Nothing is saved without a plant. To start with a particular plant, open its record and choose **Trichome** (the microscope button).

1. Allow camera access over HTTPS or localhost, or use **Import photo** for a JPEG, PNG, or WebP up to 10 MiB and 50 megapixels. The live view samples about once per second. It stops when you hide the page.
2. Frame a sharp close-up in diffuse white light. Choose **Freeze frame** to stop the camera and inspect the circles. Toggle **Show detections** to check them against the image. If the result is undetermined, check the focus and lighting or try another area.
3. To keep the observation, choose **Link to a plant** if you started in live mode, then select the plant. Set or enter its local passphrase and choose **Save observation**. Linking, freezing, and unlocking alone never save an observation. Use **Clear preview** to discard the current image.
4. Open the same plant and unlock its history to compare a previous image with the current one. The chart appears after two saves and uses the save times. To remove an observation, select it, choose **Delete this observation**, and confirm.

The estimate describes visible shapes in one image. Reflections, plant tissue, and other round objects can be misclassified. Check the markers before interpreting the result. The estimate cannot establish a harvest date or measure CBD or THC. It never advances the plant's lifecycle.

The browser processes the image without AI or uploads. Load the tool and select a plant before going offline. The analysis and local history work while the page stays open. Reopening the app or looking up a plant requires a connection.

History holds up to 20 encrypted, resized images and their results per plant and account in this browser. It is separate from the gallery, offline sync, and server backups. Protect the passphrase. Losing it or clearing site data makes these observations unrecoverable. Delete unwanted observations before deleting the plant, since the server cannot erase browser copies.

## Record watering

1. Open the plant and choose **Watering**. If it’s missing, check [which actions the current stage allows](https://github.com/kinouzero/canabicultarr/wiki/lifecycle#initial-workflow).
2. Check the date, time, water volume, and whether you used fertilizer. Correct the suggested values to match what happened.
3. For linked products, review the quantities before saving. The app multiplies each dose per liter by the water volume. If stock is too low, it saves neither the watering nor the stock change.
4. Add a comment or [attachments](https://github.com/kinouzero/canabicultarr/wiki/documents#upload-and-preview) if useful. Choose **Record** and check **Plant history**.

![Watering form showing the choice of whether fertilizer was used](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/watering.png)

### Why is the fertilizer suggestion missing?

On the dashboard, expand the rooms and zones you want to include before using **Select all**. When the selected plants have different watering suggestions, **Follow each plant’s watering plan** applies each suggestion individually. If some plants have never been watered, choose how to handle their first watering while keeping the other plants’ suggestions. You can also choose one option for the entire group.

Under **Administration → Settings → Lifecycle**, only **Alternate** shows a next-watering hint. It suggests the opposite of the last recorded choice or asks you to choose when there is no history. **Water only** and **With fertilizer** prefill the form without a hint. The flush period prefills water only. A batch uses a shared choice when the eligible plants agree.

When harvest is due, watering suggestions and reminders stop, even if a moisture sensor reports a low reading. If the harvest date needs to move, [adjust the stage duration](#change-a-stage-duration-for-one-plant). Watering becomes available again if the new due date is in the future.

### Why is watering due today?

A recent reading from a linked substrate moisture sensor takes priority over the timer.

- Below the threshold (35% by default), the reminder can appear early. An early warning is orange. Late days count from the scheduled watering deadline, not the timestamp of the latest reading.
- With enough moisture, the reminder stays off even after the usual delay.
- With no usable recent reading, the app uses the location’s delay (three days by default).

Readings taken at or before the last watering cannot trigger another reminder. With a configured reporting interval, a reading stays recent for one hour or twice the interval, whichever is longer. Check [location settings](https://github.com/kinouzero/canabicultarr/wiki/locations#configure-watering-reminders) and the [time of the last reading](https://github.com/kinouzero/canabicultarr/wiki/measurements#understand-old-or-missing-data).

## Record maintenance and progression

- **Routine care** — Choose **Maintenance**, pick a type or enter a new one, and confirm the date. Custom types are reusable. Manage them in **Settings → Templates and types**.
- **Change of stage** — Select the action offered by the [lifecycle](https://github.com/kinouzero/canabicultarr/wiki/lifecycle). Week numbers advance automatically. Confirm the action when it happens. Enter harvest weight when required to begin maturation.
- **Repotting** — In **Stock**, check the substrate quantity and source, select the new pot, and choose whether to recover or discard the old pot.
- **Correction** — Use **Edit** for location, hardware, notes, or strain. A strain change requires a reason. The history stays with the plant.
- **Finished record** — Choose **Archive** to keep the history and move the record out of its room and zone. It remains at the site. **Delete** permanently removes the plant and its events.

In an action dialog, switch between **Action**, **Comment**, and **Attachments** before saving once. In the plant editor, **Notes** supports both visual editing and Markdown.

## Follow a plant's family

Open a cutting or a plant with descendants and expand **Lineage**. Select a plant to open its record. The view follows four generations in either direction, up to 80 descendants. A branch stops if a record was deleted or is outside your access. Opening a descendant starts the view again from that plant.

## Review a finished plant

Open an archived record and expand **Plant summary**. The timeline shows when each stage started. The totals include events, maintenance, waterings, recorded volume, and harvest weight. If only some waterings have a volume, the summary shows how many contributed to the total. An unknown weight stays blank or appears as **Not recorded**. A measured zero stays zero.

**Recorded supplies** uses the latest corrections and keeps the inventory unit for each item. Only stock movements you can access appear here. The detailed plant history remains available below.

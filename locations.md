# Sites, rooms and zones

Open **Culture → Sites**. A site is enough to get started. Add rooms or zones only when they help you find plants.

| Level | Example |
| --- | --- |
| Site | **Home** — Keep everything at one address together. |
| Room | **Sunroom** — Separate plants in different rooms at Home. |
| Zone | **Windowsill** — Identify a smaller area within the Sunroom. |

![Sites and their accessible hierarchy](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/locations.png)

Use the breadcrumb chevrons to choose a site, a room within that site, or a zone within that room. Menus load accessible locations on demand, with search and additional pages. Click an ancestor name to return to its list. Chevrons point right when closed and down when open.

Site cards show the number of plants, rooms and zones. Room cards show plants and zones. Zone cards show plants. The plant count includes plants assigned directly to the location and to its accessible sublocations, including plants awaiting sowing and plants in maturation. Archived plants are excluded. Locations shown only for navigation have no plant count.

## Build a hierarchy

1. Choose **Add site**, enter its name, and choose **Create**.
2. Choose **Rooms** on the site, then **Add room**. Save the room.
3. Choose **Zones** on that room, then **Add zone**. Save the zone.
4. Click the photo or its placeholder on a card, or the eye button in table view, to open details. Check the parent location and use the plant list to see what’s there.

Use distinct room names and codes within a site, and distinct zone names and codes within a room. Add notes or [photos](https://github.com/kinouzero/canabicultarr/wiki/documents#manage-record-galleries) to recognize a space more easily.

## Move a record

Edit a plant and choose its destination in the hierarchical location selector. To see devices assigned directly to a site, room, or zone, open its details.

To link a device, edit the plant or location, open **Hardware**, search by name or tag, choose a device, and save. Use the unlink button beside a name to remove just that assignment. A device can still serve other plants and locations. Its channels follow it, and previous readings keep their original location.

## Configure watering reminders

Set the location's watering-delay configuration in days, and configure the moisture threshold where available. Defaults are three days and 35%. A recent usable substrate-moisture reading overrides the elapsed-time rule. Review the reminder explanation in a plant record when diagnosing why watering is due.

## Find readings on the dashboard

Expand a room or zone and choose **Channels** to see its devices. A chart opens a reading’s history. **A writable switch can operate real equipment.** Use [Diagnostics](https://github.com/kinouzero/canabicultarr/wiki/integrations#diagnose-a-source) to inspect a source without switching it.

Use **Choose tiles** beside the row to select or reorder channels. **Show all** restores hidden tiles. If the room is missing, clear plant filters first. [Dashboard controls](https://github.com/kinouzero/canabicultarr/wiki/application-navigation#show-or-hide-sensor-readings)

## Access and deletion

If you can edit plants but cannot find a site, ask your administrator to check location access. Before deleting a location, open its details and check what still uses it. You may need to move those records first.

Supply cupboards and shelves belong in [Inventory](https://github.com/kinouzero/canabicultarr/wiki/inventory#organize-storage).

## Download one site

1. Open a site record and expand **Export site**. This option requires permission to manage the entire site.
2. Select **Create ZIP**. You can close the record while the export runs.
3. Reopen the same section and select **Download** within one hour of starting the export. Keep the downloaded file private.

Open `manifest.json` for a count of the records. Each line in a `.jsonl` file represents one record. The archive includes the location hierarchy, current plants and their strain names, activity, journal titles, measurements and accessible documents. Match the names in `documents.jsonl` with the paths under `files/`. Configuration and credentials are excluded. Data from a device shared across sites is excluded if it cannot be attributed to just this site.

The export requires a running queue worker. To avoid a partial download, the job fails if a file cannot be verified or if the archive exceeds 256 MiB of input, 1,000 files, or 250,000 records in a single data file. For full recovery, use an encrypted instance backup.

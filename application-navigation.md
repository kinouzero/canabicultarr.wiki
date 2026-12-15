# Navigation and dashboard

Choose **Dashboard** or click the app title to return home. On a phone, open the menu at the top. On a computer, hover over a button or move to it with Tab to see its label.

## Find a page or record

Open **Search** from the sidebar or the bottom of the screen. On a keyboard, press **Ctrl+K** or **⌘K**. Start typing a page name. After two characters, you also get up to four matching plants, strains, and devices each. Use the arrow keys and **Enter** to open a result or **Esc** to close the search.

Select a star next to a page to keep it at the top of Search and in your phone’s bottom bar. You can keep up to three. If all three slots are full, remove a star first. Your choices are saved with your account.

Open **Tools** to [measure light live](https://github.com/kinouzero/canabicultarr/wiki/measurements#measure-light-live) or [inspect trichomes](https://github.com/kinouzero/canabicultarr/wiki/plants#observe-trichomes).

## Move between sections

On a phone, tap the current section in **Settings**, **My account**, **Hardware**, or **Inventory** to switch sections when there are more than two. The same sections appear as tabs on a wider screen. You can bookmark the selected section.

In lists, open **Filters** to narrow the results. Closing the panel keeps your filters. Tap the × on a filter below the search field to remove just that filter and keep your search.

## Work from the dashboard

1. **Choose a site.** All the cards below belong to that site.
2. **Choose a group.** Select **Active plants** for plants you’ve started, or **Awaiting sowing** for plants you plan to start. Planned plants are hidden from the active count.
3. **Decide what to do.** Select **Actions due** to narrow the results. A reminder stays visible until the work is no longer due. Opening the bell and marking notifications as read only clears the unread count.
4. **Open a card.** Expand a room or zone with its chevron. Scroll sideways to see up to ten plants in a row. If there are more, **View all** appears at the end. Plants without a zone follow the zones.
5. **Record an action.** The left side of the card holds care actions. Edit and delete are on the right. Open the card to check its full history.

![Dashboard showing site selection, counters and plant cards](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/dashboard.png)

Use **+** to [add a plant](https://github.com/kinouzero/canabicultarr/wiki/getting-started#3-create-one-plant). To review due work across all locations you can access, open the bell and select a plant.

### Save a set of filters

1. Choose a site. Set the plant group, stage, strain, due actions, and sort order you want.
2. Select the star (**Saved views**), enter a name under **Save these filters**, and choose **Add**.
3. Next time, open the star on the same site and select that name. Your views belong to your account.

**Reset** clears the current filters and keeps your saved views. To remove a view, select its trash icon and confirm. If a stage or strain becomes unavailable, save an updated view with the new filters. Opening a shared link uses its filters and leaves your saved views intact.

### Show or hide sensor readings

A **channel** is one value from a device, such as temperature. Select **Channels** to hide or show one row. The eye button at the top does this for all rows, leaving plant cards visible.

Choose the settings button next to **Channels** to select tiles and change **Tile order**. These choices are saved for your account and location. A chart icon opens history. A lightning icon indicates a control for a connected device.

## Plan upcoming work

Use the calendar button beside the site selector to switch views. For more filters, go to **Culture → Overview → Planning**. Choose a site, room, zone, period, or action type. Watering appears under today when a reminder is due.

![Calendar with the watering preview open for a day in December](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/planning.png)

| I want to… | What to do |
| --- | --- |
| Review the next few days | Choose **Week**. The seven-day summary includes planned and recorded actions. Days with activity have details below. |
| Browse a month | Choose **Calendar**. Icons and counts show actions on each day. |
| See which plants are involved | Hover over an icon or focus it with the keyboard. Click it to keep the preview open and copy text. Expand the list after the first five entries. |
| Close a preview | Click the icon again or click outside the preview. |
| See only one day | Select the date. Select it again to clear the day filter. |
| Update a plant | Open its record from the details or select several eligible plants in the same group. |

In alternating mode, watering previews show the recorded or suggested fertilizer choice when known. Past actions show the location where they were recorded.

## Read the culture overview

Open **Culture → Overview** and choose a site. The summary shows the current plant counts, work due, strains in use, and recorded harvest weight. Select the work due counter to open **Planning**. Open a strain, a location, or an upcoming plant directly from its name.

The 7-day or 30-day choice changes the activity chart and its totals. The other panels show the current situation. Use **Customize** to choose your panels. If you hid them all, use **Show all** to bring them back.

## Apply actions to several plants

1. Select the circle on each card or use the checkmark in the header to select eligible results on the current page. You can switch between cards and a table without losing the selection.
2. Check the count above the dashboard tiles. When all eligible records are selected, the checkmark becomes a cross that clears the selection.
3. Choose an action such as watering, maintenance, moving plants, or linking hardware. The list depends on permissions and plant stages.
4. Check the names and values in the dialog before confirming. A stage change can apply to only part of the selection. Each plant keeps its own history.

In **Monitoring → Hardware**, you can link several devices to a location or plant while keeping their previous assignments.

## Print QR labels

Open Canabicultarr at an address you can also reach from your phone. A QR code made on `localhost` only works on that computer.

1. Select the plants on the dashboard or in **Plants**, or select several records in **Strains**.
2. Choose **Labels**. Under **Sheet format**, select A4 or US Letter. Choose 10 large labels (2 × 5) or 24 smaller labels (3 × 8) per page.
3. Check the names and count in the preview. The arrows let you review each page.
4. Choose **Print** to print all pages. Match the paper size, set the scale to 100%, and turn off browser headers and footers. You can also save a PDF from the print dialog.

Each label links to one record. Scanning it still requires sign-in and permission to view that record.

## Edit records

- **In a dialog**, switch tabs freely. Save applies the whole form. If a field needs attention, the app opens its tab.
- **On a settings page**, changes save after a short pause. Check for an error before leaving.
- **After saving**, a message can stay visible when the dialog closes. Hover to pause it or close it with the cross. Closing a message leaves the saved action in place.

## Lists and shared controls

Search updates as you type. Use the sort menu, additional filters, and page size to narrow long lists. The app remembers sorting and which sections you collapsed. Use **Reset** to clear filters. A filter can hide an entire room if no plants in it match.

On lists with batch actions, use the circles on the cards or rows to select records. The action bar shows how many you selected and how many are eligible in this view. Check this count before applying an action. Use the header button to select all eligible records in the current view or clear a full selection.

Select a name in a location path to open that location. In a page header, choose the chevron to switch to a neighboring page. A right arrow means closed and a down arrow means open.

## Missing controls

- **A menu is missing.** Check **My account → Access**. Ask your administrator about both the permission and the location.
- **A care action is missing.** Check the plant’s stage. Some stages have no watering or maintenance action. [See the stage list](https://github.com/kinouzero/canabicultarr/wiki/lifecycle#initial-workflow).
- **A card is missing.** [Check the site and filters](https://github.com/kinouzero/canabicultarr/wiki/getting-started#where-is-my-plant).

## Mobile use

[Add the app to your Home Screen](https://github.com/kinouzero/canabicultarr/wiki/installation#install-on-a-phone). A phone may offer its camera when you [add photos](https://github.com/kinouzero/canabicultarr/wiki/documents#manage-record-galleries). To work without a connection, [save an offline copy first](https://github.com/kinouzero/canabicultarr/wiki/accounts#save-sites-and-plants-for-offline-use). Device controls always need a live connection.

![Mobile dashboard with the menu closed](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/dashboard-mobile.png)

## Links to tabs

Copy the address bar to share the current tab with someone who has access. Use Back and Forward to retrace your steps.

| Tab | Address ending |
| --- | --- |
| Themes | `/settings/themes` |
| Homebridge connection | `/settings/connections/homebridge` |
| Event types | `/settings/catalogs/event-types` |
| Measurement channels | `/hardware/channels` |
| Delivery history | `/journal/notifications` |
| Storage locations | `/inventory/storage-locations` |

## Browse a day in the visual journal

In **Monitoring → Journal**, select the calendar button for **Visual journal**. Choose a date and optionally a site, room or zone. The date follows the instance time zone. The newest items appear first, with up to 24 items per page.

Select a photo title, event, plant name or channel to open the corresponding record. Photos use the same private file access as the file library. If the day is empty, check the selected location or choose another date.

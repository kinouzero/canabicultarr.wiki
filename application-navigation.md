# Navigation and dashboard

The sidebar groups everyday work into Culture, Monitoring, Integrations and Administration. Your account and notification bell sit in the user area. Missing actions can indicate insufficient permission or a workflow stage that does not allow that action.

| Workspace | Contents |
| --- | --- |
| Dashboard | Site selection and grouped plant cards |
| Culture | Plants, Strains, Sites, Overview |
| Monitoring | Hardware, Measurements, Alerts, Journal |
| Integrations | Home Assistant, Homebridge, MQTT/HTTP, Bluetooth, Diagnostics |
| Administration | Settings, Users, Inventory, Files |

Use the right-pointing chevron beside a breadcrumb label to switch to neighboring workspaces or pages. Clicking an ancestor label still opens that level. The chevron points down while its menu is open. Menus show only destinations available to your account.

## Work from the dashboard

1. Select a site using the selector; this updates the current dashboard.
2. Click **Active plants** or **Awaiting sowing** to switch the population. Awaiting plants are excluded from active totals and hidden in the default active view.
3. Click **Actions due** to narrow the view to plants needing attention. Use the stage, strain and sort controls to refine it; **Reset** clears filters. Population and plant filters hide rooms and zones without matching plants, even when they contain hardware. Pagination counts only matching locations.
4. Expand a room and zone. Each zone shows up to ten plants in a horizontal gallery; follow its full-list link for the remaining records. Plants without a zone follow the grouped zones.
5. Open a card for details, or use a direct care button. Business actions sit on the left; management controls sit on the right, with Delete last.

![Dashboard on a desktop](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/dashboard.png)

The plus button creates a plant without leaving the dashboard. Cards show the current stage, strain/genetics, stage age, upcoming work and selected measurements. An upcoming action is a reminder, not proof that it has been carried out.

## Apply actions to several plants

Use the round selector on cards, or use the checkmark button in the header to select all eligible records in the current view. When all eligible records are selected, the button shows a cross that clears the selection. The selection toolbar offers supported batch operations such as watering, maintenance and lifecycle actions. Review the applicable plants and values in the dialog before confirming. Lifecycle choices exclude incompatible records. Each recorded action remains part of its individual plant history. The toolbar also moves plants to a chosen location, adds an equipment assignment, and deletes eligible plants after confirmation. Collections with batch actions offer selection in both layouts. Select all applies to eligible records on the current page, and switching between cards and the table retains selection. In Hardware, selected devices can be added to a location or linked to a plant while their existing assignments are retained.

## Dismiss feedback

Confirmations and standalone errors appear in a global stack in the upper-right corner, with up to four messages visible. They stay visible when a modal closes or you change pages. Success messages close after six seconds and errors after ten; hovering pauses expiry, and each message has a close control. Signing out clears the stack.

Contextual instructions, messages with retry/action buttons and field validation remain beside their controls. Dismissing feedback does not undo a saved action, acknowledge a monitoring alert or clear form validation. A failed retry can display the message again.

## Edit records

Longer editing dialogs group fields into tabs: general information, technical or stock settings, permissions and notes as applicable. Changing tabs preserves your draft; the shared Save button saves the complete form. Validation opens the tab containing the first invalid field and focuses it. Canceling a modified form still asks before discarding changes. Short forms stay on one view.

## Lists and shared controls

Location trails on cards and record views show an icon for each site, room and zone, separated by chevrons. Follow a name to open its record. Hardware assignments also link to their plants; the full linked-plant list offers the same links. These links support browser history and opening in a new tab.

Boolean form options use labeled switches. Click the control or its label, or focus the switch and press Space. Changes remain in the form until you save. Disabled options cannot be changed; access-profile permissions also use switches. Multi-record and measurement-channel selections keep their checkboxes.

Where supported, the header switches between cards and a table. Hover or focus icon-only buttons to read their action labels. Search updates as you type. Search and sort occupy the first filter row; additional filters follow it. Choose page size and navigate using the footer. Sort choices and collapsible state are remembered; use Reset when a saved filter hides expected records.

## Mobile use

The menu collapses on narrow screens. Selectors use the same styled menus on desktop and mobile, with search when available. File selection can offer the phone camera. The browser determines camera availability. Installation help explains how to add the app to a home screen. Offline support provides a basic connection fallback; recording changes, loading protected records and controlling devices require a server connection.

![Dashboard with the mobile menu collapsed](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/dashboard-mobile.png)

Return to the dashboard using its menu entry or the application title at the top. On longer pages, the floating arrow returns you to the top of the current page.

Use **Choose tiles** beside a room or zone to select its channels and move visible tiles up or down in **Tile order**. The display order is saved to your account for that location, including after hiding and showing a channel. New channels appear at the end of a customized order.

A chart icon on a channel tile opens its measurement history. A lightning icon indicates a device control.

## Links to tabs

The address bar follows menu tabs and subtabs. Copy it to share a view, or use browser Back and Forward to revisit it. For example:

- `/settings/themes` opens the theme settings.
- `/settings/connections/homebridge` opens the Homebridge connection.
- `/settings/catalogs/event-types` opens event types.
- `/hardware/channels` opens measurement channels.
- `/journal/notifications` opens the notification delivery history.
- `/inventory/storage-locations` opens storage locations.

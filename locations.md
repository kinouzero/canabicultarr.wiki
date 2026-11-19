# Location hierarchy

Use **Culture → Sites** to model physical locations. A site contains rooms; a room contains zones. Plants may be assigned at any of these levels, while hardware can have several simultaneous assignments.

![Sites and their accessible hierarchy](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/locations.png)

Use the breadcrumb chevrons to choose a site, a room within that site, or a zone within that room. Menus load accessible locations on demand, with search and additional pages. Click an ancestor name to return to its list. Chevrons point right when closed and down when open.

## Build a hierarchy

Create a site, open it, then add rooms and zones within their parent. Names and optional codes identify each level. Room names/codes must be unique within their site; zone names/codes must be unique within their room. Add notes and photos to make a location recognizable.

The location detail combines its metadata and related records, including its plants. Use the plant list's filters or view controls rather than creating another location to distinguish active and awaiting records.

## Move a record

Edit a plant and choose its destination in the hierarchical location selector. Manage hardware assignments from its own record: a device may serve more than one plant or location. Measurement channels inherit their parent hardware assignments. Moving hardware does not reassign its historical measurements to a new location.

## Configure watering reminders

Set the location's watering-delay configuration in days, and configure the moisture threshold where available. Defaults are three days and 35%. A recent usable substrate-moisture reading overrides the elapsed-time rule. Review the reminder explanation in a plant record when diagnosing why watering is due.

## Access and deletion

Location permissions complement functional permissions. Being able to manage plants does not grant access to every site. Administrators configure the accessible hierarchy in the user editor.

Use Delete only after checking the confirmation and dependencies. Referenced records can prevent deletion; relocate or resolve them deliberately. Inventory storage locations are separate records managed in [Inventory](https://github.com/kinouzero/canabicultarr/wiki/inventory), not extra rooms or zones.

On the dashboard, rooms and zones show their directly assigned sensor readings and switch states above plant cards. Click a tile to open its history. Enabled channels from accessible active hardware appear even when the location has no matching plants. Values from before a hardware move are not attributed to the new location.

Dashboard tiles use a horizontal, scrollable row. Use **Choose tiles** in a room or zone to select its visible channels. These choices are saved per account and location; hiding all channels keeps the settings button available. **Show all** restores every current channel. Newly attached channels appear by default.

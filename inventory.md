# Inventory and storage locations

Open **Administration → Inventory** to manage supplies, stock movements and reusable containers. Storage locations are independent of culture sites, rooms and zones; access to them is managed separately.

![Inventory items with type and quantity summaries](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/inventory.png)

## Create items and opening stock

1. Create an item with a meaningful type, unit and display precision.
2. Use **Seeds** for seed stock, **Fertilizer** for watering products, **Substrate** for potting material, and the container type for pots.
3. Set fertilizer dosage per liter or pot capacity where applicable.
4. Record a receipt into a storage location to establish stock. An item definition alone does not create a balance.

Seeds default to zero decimal places. Other items can use a suitable precision. Keep stock units explicit: a dose expressed in milliliters requires an inventory item using the compatible unit.

## Organize storage

Switch to the **Storage locations** tab to add or edit physical stock locations. This is a page tab; creation and editing use dialogs. Grant access to the locations a user needs before expecting them to make movements there.

![Independent inventory storage locations](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/storage-locations.png)

## Record movements

Use a receipt to add stock, an issue to consume it, a transfer to move it between locations, and a physical count to record an adjustment. Enter the reason and review units and destination. The ledger preserves movements; current balances are updated transactionally. Negative balances are prohibited by default.

## Link stock to care

A strain can link a Seeds item. Starting tracked sowing can consume its linked seed stock through the plant workflow. Fertilizer items and their dose per liter can be proposed by a stage's watering plan. Water volume determines proposed consumption; users can correct it before recording.

Repotting can consume substrate and take a new pot from stock. Choose whether to recover or discard the old pot. Recovery returns it through the appropriate recorded stock operation. Review the consumption summary before saving; insufficient stock blocks the action rather than recording a negative quantity.

Actual movements remain historical when product defaults, plans or strain settings change. Use the movement history to reconcile differences rather than editing past assumptions into current stock.

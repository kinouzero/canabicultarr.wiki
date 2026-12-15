# Inventory and storage locations

Open **Administration → Inventory**. A storage location tells you where supplies are kept, such as a cupboard. A plant’s site tells you where it is growing. You can use one cupboard for several sites.

**Example** — You have ten seeds in a drawer. Add the drawer, create a seed item, then record a receipt of ten. Linking the item to a strain lets the app count down automatically.

![Inventory items with type and quantity summaries](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/inventory.png)

## Organize storage

Switch to the **Storage locations** tab to add or edit physical stock locations. This is a page tab; creation and editing use dialogs. Grant access to the locations a user needs before expecting them to make movements there.

![Independent inventory storage locations](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/storage-locations.png)

## Create items and opening stock

1. Return to the item list and add an item. Give it a name you will recognize, such as **Citrus Dawn CBD seeds**.
2. Select **Seeds** and count them in **pieces**. Seeds default to zero decimal places. For other items choose the unit carefully. You cannot change it after the first stock movement.
3. Save the item. The balance starts at zero.
4. Choose **Record a movement** on its card. Change **Physical count** to **Receipt**, choose the drawer, enter **10**, and choose **Save movement**.
5. Open the item and check that the drawer and total both show **10** if this is your only receipt.

![Recording a receipt of ten Citrus Dawn CBD seeds in the Seed drawer](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/stock-receipt.png)

## Record movements

Check the operation before entering a number. The card opens **Physical count** by default. A reason or reference is optional.

Each example starts with 10 items in the drawer.

| Movement | When to use it |
| --- | --- |
| **Receipt** | You received 3 items. Enter **3** to bring the balance to 13. |
| **Issue** | You used 3 items. Enter **3** to leave 7. |
| **Transfer** | Move 3 items to a box. The drawer has 7 and the total stays 10. |
| **Physical count** | You counted 3 items left. Enter **3** to set the balance to 3. |

Each saved movement stays in the item’s history. Check the balance at each location before correcting a count. Negative balances are blocked by default.

## Link stock to care

Open the strain in **Culture → Strains**, edit it, select **Seed stock**, and save. If the item is missing, check that it is a **Seeds** item counted in **pieces** and that another strain does not already use it.

**When does the count change?** Creating a planned plant leaves 10 seeds in the drawer. Starting sowing for that plant leaves 9. Creating a plant directly in sowing also deducts one. With several accessible active storage locations, the app uses the one with the largest balance. Avoid recording a second manual issue for the same action.

- **Fertilizer** — Set the dose per liter on the item in the stock unit. The [stage plan](https://github.com/kinouzero/canabicultarr/wiki/lifecycle#plan-fertilizer-and-custom-actions) can suggest amounts based on water volume. Review them before saving.
- **Substrate and pots** — Set the pot capacity when applicable. Repotting can use substrate and a new pot. Recovering the old pot returns it to stock. Discarding it does not. Choose **Return the current pot without replacing it** to put it back in its original stock location and leave the plant without a pot.

Insufficient stock can block an action. Changing defaults later leaves recorded movements intact.

## Review consumption and low stock

A warning next to the quantity on a card or in the table means the item has reached its low-stock threshold. Open the item to check the threshold and the stock at each location.

Open **Inventory → Stock analysis** to see the ten most consumed items in each unit over the last 7, 30, or 90 days. The report counts recorded stock issues. Receipts, transfers, and physical counts do not count as consumption. Once consumption is recorded on at least two different days, the analysis shows the average daily usage and estimates how long the currently visible stock will last at that rate.

Use **View all low-stock items** to open the inventory with its low-stock filter. The analysis shows up to ten active items at or below their configured thresholds. Users with limited storage access see consumption for their authorized storage locations. Global thresholds require access to all storage locations.

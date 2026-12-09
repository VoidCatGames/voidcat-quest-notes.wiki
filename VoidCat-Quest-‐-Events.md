# VoidCat Quest – Events

How the game's systems talk to each other. Keep this up to date when you add an event.

## Inventory

| Event | Raised by | Notes |
|---|---|---|
| `OnItemPickedUp` | `InventoryManager.PickUpItem` (Scripts/Items) | Seven listeners: HUD, audio, quests, tooltips… |
| `OnItemDropped` | `InventoryManager.DropItem` | |
| `OnInventoryFull` | `InventoryManager.FillInventory` | |
| `OnSuppliesLow` | ??? | Nobody raises this yet. Ask before using it. |

## Rules

- Subscribe in `OnEnable`, **unsubscribe in `OnDisable`**. ItemTooltipSystem forgot once and leaked.
- New event? Add a row here and tell the channel.
- The Siege's buses (War Horn, Chronicle) are on the [Siege Buses](#) page.

_Last updated by Jeff_

# Inventory Blocker

The **Inventory Blocker** system is responsible for protecting the PvP trigger item from being moved, dropped, stored, or manipulated by players.

This system guarantees the stability and reliability of the PvP activation mechanic by preventing inventory exploits and item duplication.

The trigger item must remain in its designated slot at all times.

---

# Purpose

The trigger item is the core element used to activate PvP mode.

If players were able to move or manipulate this item, several issues could occur:

• Item duplication exploits  
• Bypassing the PvP activation system  
• Storing the item inside containers  
• Dropping the item to the ground  
• Swapping the item with other items  

The **Inventory Blocker** prevents these actions entirely.

---

# Protected Slot

The trigger item is placed inside a fixed inventory slot defined in the plugin configuration.

Example configuration:

```yaml
trigger-slot: 0
````

This slot becomes **protected by the plugin**.

Players cannot remove or move the trigger item from this slot.

---

# Blocked Interactions

To prevent exploits, the plugin listens to several inventory events and cancels them when the trigger item is involved.

Blocked interactions include:

• Shift-clicking items
• Inventory dragging
• Number key swapping
• Dropping the item
• Double-click item stacking
• Swapping items between hands

If a player attempts any of these actions with the trigger item, the event will be cancelled automatically.

---

# Blocked Containers

The trigger item cannot be stored inside containers.

The plugin prevents the item from being inserted into the following containers:

• Chests
• Barrels
• Shulker Boxes
• Furnaces
• Hoppers
• Dispensers
• Droppers

If a player attempts to move the trigger item into a container, the interaction will be cancelled.

---

# Inventory Events Handled

To ensure full protection, the plugin monitors several Bukkit events.

The following events are intercepted:

• `InventoryClickEvent`
• `InventoryDragEvent`
• `PlayerDropItemEvent`
• `PlayerSwapHandItemsEvent`
• `InventoryMoveItemEvent`

These event listeners ensure the trigger item cannot be moved by any normal inventory interaction.

---

# Player Feedback

When a player attempts to move the trigger item, the plugin sends a configurable message.

Example from `messages.yml`:

```yaml
cannot-move-trigger-item: "%prefix%&cYou cannot move the PvP trigger item."
```

Server administrators can modify this message inside the `messages.yml` file.

---

# Secure Item Identification

The plugin identifies the trigger item using a **PersistentDataContainer** key.

Key used:

```
zlpvptrigger_trigger
```

This ensures that only the official trigger item is protected.

Even if another item has the same material type, it will not be treated as a trigger item unless it contains the correct data key.

---

# Security Benefits

The Inventory Blocker protects the server from several common exploits.

Protection includes:

* Item duplication exploits
* Inventory manipulation exploits
* Container insertion exploits
* Item swapping exploits
* Trigger item bypass exploits

This guarantees that the PvP activation system remains secure and cannot be abused.

---

# Performance

The Inventory Blocker is optimized to avoid unnecessary overhead.

Key performance considerations:

* Only relevant inventory events are checked
* Validation occurs only when the trigger item is involved
* Event handlers are lightweight

This ensures the system does not impact server performance.

---

# Summary

The **Inventory Blocker** is a core security system of ZlPvPTrigger.

It ensures that:

* the trigger item cannot be moved
* the PvP system cannot be bypassed
* players cannot exploit inventory mechanics

This guarantees a reliable and secure PvP activation system.
The plugin configuration is stored in:


config.yml


---

# Example Configuration


pvp-trigger-item: DIAMOND_SWORD
trigger-slot: 0

activation-delay: 5
deactivation-delay: 5

pvp-kit:
enabled: true
armor:
helmet: NETHERITE_HELMET
chestplate: NETHERITE_CHESTPLATE
leggings: NETHERITE_LEGGINGS
boots: NETHERITE_BOOTS


---

# Settings

## pvp-trigger-item

Defines the material used to activate PvP.

---

## trigger-slot

Defines the inventory slot where the trigger item will be placed.

---

## activation-delay

Time required to activate PvP mode.

Measured in seconds.

---

## deactivation-delay

Time required to disable PvP after the item is no longer held.
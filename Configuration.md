
The plugin configuration is stored in:

config.yml

---

# Default Configuration

```yaml
system-enabled: true
pvp-trigger-item: DIAMOND_SWORD
trigger-slot: 0
activation-delay: 5
deactivation-delay: 5

pvp-kit-enabled: false
pvp-kit-helmet: NETHERITE_HELMET
pvp-kit-chestplate: NETHERITE_CHESTPLATE
pvp-kit-leggings: NETHERITE_LEGGINGS
pvp-kit-boots: NETHERITE_BOOTS
```

---

# Configuration Documentation

### system-enabled

Determines whether the PvP system is active.

* `true` → PvP system enabled
* `false` → PvP system disabled

---

### pvp-trigger-item

Specifies the item used to trigger PvP mode.

* Example: `DIAMOND_SWORD`

---

### trigger-slot

Defines the inventory slot where the PvP trigger item will be placed.

* Slots are zero-indexed (`0` = first slot, `1` = second slot, etc.)

---

### activation-delay

The number of seconds before PvP mode activates after triggering.

* Example: `5` → activates 5 seconds after use

---

### deactivation-delay

The number of seconds before PvP mode deactivates.

* Example: `5` → deactivates 5 seconds after ending combat

---

### pvp-kit-enabled

Whether the PvP kit should be given to players.

* `true` → give kit
* `false` → do not give kit

---

### pvp-kit-helmet

Helmet given when PvP kit is enabled.

* Example: `NETHERITE_HELMET`

---

### pvp-kit-chestplate

Chestplate given when PvP kit is enabled.

* Example: `NETHERITE_CHESTPLATE`

---

### pvp-kit-leggings

Leggings given when PvP kit is enabled.

* Example: `NETHERITE_LEGGINGS`

---

### pvp-kit-boots

Boots given when PvP kit is enabled.

* Example: `NETHERITE_BOOTS`
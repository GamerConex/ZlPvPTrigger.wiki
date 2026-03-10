The **PvP Kit** system allows server administrators to automatically equip players with a predefined kit when PvP mode is activated.

This feature is optional and fully configurable through the plugin configuration file.

It is designed for servers that want to provide standardized equipment during PvP combat.

---

# Purpose

The PvP Kit ensures that all players have the necessary equipment when entering PvP mode.

This can help create:

• balanced combat scenarios  
• controlled PvP environments  
• standardized equipment for all players  

Servers that want competitive PvP experiences often use this feature.

---

# Enabling the PvP Kit

The PvP Kit system is disabled by default.

To enable it, modify the plugin configuration:

```yaml
pvp-kit:
  enabled: true
````

When enabled, players will automatically receive the configured armor when PvP mode activates.

---

# Default Configuration

Example configuration from `config.yml`:

```yaml
pvp-kit:
  enabled: false
  armor:
    helmet: NETHERITE_HELMET
    chestplate: NETHERITE_CHESTPLATE
    leggings: NETHERITE_LEGGINGS
    boots: NETHERITE_BOOTS
```

This configuration defines the armor that players will receive during PvP.

---

# Armor Configuration

Server administrators can customize the armor used in PvP mode.

Each armor piece can be configured individually.

Example:

```yaml
armor:
  helmet: DIAMOND_HELMET
  chestplate: DIAMOND_CHESTPLATE
  leggings: DIAMOND_LEGGINGS
  boots: DIAMOND_BOOTS
```

Any valid Minecraft material can be used.

---

# When the Kit is Given

The PvP Kit is applied when:

• PvP mode is successfully activated
• the player meets the activation conditions

At this moment, the configured armor is automatically equipped.

---

# Equipment Behavior

When the PvP Kit system is enabled:

• the configured armor is equipped automatically
• existing armor may be replaced depending on the implementation
• the kit remains while PvP mode is active

The system ensures that players enter combat with the correct equipment.

---

# Compatibility

The PvP Kit system works with standard Minecraft items and is compatible with most server environments.

It does not interfere with:

• permission systems
• inventory management plugins
• other PvP-related plugins

The kit is applied only during PvP activation.

---

# Performance

The PvP Kit system is very lightweight.

Characteristics include:

• the kit is applied only once during PvP activation
• no background tasks are required
• minimal performance impact

This ensures efficient operation even on large servers.

---

# Summary

The **PvP Kit** system allows servers to automatically equip players with predefined armor during PvP.

It provides:

• consistent combat equipment
• balanced PvP encounters
• simple configuration through `config.yml`

This feature is ideal for servers that want controlled PvP gameplay.
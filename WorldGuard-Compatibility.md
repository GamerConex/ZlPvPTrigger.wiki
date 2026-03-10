# WorldGuard Compatibility

ZlPvPTrigger includes built-in compatibility with **WorldGuard**, allowing server administrators to fully control where the PvP trigger system can be used.

This integration ensures that PvP activation respects the protection rules defined in WorldGuard regions.

---

# Purpose

Many servers use WorldGuard to protect areas such as:

• spawn zones  
• safe hubs  
• event areas  
• protected regions  

Without compatibility, players could potentially activate PvP inside protected areas.

The **WorldGuard Compatibility** system prevents this by respecting region protection rules.

---

# How It Works

When a player attempts to activate PvP, the plugin performs a region check using the WorldGuard API.

If the region where the player is located **does not allow PvP**, the activation will be denied.

If the region **allows PvP**, the activation will proceed normally.

---

# Requirements

To use this feature, your server must have the following plugin installed:

• **WorldGuard**

The plugin automatically detects WorldGuard if it is installed on the server.

No additional configuration is required.

---

# Behavior in Protected Regions

If a player attempts to activate PvP in a protected region where PvP is disabled:

• the activation will be cancelled  
• PvP mode will not start  
• the player will remain in normal mode  

This ensures protected areas remain safe.

---

# Behavior in Allowed Regions

If the player is located in a region where PvP is allowed:

• the PvP activation process will continue normally  
• the activation countdown will begin  
• the PvP system will function as expected  

---

# Automatic Detection

ZlPvPTrigger automatically detects whether WorldGuard is installed.

If WorldGuard is not present:

• the plugin will operate normally  
• no region checks will be performed  

This ensures compatibility with servers that do not use WorldGuard.

---

# Server Performance

The region checks are lightweight and optimized.

Key characteristics:

• checks occur only during PvP activation  
• no continuous region scanning  
• minimal server impact  

This ensures smooth performance even on servers with many WorldGuard regions.

---

# Summary

The **WorldGuard Compatibility** system ensures that PvP activation respects region protection rules.

It guarantees that:

• PvP cannot be activated in protected regions  
• safe areas remain protected  
• servers maintain full control over PvP zones  

This integration allows ZlPvPTrigger to work seamlessly alongside WorldGuard.
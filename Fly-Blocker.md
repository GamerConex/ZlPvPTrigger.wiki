The **Fly Blocker** system prevents players from using flight while PvP mode is active.

This ensures that PvP combat remains fair and balanced by preventing players from gaining an advantage through flight.

The system automatically disables flight when a player enters PvP mode and restores normal behavior when PvP mode is disabled.

---

# Purpose

Allowing players to fly during PvP can create several unfair situations.

For example:

• escaping combat instantly  
• attacking from unreachable positions  
• avoiding melee damage  
• bypassing normal combat mechanics  

The **Fly Blocker** prevents these issues by disabling flight during PvP.

---

# How It Works

When a player activates PvP mode, the plugin performs a flight check.

If the player has flight enabled, the plugin will:

1. Disable flight permissions
2. Force the player out of flying state
3. Prevent the player from flying while PvP is active

This ensures that all players remain on the ground during combat.

---

# PvP Activation Behavior

When PvP mode becomes active:

• Player flight is disabled  
• The player is removed from flying state  
• The player cannot start flying again  

This applies immediately after PvP activation.

---

# PvP Deactivation Behavior

When PvP mode is disabled:

• Flight restrictions are removed  
• Players regain their normal flight permissions  

If a player had permission to fly before PvP started, they will be able to fly again once PvP ends.

---

# Supported Flight Sources

The Fly Blocker works with all common flight sources.

This includes:

• Creative mode flight  
• Permission-based flight  
• Plugin-based flight systems  

The plugin only blocks flight while PvP mode is active.

---

# Server Compatibility

The Fly Blocker is designed to work safely with most server setups.

It does not interfere with:

• permission systems  
• creative mode outside PvP  
• other server plugins  

The system only applies restrictions when PvP mode is active.

---

# Performance

The Fly Blocker is lightweight and optimized for performance.

Key characteristics:

• no constant background tasks  
• checks only occur during PvP state changes  
• minimal server impact  

This ensures the system works efficiently even on large servers.

---

# Summary

The **Fly Blocker** system guarantees fair PvP combat.

It ensures that:

• players cannot fly during combat  
• PvP encounters remain balanced  
• flight-based exploits are prevented  

This helps maintain a consistent and fair PvP experience for all players.
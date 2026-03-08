The plugin messages configuration is stored in:

messages.yml

---

# Default Messages

```yaml
prefix: "&x&0&0&7&f&f&f&lZlPvPTrigger &8» "

cannot-move-trigger-item: "%prefix%&cYou cannot move the PvP trigger item."

only-pvp-enabled-fight: "%prefix%&cBoth players must have PvP enabled to fight."

activation-countdown: "%prefix%&aActivating PvP in &e%seconds% &asecond(s)..."
activation-enabled: "%prefix%&cPvP mode enabled."

deactivation-countdown: "%prefix%&eDisabling PvP in &6%seconds% &esecond(s)..."
deactivation-disabled: "%prefix%&aPvP mode disabled."

no-permission: "%prefix%&cYou do not have permission to use this command."
unknown: "%prefix%&cUnknown subcommand. Use &e/zlpvptrigger help&c."
reload: "%prefix%&aConfiguration and messages reloaded successfully."
system-enabled: "%prefix%&aZlPvPTrigger system has been enabled."
system-disabled: "%prefix%&cZlPvPTrigger system has been disabled."

help-header: "%prefix%&7Available commands:"
help-line-1: "%prefix%&e/zlpvptrigger help &7- Show this help menu."
help-line-2: "%prefix%&e/zlpvptrigger version &7- Show plugin version."
help-line-3: "%prefix%&e/zlpvptrigger support &7- Show support link."
help-line-4: "%prefix%&e/zlpvptrigger reload &7- Reload config/messages."
help-line-5: "%prefix%&e/zlpvptrigger off &7- Disable the PvP trigger system."
help-line-6: "%prefix%&e/zlpvptrigger on &7- Enable the PvP trigger system."
```

---

# Messages Documentation

### prefix

Defines the prefix used in all plugin messages.

---

### cannot-move-trigger-item

Shown when a player tries to move the PvP trigger item.

---

### only-pvp-enabled-fight

Shown when a fight is attempted but one or both players do not have PvP enabled.

---

### activation-countdown

Shown during the countdown before PvP is activated. `%seconds%` is replaced with the remaining seconds.

---

### activation-enabled

Shown when PvP mode has been activated.

---

### deactivation-countdown

Shown during the countdown before PvP is deactivated. `%seconds%` is replaced with the remaining seconds.

---

### deactivation-disabled

Shown when PvP mode has been deactivated.

---

### no-permission

Shown when a player tries to use a command without sufficient permissions.

---

### unknown

Shown when a player uses an unknown subcommand. Suggests using `/zlpvptrigger help`.

---

### reload

Shown when plugin messages and configuration are successfully reloaded.

---

### system-enabled

Shown when the PvP trigger system is enabled via command.

---

### system-disabled

Shown when the PvP trigger system is disabled via command.

---

### help-header

Header for the help menu.

---

### help-line-1 → help-line-6

Each line shows one command in the help menu, with its description.
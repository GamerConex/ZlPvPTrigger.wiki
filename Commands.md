ZlPvPTrigger provides a simple and efficient command system to manage the plugin and access useful information.

All commands are handled through the main command:

```text
/zlpvptrigger <subcommand>
````

---

# Available Commands

## /zlpvptrigger help

**Description:**
Displays the help menu with all available commands.

**Usage:**

```text
/zlpvptrigger help
```

**Permission:**

```
zlpvptrigger.admin
```

**Notes:**
This command is also executed when no arguments are provided.

---

## /zlpvptrigger version

**Description:**
Shows the current version of the plugin.

**Usage:**

```text
/zlpvptrigger version
```

**Permission:**

```
zlpvptrigger.admin
```

---

## /zlpvptrigger support

**Description:**
Provides the official support link.

**Usage:**

```text
/zlpvptrigger support
```

**Output:**

```text
https://discord.gg/Y6HGkgW2YS
```

**Permission:**

```
zlpvptrigger.admin
```

---

## /zlpvptrigger reload

**Description:**
Reloads all plugin configurations, including `config.yml` and `messages.yml`.

**Usage:**

```text
/zlpvptrigger reload
```

**Permission:**

```
zlpvptrigger.admin
```

---

## /zlpvptrigger on

**Description:**
Enables the PvP system globally.

**Usage:**

```text
/zlpvptrigger on
```

**Permission:**

```
zlpvptrigger.admin
```

---

## /zlpvptrigger off

**Description:**
Disables the PvP system globally and removes PvP mode from all online players.

**Usage:**

```text
/zlpvptrigger off
```

**Permission:**

```
zlpvptrigger.admin
```

---

# Permission System

The plugin uses a single administrative permission:

```
zlpvptrigger.admin
```

This permission is required for all commands.

---

# Tab Completion

Available suggestions:

```
reload, help, support, version, off, on
```

The system automatically filters suggestions based on the typed input.

---

# Behavior Details

• If no arguments are provided, the help menu is shown
• Unknown subcommands will return an error message
• Commands are case-insensitive
• Console execution is fully supported

---

# Summary

The command system is designed to be:

• simple and intuitive
• lightweight and fast
• easy to manage

It provides all essential administrative tools while keeping usage minimal.
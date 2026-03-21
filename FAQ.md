This page answers the most frequently asked questions about ZlPvPTrigger.

---

# General Questions

## What does ZlPvPTrigger do?

ZlPvPTrigger allows players to manually enable and disable PvP mode using a specific item.

It provides controlled PvP activation, preventing accidental combat and improving gameplay management.

---

## Is the plugin lightweight?

Yes.  

ZlPvPTrigger is designed to be highly optimized:

- no unnecessary background tasks  
- minimal performance impact  
- efficient event handling  

It works smoothly even on large servers.

---

## Does it support all Minecraft versions?

The plugin is designed for modern Spigot/Paper versions.

Always check the plugin release page to confirm compatibility with your server version.

---

# Configuration

## How do I enable the plugin?

You can enable the system using:

```text
/zlpvptrigger on
````

Or by setting in `config.yml`:

```yaml
system-enabled: true
```

---

## How do I disable the plugin?

Use the command:

```text
/zlpvptrigger off
```

This will also disable PvP for all online players.

---

## How do I apply configuration changes?

After editing `config.yml` or `messages.yml`, run:

```text
/zlpvptrigger reload
```

---

## Can I change the PvP trigger item?

Yes.

Modify the following in `config.yml`:

```yaml
pvp-trigger-item: DIAMOND_SWORD
```

You can use any valid Minecraft material.

---

# Gameplay

## How do players activate PvP?

Players must hold the configured trigger item for the required time.

After the activation delay, PvP mode will be enabled.

---

## Can PvP be activated everywhere?

No.

If **WorldGuard** is installed, PvP activation will respect region flags.

Players cannot activate PvP in protected areas where it is disabled.

---

## What happens when PvP is disabled globally?

* All active PvP players are reset
* PvP mode is turned off
* Players return to normal gameplay

---

## Does the plugin give players a kit?

Only if the PvP Kit system is enabled in `config.yml`.

Example:

```yaml
pvp-kit:
  enabled: true
```

---

# Permissions

## What permission is required?

The plugin uses a single admin permission:

```text
zlpvptrigger.admin
```

---

# Technical

## Does it support WorldGuard?

Yes.

ZlPvPTrigger automatically integrates with WorldGuard if it is installed.

---

## Does it work with other plugins?

Yes.

The plugin is designed to be compatible with most:

* PvP plugins
* protection plugins
* inventory systems

---

## Is a server restart required?

Only for installation.

For configuration changes, use:

```text
/zlpvptrigger reload
```

---

# Support

## Where can I get help?

Use the command:

```text
/zlpvptrigger support
```

Or join the Discord server:

```text
https://discord.gg/Y6HGkgW2YS
```

---

# Summary

ZlPvPTrigger is designed to be:

* simple to use
* easy to configure
* highly compatible

This FAQ should cover most common questions about the plugin.

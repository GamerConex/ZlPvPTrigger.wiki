# Troubleshooting

This page provides solutions to common issues that may occur when using ZlPvPTrigger.

If you encounter a problem, check the sections below before requesting support.

---

# Plugin Not Working

## Issue
The plugin does not seem to function after installation.

## Solution

• Ensure the plugin `.jar` file is placed in the `/plugins` folder  
• Restart the server (do not use `/reload`)  
• Check that the plugin appears in `/plugins` list  
• Verify there are no errors in the console during startup  

---

# Commands Not Working

## Issue
Commands do not execute or return an error.

## Solution

• Make sure you are using the correct command:
```text
/zlpvptrigger <subcommand>
````

• Check that you have the required permission:

```text
zlpvptrigger.admin
```

• Verify there are no command conflicts with other plugins

---

# PvP Not Activating

## Issue

Players cannot activate PvP mode.

## Solution

• Check if the system is enabled:

```text
/zlpvptrigger on
```

• Verify `system-enabled` is set to `true` in `config.yml`
• Ensure the player is using the correct trigger item
• Check if the player is in a protected region (WorldGuard)

---

# PvP Not Disabling

## Issue

PvP remains active when it should be disabled.

## Solution

• Use the command:

```text
/zlpvptrigger off
```

• Verify the deactivation delay in `config.yml`
• Check for plugin conflicts affecting PvP state

---

# Configuration Not Applying

## Issue

Changes in `config.yml` or `messages.yml` do not apply.

## Solution

• Run:

```text
/zlpvptrigger reload
```

• Make sure the YAML syntax is correct
• Avoid using tabs (use spaces only)
• Check console for configuration errors

---

# WorldGuard Issues

## Issue

PvP can be activated in protected regions or not at all.

## Solution

• Ensure WorldGuard is installed correctly
• Verify region flags allow or deny PvP as expected
• Restart the server after installing WorldGuard

---

# Console Errors

## Issue

Errors appear in the server console.

## Solution

• Read the full error message carefully
• Check for missing dependencies
• Ensure you are using a supported Minecraft version
• Update the plugin to the latest version

---

# Still Need Help?

If your issue is not listed here:

• Use the command:

```text
/zlpvptrigger support
```

• Or join the support server:

```
https://discord.gg/Y6HGkgW2YS
```

Provide as much detail as possible, including:

• server version
• plugin version
• error messages
• steps to reproduce the issue

---

# Summary

Most issues are caused by:

• incorrect configuration
• missing permissions
• plugin conflicts
• outdated versions

Following this guide should resolve the majority of problems quickly.

```
```
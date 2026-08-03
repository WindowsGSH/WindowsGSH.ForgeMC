# Minecraft Forge Server

[![WindowsGSH](.github/assets/windowsgsh-badge.svg)](https://windowsgsh.com)
[![Status](https://img.shields.io/badge/status-needs_live_test-F59E0B)](#status)
[![Module version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FWindowsGSH%2FWindowsGSH.ForgeMC%2Fmain%2FForgeMC.mod%2Fmodule.json&query=%24.version&prefix=v&label=module&color=0F766E)](ForgeMC.mod/module.json)
[![Requires WindowsGSH](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FWindowsGSH%2FWindowsGSH.ForgeMC%2Fmain%2FForgeMC.mod%2Fmodule.json%3Fbadge%3Dminimum&query=%24.minimumWindowsGshVersion&prefix=v&label=requires%20WindowsGSH&color=2563EB)](ForgeMC.mod/module.json)
[![Licence](https://img.shields.io/badge/licence-MIT-64748B)](LICENSE.md)

This module installs from an official Forge installer JAR, configures, starts, stops, monitors, imports, and backs up modern and legacy Minecraft Forge servers.

## Status

**NEEDS LIVE TEST.** Modern Forge argument files and legacy JAR layouts are supported and statically verified. Exact Forge/Minecraft/Java combinations, modpacks, query/RCON, and graceful shutdown require live tests.

## Installation

Forge is not a Steam server. Download the exact installer for the required Minecraft/Forge version from [files.minecraftforge.net](https://files.minecraftforge.net/), place it at the configured `forge.installerJar` path, choose the matching Java executable, then run Install. WindowsGSH executes `java -jar <installer> --installServer`; it does not select a version or download executable mod code silently.

Modern Minecraft/Forge versions require version-appropriate Java (for example current Forge documentation requires Java 21). Follow the requirement for the exact Forge build. Review and accept Mojang's `eula.txt` before the server can remain running.

### Import an existing server

Import accepts direct installations and WindowsGSM roots containing `serverfiles`. It recognizes modern `run.bat` installations and legacy top-level `forge*.jar` layouts, previews `server.properties`, and warns about EULA/Java/mod compatibility. Copy and Adopt are explicit; preview does not modify the source.

## Configuration

WindowsGSH preservation-updates `server.properties` for MOTD, bind/game port, player count, world folder, optional GameSpy query, and optional RCON. Unknown properties survive atomic writes. Modern JVM memory/custom values are kept in a marked, idempotent block in `user_jvm_args.txt`; unrelated lines remain. Legacy mode builds a direct `java -jar` command.

Auto launch chooses modern mode when `run.bat` exists and resolves the generated version-specific `libraries\net\minecraftforge\forge\...\win_args.txt`. Use LegacyJar only for older installations that genuinely ship a directly executable Forge server JAR.

## Networking

| Purpose | Default | Protocol | Exposure |
| --- | ---: | --- | --- |
| Minecraft game | `25565` | TCP | Public; eligible for opt-in UPnP. |
| Optional GameSpy query | `25565` | UDP | Private/no automatic forwarding until enabled and live-tested. |
| Optional RCON | `25575` | TCP | Private administration; never automatically forwarded. |

## Query, console, and administration

Status is process-based; Minecraft's GameSpy query is not mislabelled as UT3. Console input/output is redirected and Stop sends `stop`, waits up to 30 seconds, then uses the host fallback. RCON settings are written when enabled, but WindowsGSH does not currently send Minecraft RCON commands.

## Files and backups

World, `server.properties`, Forge/mod configuration, mods, modern JVM arguments, operators, whitelist, and ban lists are backup targets. If `level-name` differs from `world`, verify that custom world folder is included before relying on restore; the host's static target cannot follow a configured folder dynamically yet.

## Known limitations

- Installer selection/download and modpack dependency management remain explicit user actions.
- Java compatibility varies by Minecraft/Forge version.
- The static world backup target is `world`; custom `level-name` requires manual verification.
- Optional query/RCON declarations cannot currently be conditional in host diagnostics.

## Beta verification checklist

- [ ] Install and run representative modern Forge builds with their required Java versions.
- [ ] Import and run one legacy JAR installation.
- [ ] Test EULA flow, mod/dependency loading, property/JVM preservation, and repeated saves.
- [ ] Test TCP joining, optional UDP query, private RCON independently, and UPnP game-port behavior.
- [ ] Test `stop`, session ending, reattachment, installer update, Verify Files equivalent, crash diagnostics, backup, and restore.

## Support

Report issues at <https://github.com/WindowsGSH/WindowsGSH.ForgeMC> with Forge/Minecraft/Java versions, mod list, and redacted diagnostics.

## Support development

If you like the work I do and would like to support continued WindowsGSH and module development, you can contribute here:

- [Ko-fi](https://ko-fi.com/shenniko)
- [PayPal](https://paypal.me/shenniko)

## Trust and source

Modules and Forge mods run with WindowsGSH's permissions. Review the manifest, C# source, [SECURITY.md](SECURITY.md), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Download Forge only from its official site and mods from trusted publishers.

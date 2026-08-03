# Security policy

## Security and trust

The ForgeMC module executes C# and launches Java/Forge with the current user's Windows permissions. WindowsGSH cannot guarantee arbitrary third-party or modified modules. Review source, manifests, dependencies, and download origins before use.

## Download modules safely

Obtain the module from the official repository or another trusted source. Download Forge, Java, mods, and modpacks only from legitimate origins; review installer scripts, licences, hashes, and dependencies.

## Protect credentials and server data

Protect RCON credentials, player information, server properties, mod configs, logs, worlds, and backups. Keep RCON private and redact secrets or addresses from diagnostics.

## Report a vulnerability

Use the [private repository advisory page](https://github.com/WindowsGSH/WindowsGSH.ForgeMC/security/advisories/new). Do not publish exploits, credentials, private server data, or unredacted diagnostics.

## Include in a report

Include module/WindowsGSH, Minecraft/Forge and Java versions, package/mod provenance, reproduction steps, impact, and sanitized diagnostics.

## Supported versions

Security fixes target the latest module release and current WindowsGSH module API unless stated otherwise.


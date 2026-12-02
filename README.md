# FishOn Catch Collector

An unofficial, client-only Fabric mod for Minecraft 1.21.11. It records your own FishOnMC catches in a local ledger, adds catchbook details to fish tooltips, and shows a compact fishing-statistics HUD.

It does not automate fishing, movement, tension, inventory actions, or other gameplay.

## Requirements

- Minecraft 1.21.11
- Fabric Loader 0.19.3 or a newer compatible release
- Fabric API 0.141.6+1.21.11 or a newer compatible release
- FishOnMC Extras 0.3.7+1.21.11
- Java 21

The mod is client-only. Do not install it on a server.

## Install or update

Download the normal [0.4.2 release jar](https://github.com/finalpantasy/fishon-catch-collector/releases/tag/v0.4.2); do not install the sources jar.

1. Close Minecraft.
2. Remove older FishOn Catch Collector jars from the instance's mods folder.
3. Put the new jar in mods and restart Minecraft.

The update checker displays a local link when a compatible release is available. It does not download or install files. Set updateChecks=false in the generated update-check configuration to disable update-network activity. Removing the jar disables the mod and leaves the local ledger in place.

## Local data and privacy

Accepted catches are appended as JSON Lines under the Minecraft instance's config/fishon-catch-collector folder. The mod operates only when the connected multiplayer host is exactly play.fishonmc.net, optionally followed by a valid port. It does not upload catch data.

The ledger stores the catch fields FishOnMC Extras exposes, including fish, size, weight, length, location, environment, and equipment context. It does not store the player name or UUID, coordinates, raw NBT or chat, nearby players, general inventory contents, credentials, or unrelated client state. Update checks contain no username, server address, catch data, paths, or credentials.

See the [source README](https://github.com/finalpantasy/fishon-catch-collector) for the complete data schema, configuration options, and verification coverage.

## Build and license

Use Java 21:

```powershell
.\gradlew.bat clean test build --no-daemon
```

The remapped and sources jars are written to build/libs. FishOn Catch Collector is MIT licensed. It is an unofficial project and is not affiliated with FishOnMC, Mojang, or Microsoft.

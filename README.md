# Generic Modded Minecraft Pelican Egg

A generic Pelican/Pterodactyl egg for running a modpack that has already been
installed by a modpack-manager plugin. The egg intentionally does not download
Minecraft, Forge, Fabric, NeoForge, CurseForge, Modrinth, or modpack content.

## Features

- Automatically launches `start.sh`, `run.sh`, `launch.sh`, or `launcher.sh`.
- Falls back to a configurable `SERVER_JARFILE` value (`server.jar` by default).
- Provides 2GB, 4GB, 6GB, 8GB, 10GB, 12GB, 14GB, 16GB, 18GB, and 20GB startup
  commands.
- Installs separate `unix_args_under12.txt` and `unix_args_12plus.txt` JVM
  profiles during reinstall.
- Uses the under-12GB JVM profile for 2GB-10GB and the 12GB+ profile for
  12GB-20GB.
- Exposes `SERVER_BIND_IP` (default `0.0.0.0`) and `ENABLE_QUERY` (default
  `true`) as editable server variables, while overwriting the server and query
  ports with the Pelican allocation.
- Recreates `eula.txt` with `eula=true` during reinstall.
- Runs an included loader installer JAR during reinstall, with automatic
  discovery and editable override arguments for loaders that need different
  command lines.
- Generates `.pelican-launch.sh` with startup crash tracking and one controlled
  retry after refresh.
- Leaves plugin-managed worlds, mods, configs, and other modpack content
  untouched.

## Requirements

- Pelican Panel
- A modpack-manager plugin that installs the modpack files
- A compatible Pelican Java yolk (Java 8, 11, 16, 17, 18, 21, or 25)
- A supported launch script or the configured server JAR

## Installation

1. In Pelican, open the egg import workflow.
2. Import the egg using the
   [raw GitHub URL](https://raw.githubusercontent.com/retreat896/ModdedMinecraftGenericEgg/main/egg-modded-minecraft-generic.json)
   or upload `egg-modded-minecraft-generic.json`.
3. Create or reinstall a server with the egg after the modpack-manager plugin
   has prepared the modpack.
4. Select the startup command matching the server memory allocation.

The reinstall script is safe to rerun. It overwrites the two JVM argument
profiles and `eula.txt`, while Pelican's configuration parser manages
`server.properties`. `RUN_LOADER_INSTALLER`, `LOADER_INSTALLER_JAR`, and
`LOADER_INSTALLER_ARGS` control optional execution of a loader installer already
present in the modpack. The egg never downloads the installer.

## Launch detection

The startup command checks these entrypoints in order:

1. `start.sh`
2. `run.sh`
3. `launch.sh`
4. `launcher.sh`
5. `SERVER_JARFILE`

If none is present, startup stops with a clear entrypoint error.

## Repository files

- `egg-modded-minecraft-generic.json` - canonical Pelican egg import
- `egg-modded-minecraft-generic.yaml` - YAML compatibility export
- `unix_args_under12.txt` - source JVM flags for allocations below 12GB
- `unix_args_12plus.txt` - source JVM flags for allocations of 12GB or more
- `icon.png` - egg icon

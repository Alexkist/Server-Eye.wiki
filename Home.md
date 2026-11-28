# Server Eye
Welcome to the official Server Eye wiki!

## What is Server Eye?
Server Eye is a Mod designed for Fabric and NeoForge giving Server Owners the ability to blacklist Mods via there `modId` to prevent (most) players from joining with certain Mods like Freecam.

## How does it work?
Server Eye's client will sent the Client's Mod list to the Server upon connecting, the Server will then compare the `modId`'s to the Blacklist set in the `server_eye.json` file, if a blacklisted mod is found, the Player will be disconnected and asked to remove the mod.

## Guides
* [Setup](https://github.com/Alexkist/Server-Eye/wiki/Setup)
  * [Blacklisting Mods](https://github.com/Alexkist/Server-Eye/wiki)
  * [Whitelisting Players](https://github.com/Alexkist/Server-Eye/wiki/Setup#whitelisting-players)
* [Commands](https://github.com/Alexkist/Server-Eye/wiki/Commands)
  * [LuckPerms Integration](https://github.com/Alexkist/Server-Eye/wiki/Commands#luckperms-integration)
* [Supported Platforms](https://github.com/Alexkist/Server-Eye/wiki/Support)

## Download
[![Modrinth](https://github.com/intergrav/devins-badges/raw/2dc967fc44dc73850eee42c133a55c8ffc5e30cb/assets/cozy/available/modrinth_vector.svg)](https://modrinth.com/mod/server_eye/versions)
[![GitHub](https://github.com/intergrav/devins-badges/raw/2dc967fc44dc73850eee42c133a55c8ffc5e30cb/assets/cozy/available/github_vector.svg)](https://github.com/Alexkist/Server-Eye/releases)

![Forge](https://github.com/intergrav/devins-badges/raw/2dc967fc44dc73850eee42c133a55c8ffc5e30cb/assets/compact/supported/forge_vector.svg)
![NeoForge](https://github.com/Alexkist/Server-Eye/blob/1.21.1/.github/docs/assets/neoforge_compat.svg)
![fabric](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/compact/supported/fabric_vector.svg)
# Commands
This page contains detail about Server Eye's commands and what they do.

**All commands within Server Eye are accessible via `/server_eye`**, which (by default) can be accessed by Operators and the Console. You can also add people via [LuckPerms](https://modrinth.com/plugin/luckperms) by giving a Group or User access to a Permission Node.

## `/server_eye viewMods`
`/server_eye viewMods` is a command that allows an Admin to view all currently installed mods of a Player.

## `/server_eye mods`
`/server_eye mods` allows Operators to reload Server Eye's config without rebooting the Server.

> [!NOTE]
> `/server_eye reload` is not a part of NeoForge versions below 2.0.
>
> **Older 1.0 versions of Server Eye for NeoForge run on a newer NeoForge version**, which applies Config changes once saved.

# LuckPerms Integration
Server Eye has support for [LuckPerms](https://modrinth.com/plugin/luckperms) on Fabric, NeoForge and Forge (for versions 1.5 and above).
You can give specific Groups or Users access to commands like `viewMods` or `reload` by giving them one or both of Server Eye's Permission Nodes.

If you are using the Web Editor, and need help adding Nodes or creating Groups, please refer to the [LuckPerms Wiki](https://luckperms.net/wiki/Web-Editor).

## Nodes
- `server_eye.mods` - Gives access to `/server_eye viewMods`
- `server_eye.reload` - Gives access to `/server_eye reload`

## Download LuckPerms
[![Modrinth](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/available/modrinth_vector.svg)](https://modrinth.com/plugin/luckperms)
[![CurseForge](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/available/curseforge_vector.svg)](https://www.curseforge.com/minecraft/mc-mods/luckperms)
[![Github](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/available/github_vector.svg)](https://github.com/LuckPerms/LuckPerms)

[![Official Website](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/documentation/website_64h.png)](https://luckperms.net/)
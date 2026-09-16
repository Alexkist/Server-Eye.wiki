# Commands
This Page will detail which Server Eye Commands there are, and what they do.

**All of Server Eye's Commands are accessible via Sub-Commands via `/server_eye`**, which is accessible to Operators, the Console and anyone added by LuckPerms via the Command's respective Permission Node.

## `/server_eye viewMods`
Allows you to list the Mods a Player currently has installed on there Client

## `/server_eye reload`
Reloads Server Eye's Config without you having to restart the Server

> [!IMPORTANT]
> **This Command is exclusive to the Forge Version of Server Eye.** The NeoForge version does not have it, as NeoForge applies Config changes once saved.

# LuckPerms Integration
Server Eye has a few Permission Nodes for various Commands, allowing integration with [LuckPerms](https://modrinth.com/plugin/luckperms).

## Adding a Permission Node to LuckPerms
Server Eye uses Permission Nodes for LuckPerms compatibility, meaning adding `command.server_eye` will not work. **Instead, you will need to add one of Server Eye's Permission Nodes.**

Server Eye's Permission Nodes start with its Mod ID, so `server_eye` following with the Node's name.

### Permission Nodes
- `server_eye.mods` - Gives access to the viewMods sub-command
- `server_eye.reload` - Gives access to the reload sub-command **(Forge Only)**

### Adding a Node to a Player or Rank (Web Editor)
Below, you can see an example on how the Permission Node's appear on the Web Editor of LuckPerms.
<img width="1150" height="330" alt="Screenshot 2026-09-16 185956" src="https://github.com/user-attachments/assets/71293699-9b0c-4551-8a10-7c8348a7ba02" />

> [!NOTE]
> This process is the same for Users and Groups within LuckPerms

## Download LuckPerms
[![Modrinth](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/available/modrinth_vector.svg)](https://modrinth.com/plugin/luckperms)
[![CurseForge](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/available/curseforge_vector.svg)](https://www.curseforge.com/minecraft/mc-mods/luckperms)
[![Github](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/available/github_vector.svg)](https://github.com/LuckPerms/LuckPerms)

[![Official Website](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/documentation/website_64h.png)](https://luckperms.net/)
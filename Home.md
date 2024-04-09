# Welcome to the QuickWarpPlugin wiki!

## Note: This plugin is still in development, and is very janky.

This is a plugin that I have been working on for my Minecraft server(Xenocraft 1.18.2).
To learn more about the plugin and the server. You can can join our [Discord](https://discord.gg/3xkNuFxCT7).

## How it works
### Purpose
The plugin is meant for servers that want fast travel points that can be discovered. 

Each world has its world folder and inside is each warp point that the player can discover. Once a player has discovered a warp point it is permanently unlocked and they will be able to travel there at any time. 

### Usage
When the /warp command is used. A warp GUI will open up allowing the player to first see all the worlds they can travel to, and once they have selected a world they will be shown all the warp points they have discovered in that world. If they have not discovered the world or any warp points in that world the options will not be shown to the player.

## How to use
### Player Commands
/warp - Opens warp menu GUI to the player.

### Admin Commands
/createWorldName <name> - Gives the world you are currently in a name. If the world already has a name, use /editworld.

/editWorld <options> <br>
Block - Changes the block type used on the warp menu. Use Minecraft materials, autofill should help. (Default: GRASS_BLOCK)<br><br>
Desc - Changes the description displayed in the warp menu. You can leave this area blank. Also, try and keep the description short as it may not fit. (Default: None)<br><br>
Name - Changes the name of the world.<br><br>
Order - Changes the order in which the world appears in the warp menu.<br><br>
Delete - Deletes the world name. This also removes all warp points within that world. Be careful when using this command.<br><br>
Info - Displays the current info of the world. Name, block type, description, and order.<br><br>

/editWarp <options> <br>
Block - Changes the block type used on the warp menu. Use Minecraft materials, autofill should help. (Default: GRASS_BLOCK)<br><br>
Name - Changes the name of the warp point.<br><br>
Order - Changes the order that the warps are displayed in the warp menu.<br><br>
Delete - Deletes the warp point. This also removes the warp point from the one's players have discovered.<br><br>

/view <warps/world> <br>
Warps - Displays all the warps in the current world. Along with info about each warp.<br><br>
World - Displays the world and the warps in it.<br><br>

/unlockWarp <world> <warps> <player> <unlock/lock> <br>
World - World that warps are located in.<br><br>
Warps - From the world selected.<br><br>
Player - Which player who you want to unlock/lock warp for.<br><br>
Unlock/Lock - Unlocks/Locks the warp point for player.<br><br>
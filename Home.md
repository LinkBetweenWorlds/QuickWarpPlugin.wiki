# Welcome to the QuickWarpPlugin wiki!

## Note: This plugin is still in development, and is very janky.

This is a plugin that I have been working on for my Minecraft server(Xenocraft 1.18.2).
To learn more about the plugin and the server. You can can join our [Discord](https://discord.gg/3xkNuFxCT7).

## How it works
### Purpose
The plugin is meant for servers that went fats travel points that can be discovered when the player finds it. 

Each world has their own world folder and inside is each warp points that the player has discovered. Once a player has discovered a warp point it is permanently unlocked and they will be able to travel there at any time. 

### Usage
When the /warp command is used. A warp gui will open up allowing player to first see all the worlds then can travel to, and once they have selected a world they will be shown all the warp points they have discovered in that world. If they have not discovered the world or any warp points in that world the options will not be shown to the player.

## How to use
### Player Commands
/warp - Opens warp menu gui to the player.

### Admin Commands
/createWorldName<name> - Gives the world you are currently in a name. If the world already has a name, use /editworld.

/editWorld<options> <br>
Block - Changes the block type used on the warp menu. Use Minecraft materials, autofill should help. (Default: GRASS_BLOCK)<br>
Desc - Changes the description displayed in the warp menu. You can leave this area blank. Also try and keep the description short as it may not fit. (Default: None)<br>
Name - Changes the name of the world.<br>
Order - Changes the order in which the world appear in the warp menu.<br>
Delete - Deletes the world name. This also removes all warp points within that world. Be careful when using this command.<br>
Info - Displays the current info of the world. Name, block type, description, and order.<br>
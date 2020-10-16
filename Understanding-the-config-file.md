Simple RPC uses a JSON based config system. When running the mod for the first time, a config file will be created using the default settings. You can use the mod as is, or use your own data if you please.

Below is the sample config file with an explanation of each section/item.

```
{
  "discordid": "762726289341677668", // The discord ID of the app to display. Shows Minecraft by default.
  "enabled": true, // Enable or disable the mod
  "init": { // This section is called after the mod is initialized.
    "_comment": "This is called while MC and Forge is loading",
    "enabled": true, // Enable or disable this event
    "state": "Game Starting...", // The second line of text on the RPC
    "description": "Minecraft is loading", // The first line of text on the RPC
    "largeImageKey": "mclogo", // The key of the large image to be displayed
    "largeImageText": "It's Minecraft 1.16.3, but modded", // The text to display when hovering over the image
    "smallImageKey": "mclogo", // The key of the small image to be displayed
    "smallImageText": "%mods% mods installed" // The text to display when hovering over the image
  },
  "main_menu": {
    "_comment": "This is called when the player is on the main menu",
    "enabled": true,
    "state": "Chilling in the menu",
    "description": "%player% is currently lazy",
    "largeImageKey": "mclogo",
    "largeImageText": "It's Minecraft 1.16.3, but modded",
    "smallImageKey": "mclogo",
    "smallImageText": "%mods% mods installed"
  },
  "server_list": {
    "_comment": "This is called when the player is on the multiplayer Screen",
    "enabled": true,
    "state": "Searching for friends",
    "description": "%player% is looking for a server",
    "largeImageKey": "mclogo",
    "largeImageText": "It's Minecraft 1.16.3, but modded",
    "smallImageKey": "mclogo",
    "smallImageText": "%mods% mods installed"
  },
  "single_player": {
    "_comment": "This is called when the player is playing in single player mode",
    "enabled": true,
    "state": "Playing lonely mode",
    "description": "Currently in %world%",
    "largeImageKey": "mclogo",
    "largeImageText": "It's Minecraft 1.16.3, but modded",
    "smallImageKey": "mclogo",
    "smallImageText": "%mods% mods installed"
  },
  "multi_player": {
    "_comment": "This is called when the player is playing multi-player",
    "enabled": true,
    "state": "Playing online",
    "description": "Playing on %servername% (%ip%) with %players% players",
    "largeImageKey": "mclogo",
    "largeImageText": "It's Minecraft 1.16.3, but modded",
    "smallImageKey": "mclogo",
    "smallImageText": "%mods% mods installed"
  },
  "join_game": {
    "_comment": "This is called when the player is joining a game",
    "enabled": true,
    "state": "Joining Game",
    "description": "%player% is joining a game",
    "largeImageKey": "mclogo",
    "largeImageText": "It's Minecraft 1.16.3, but modded",
    "smallImageKey": "mclogo",
    "smallImageText": "%mods% mods installed"
  }
}
```

There are a couple of variables that can show some data from the game in your Rich Presence.

They can be used in "state", "description", "largeImageText" and "smallImageText".

Below is a list of variables with their function:

* %player% - Shows the Minecraft name of the player
* %world% - Shows the current world: For example overworld/nether/etc
* %mods% - Shows the total amount of installed mods
* %difficulty% - Shows the difficulty of the current game
* %position% - Shows the position of the player

Multiplayer only

* %ip% - Shows the IP/Address of the server the player is playing on
* %servername% - Shows the name of the server
* %players% - Shows the amount of online players (Excluding the current player)
* %maxplayers% - (1.12.2 only) - Shows the max amount of players on the server
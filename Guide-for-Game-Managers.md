This document outlines the responsibilities of Game Managers.

Game Managers:
- Are responsible for correcting anomalies in the game.
- Can still participate as players in addition to being Game Managers.
- Should either have both the `mmh.game` and `mmh.correction` permissions, or be a server operator.
- Should be familiar with how the game works. Read the [[Guide for Players]] if you are not familiar.

## Before the Game

- Familiarize yourself with all of the [[Operator Commands|Commands#operator commands]] that are available for you to use. Detailed instructions for using these commands will also be included below.
- Consider creating a new world to play in.
  - If you want to reuse your world, consider offsetting the world spawnpoint by 1000+ blocks
    so that you have a new area to play in using `/setworldspawn 1000 85 1000`, for example.
- Make sure the spawnpoint/starting area is in a playable area.
  - This is because all players will be teleported to the world spawn when the game starts.
  - You can use `/setworldspawn` to move the spawn point elsewhere.
  - Make sure there are enough resources in the area for everyone to survive initially
    (wood, stone, caves)
- Players can mess around as much as they want since their stats and inventory will be reset before the game starts, provided:
  - They do not gain an unfair advantage by exploring too far
  - They do not break blocks or open chests
- If you need to force everyone back to spawn, call the `/reset` command.
- If necessary, reset the teams using `/clearteams`.
- Once all players are present, create the teams.
  - To let the players select their own teams, use `/maketeams`.
  - To randomize the teams, use `/maketeams random`.
  - You can call `/maketeams` as many times as necessary to allow the players to balance themselves out. Each call allows the players to move teams once.
- Decide on and announce a winning objective for the Runners. Here are some examples:
  - "Short version": Acquire a Blaze Rod by killing a blaze. Blaze rods acquired from other places like chests don't count.
  - "Long version": Construct, activate and jump into an End Portal.
  - "Full speedrun version": Kill the Ender Dragon.

## Starting the game

- When everyone is ready, use `/startgame <seconds>` to start the game.
  - This command will reset everyone's positions, gamemodes, inventory and hunger,
    along with the world time and more.
  - <seconds> dictates how long (in seconds) of a headstart the Runners get
    before the Hunters can start chasing them.
  - The Hunters will be frozen during the countdown.
  - 60 is usually a good value for <seconds>, but you can adjust it if it's unfair to either side.
- You do NOT need to use the `/countdown` or `/reset` commands when starting the game, `/startgame` will call them for you.

## During the game

- Providing nothing goes wrong, during the game you only need to watch for if the Runners win.
- You don't need to check for the Hunters winning since the plugin will end the game automatically if that happens.
- However, the plugin CANNOT automatically detect if the Runners win, so you will need to use the `/stopgame` command if the Runners win.
- You should also use `/stopgame` anytime the game ends for any other reason (like a draw or time limit) so that the game-related functionality is disabled until the next game starts.

## Handling anomalies

To handle anomalies, you have the [[Operator Commands|Commands#operator commands]] at your disposal. You should read that wiki for general details on what the commands do. However, some commands or situations require more information - they are noted below.

### Crediting Kills & Eliminations

Sometimes, a player dies indirectly to another player. This would normally result in Minecraft broadcasting a death message like "Player_A tried to swim in lava whilst fighting Player_B" and Player B getting credited for the kill. 

However, if the game doesn't credit the kill to Player_B, you can use the `/creditkill <player>` to manually credit Player B on the scoreboard.

If the kill should have resulted in an elimination, you should instead use the `/eliminate <victim> <killer>` command instead. The `/eliminate` command will credit the kill automatically.

### Restoring Inventory

- The `/restoreinventory` command, when called, will immediately open an interface similar to if you open a chest with the player's inventory right before they died at the top.
- You should get the agreement of all other players prior to using this command.
- You should give a heads-up to the player before you call the command so they aren't surprised by the popup (or dismiss it by accident)
- The command cannot restore items that the player dropped manually.

### Moving a player to a different team

- `/maketeams` does not work while a game is in progress. If a player needs to switch teams midgame, use `/setplayerteam` instead.

## Suggestions and Improvements

If you have a suggestion for an improvement or modification to this guide, feel free to [open an issue](https://github.com/ricetech/MinecraftManhuntPlugin/issues/new) and flag it with the "Documentation" label.
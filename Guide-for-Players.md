This document is a guide on how to play Manhunt using the [Minecraft Manhunt Plugin](https://github.com/ricetech/MinecraftManhuntPlugin).

## Game Intro

- Two teams of players face each other - Runners and Hunters.
- The Runners are trying to complete a Minecraft advancement before getting killed by the Hunters (further information below).
- Runners who get killed by Hunters become Eliminated, and no longer contribute to the winning objective. However, they can still play and help the Runners!
- Everyone has unlimited lives.
- Everyone can track their teammates, but only Hunters can track opposing Runners/Eliminated players.
- Everyone starts with no items apart from a Compass for tracking players.
- If all Runners become Eliminated, the Hunters win.
- If the Runners complete their objective with at least 1 Runner surviving, the Runners win.
- An extra feature of this plugin is that deaths and kills are automatically tracked.
  - You'll notice the Deaths counter in the sidebar of the screen.
  - Kills can be viewed by holding TAB - the number of kills a player has is displayed next to their name.

## Game Versions

You can play Manhunt with any achievement/advancement set as the goal for the Runners.
Here are some examples to start you off:

- "Short version": Acquire a Blaze Rod by killing a Blaze. Blaze rods acquired from other places like chests don't count.
- "Long version": Construct, activate and jump into an End Portal.
- "Full speedrun version": Kill the Ender Dragon.

## Before the game

One player will need to take on the role of Game Manager to manage the game (usually a server operator).

The Game Manager can still participate as a normal player but they will have the additional responsibility of fixing any anomalies that occur during the game.
The assigned Game Manager should read the [[Guide for Game Managers|Guide for Game Managers]] in addition to this guide. Other players don't need to read that guide.

The rest of the pre-game process is as follows:
- Depending on what the Game Manager decides, the teams will either be randomized (requiring no action from you) or you will be asked to select a team by clicking a chat message.
- You can mess around as much (or as little) as you want before the game starts since your health, hunger, exhaustion, advancements, XP and inventory will get reset before the game starts. However:
  - Do not explore the world as this would give you an unfair advantage.
  - Do not break blocks or open chests.
    
## During the Game

This section is divided by team.

### All teams
- Only collect & craft what you need! Many players spend too much time on collecting resources and crafting tools that they don't end up using during the game.
- If you get separated from your team, use `/track` to locate one of your teammates so you can regroup.
  - Remember - `/track` does NOT update your compass automatically. To update your compass, right-click while holding it.
- During the day, your main focuses should be:
  - Regrouping with any separated teammates
  - Getting food
  - Getting wood
  - Getting any other resources that are unavailable underground or in The Nether
- Once night falls, you should aim to move into a cave to avoid the large numbers of hostile mobs on the surface. In caves, focus on:
  - Collecting ores
  - Smelting ores and food (you can split one player off to handle this)
  - Crafting armor, tools and weapons
  - Keeping an eye out for opposing players

- Make sure you have enough food, tools and resources before you enter The Nether.
- If you get lost in The Nether, you can use `/trackportal` to find your way back to your Nether Portal.

### Runners
- **Your goal is to complete the objective decided on before the game starts without each member of your team dying (being eliminated) to the Hunters.**
  - The Hunters can track your rough location, so you are always on the run.
  - Hunters know what direction you're in, roughly how far away you are and roughly how far above or below you are.
  - Only 1 Runner needs to survive long enough to complete the objective to win.
- You'll have a head start before the Hunters can come after you.
- During the head start period, aim to collect enough wood to make some tools, or a boat if you're near water.
- Seek out any structures such as villages close to spawn - they can contain valuable supplies.
  - Make sure to not spend too much time near the start area - try to get away soon to
    avoid dying early to the hunters.
- During the day, always work on increasing the distance gap with the Hunters. Only stop for resources when absolutely necessary.
  - Boats are a fast and cheap way to create a gap with the Hunters.
- During both day and night, work on building a Nether Portal once you have
  or almost have enough supplies to survive in The Nether.
  - Either find a lava pool to build one from, or a ruined portal.
- In the Nether, search for a Nether Fortress. Use the generation patterns to find
  them quicker:
  - Try to search diagonally east-west to increase your chances of finding
    the first fortress.
  - Once you find a fortress, search north-south to find more.
- Focus on collecting Blaze Rods from Nether Fortresses.
- Focus on killing Endermen for Ender Pearls.
  - Finding a Warped Forest biome can make this easier since more Endermen spawn there.
- If you die to a Hunter, you become Eliminated. See [What happens if I die?](#what-happens-if-i-die) for details on what types of dying count towards Elimination.
- If all Runners become Eliminated, you lose.

### Eliminated
- If you're eliminated, your first job is to regroup with the surviving Runners since you won't be allowed to teleport.
- You still count as a member of the Runners team - meaning you can track each other.
- While regrouping, you cannot distract or attack Hunters. You must be fighting alongside the Runners to engage Hunters.
  - Likewise, Hunters cannot attack you unless you are with the Runners.
- Nothing happens in the context of winning or losing the game if you die while already Eliminated.
- You **cannot** directly contribute to the game objective. Here are some examples:
  - If the objective is to kill the Ender Dragon, Eliminated players cannot attack the Ender Dragon, Endermen in the Overworld/The Nether or collect Ender Pearls/Eyes of Ender. They can, however, attack Endermen in The End.
  - If the objective is to acquire a Blaze Rod, Eliminated players cannot attack Blazes or carry Blaze Rods to a
  surviving Runner.
- You can still contribute in other ways provided you don't contribute to the objective itself.
  Here are some examples of permitted actions:
  - Fighting Hunters (as long as you're with the surviving Runners)
  - Collecting, crafting and smelting resources for yourself or for Runners
  - Communicating with Runners
  
### Hunters
- **Your goal is to eliminate all of the Runners by killing (eliminating) each of them at least once before they can complete their objective.**
- You cannot do anything (including collect resources) during the head start period.
- You have the power to track Runners. Runners (and Eliminated) CANNOT track you, but you can track them using `/track <name>`.
- Try organizing your team so that each player is always tracking a different Runner. This can help you notice if a Runner is separated from the group, which you can play to your advantage.
- After the head start period, work on collecting just enough resources to make tools and weapons.
- Since you are always chasing after the Runners, you must be as efficient as possible when deciding how many resources to collect.
  - Collecting less resources can be to your advantage if it allows you to
  catch up to the Runners earlier and catch them off-guard.
- During the day, always focus on catching up to the Runners.
- Instead of chasing the Runner's Nether Portal, consider building your own if the Runners are far away.
- Eliminated players cannot attack you if they aren't with the rest of the Runners. Likewise, you cannot attack them if they're trying to regroup. Once they're with the Runners, they can attack and be attacked like Runners.
  
## Endgame

- The game ends if:
  - The Runners achieve their objective (Runners Win)
  - All of the Runners become Eliminated (Hunters Win)

## What happens if I die?

If a player dies, the circumstances of the death determine what happen next.

If the plugin detects that you died to a player (Case 1 below), you will have to restart from spawn. If you are a Runner, you will automatically be eliminated.

If the plugin isn't sure of how you died, it will send you a chat message asking you to confirm how you died.
- Click on [Player] if your death matches Case 1
- Click on [Intentional] if your death matches Case 2
- Click on [Natural Causes] if your death matches Cases 3 or 4

**NOTE:** "Natural causes" refers to any death not caused by another player. This includes:
- Fall damage
- Environmental damage, including fire, suffocation & lava
- Neutral/Hostile mobs

__Case 1: No teleporting is allowed AND Runners ARE eliminated if a player:__

- Dies to an attack by another player
- Dies to an attack by a tamed mob belonging to another player
- Dies to natural causes *by accident* while running away from, or in combat with a member of the opposing team
- Dies to natural causes *intentionally* while running away from, or in combat with a member of the opposing team
- NOTE: Runners will be Eliminated even if they were killed by a teammate!

__Case 2: No teleporting is allowed but Runners are NOT eliminated if a player:__

- Dies to natural causes *intentionally* while NOT in combat or running from a member of the opposing team

__Case 3: Players are allowed to teleport to a teammate (Runners are NOT eliminated) if they__:

- Die to natural causes *by accident* while not in combat or running away from a member of the opposing team

__Case 4: Players are allowed to teleport to a teammate (Runners are NOT eliminated) AND have their inventory restored if they__:

- Die as a result of server or client lag
- Players can also get their inventory restored if the opposing team agrees to it.

**NOTE:** If a player has no teammates to teleport to, they are allowed to teleport to the location of their death
and are given invincibility for a set period of time (usually 25 seconds).

## Other Rules

- **Beds**: 
  - If you come across another player's bed, you may either destroy the bed or leave it alone.
  However, do NOT spawn camp the bed.
- **Beds in The Nether**:
  - Should not be used.
  - Some plugins such as [EssentialsX Protect](https://essentialsx.net/) can disable this for you.
- **Commands**: 
  - Should not be used aside from commands provided by this plugin and Minecraft's built-in communication/chat commands.
- **Dropped Items**: 
  - May be picked up by or destroyed by any player.
- **Portals**: 
  - Don't trap portals.
  - The plugin grants Fire Resistance to players using portals in case lava is near the portal exit.
- **Restoring Inventories**: 
  - Can be restored by an operator using the `/restoreinventory` command if items were lost to a cause such as lava.
  - All players should agree on the usage of this command before it is used.
  - If another player has picked up items from a restored inventory, they should be discarded since they are now
  duplicates.
- **Spawn Protection**:
  - No player on any team should spawn camp. If two opposing players encounter each other near spawn, they should
  ignore each other and proceed directly back towards their teammates or to collecting resources.
  - Players taking advantage of this rule should not exploit it. Do not distract the other player and make a hasty
  effort to return to your teammates, stopping only if you need resources or food.

## Suggestions and Improvements

These instructions and rules are only a guideline - feel free to modify them to suit your playstyle.

If you have a suggestion for an improvement or modification to this guide, feel free to [open an issue](https://github.com/ricetech/MinecraftManhuntPlugin/issues/new) and flag it with the "Documentation" label.
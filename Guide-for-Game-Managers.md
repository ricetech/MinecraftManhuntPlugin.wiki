## Before the Game

- Consider creating a new world to play in.
  - If you want to reuse your world, consider offsetting the world spawnpoint by 1000+ blocks
    so that you have a new area to play in using `/setworldspawn 1000 85 1000`, for example.
- Make sure the spawnpoint/starting area is in a playable area.
  - This is because all players will be teleported to the world spawn when the game starts.
  - You can use `/setworldspawn` to move the spawn point elsewhere.
  - Make sure there are enough resources in the area for everyone to survive initially
    (wood, stone, caves)
- Once all players are present, create the teams.
  - To let the players select their own teams, use `/maketeams`.
  - To randomize the teams, use `/maketeams random`.
- Decide on a winning objective for the Runners. Here are some examples:
  - "Short version": Acquire a Blaze Rod by killing a blaze. Blaze rods acquired from other places like chests don't count.
  - "Long version": Construct, activate and jump into an End Portal.
  - "Full speedrun version": Kill the Ender Dragon.
- When everyone is ready, use `/startgame 60` to start the game.
  - This command will reset everyone's positions, gamemodes, inventory and hunger,
    along with the world time and more.
  - The number dictates how long (in seconds) of a headstart the Runners get
    before the Hunters can start chasing them.
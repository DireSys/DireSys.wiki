> We should keep the design of the game as simple as possible. I think the goal of the jam should be to create atmosphere.
>
> Game loop:
>
>   Handle input:
>     Input should be handled by (1) the game, (2) the scene, and (3) entities/controllers
>   Update controllers:
>     Controller actions (animation, AI, physics, etc.) based upon latest world state.
>   Resolve collisions:
>     If input or update moved the character, monster, etc., fire appropriate callbacks based on collision.
>   Render:
>     We should perform multiple rendering passes:
>       * Background (floors, walls, etc.)
>       * Foreground (player, particles, etc.)
>       * Lighting (bitmask)
>       * HUD (if applicable)
> 
> Level Design:
>
>   Ambitiously, we could shoot for 3 levels for the jam.
>   Each level should require some problem solving, backtracking, etc. For example, opening locked doors, shutting off security systems, turning on power, running from monster, etc. We can organize the level progression first, then apply the progression when laying out the rooms, etc.
>   We should introduce a new mechanic or advance the atmosphere each level.
>   The monster AI should create some suspense with noise, knowing when to do it (with some randomness, of course), as well as know when to appear (e.g. using a cooldown, or collision events).

-- @jkiv (13:26 2016/09/29)
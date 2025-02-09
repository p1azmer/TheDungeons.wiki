# Dungeon Stages

Before we begin setting up the dungeon and its parts, let's first understand how the dungeon generation process works.

The dungeon goes through several stages of generation:
Stage | Description
------------ | -------------
FREEZE | All active dungeons are queued up and waiting their turn.
CHECK | All active modules like location generation, announcements, chests, commands, schematics, holograms, spawn points, and mobs are verified.
PREPARE | The dungeon is being created in the world.
CLOSED | The dungeon has spawned but is not open yet.
WAITING_PLAYERS | Players can enter the dungeon area and explore.
OPENING | The dungeon opens and the chests fill with rewards, mobs appear, and holograms are set up.
OPENED | The dungeon is fully open and mobs/effects are activated.
DELETING | All active modules are cleaned up; the dungeon closes and gets deleted soon after.
CANCELLED | This stage occurs if something goes wrong.
REBOOTED | The dungeon resets and returns to the FREEZE stage.

You can view these different stages by clicking on the **Stage Settings** icon in the dungeon settings menu.<br>
<img src="https://github.com/ladyrayne10/dungeons/blob/496e5af5567c848e9505b3dc949cfdbfa93f4036/dungeon_stage_menu.png">

You can set timers to each of these stages but we'll get to part later on.
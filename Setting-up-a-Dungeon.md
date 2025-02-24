
***

Before we begin setting up the dungeon and its parts, let's first understand how the dungeon generation process works.<br>

Dungeons are created through a series of different stages. These stages handle the different processes that the dungeon has to pass in order to spawn and run correctly.

## Stage Settings

The different stages of dungeon generation are as follows:
Stage | Description
------------ | -------------
FREEZE | All active dungeons are queued up and waiting their turn.
CHECK | All active modules like location generation, announcements, chests, commands, schematics, holograms, spawn points, and mobs are verified.
PREPARE | The dungeon is being created in the world.
CLOSED | The dungeon has spawned but is not open yet.
WAITING_PLAYERS | Players can enter the dungeon area and explore.
OPENING | The dungeon opens and the chests fill with rewards, mobs appear, and holograms are set up.
OPENED | The dungeon is fully open and mobs/effects are activated.
DELETING | All active modules are cleaned up; the dungeon closes and gets deleted.
CANCELLED | This stage occurs if something goes wrong.

You can view these different stages by clicking on the **Stage Settings** icon in the dungeon settings menu.<br>
<img src="https://github.com/ladyrayne10/dungeons/blob/496e5af5567c848e9505b3dc949cfdbfa93f4036/dungeon_stage_menu.png">

You can set timers to each of these stages but we'll get to part that later on.<br>

## Main Settings
The next thing you need to know is the main settings for the dungeon. These settings control how your dungeon works.<br>
<img src="https://github.com/ladyrayne10/dungeons/blob/7bb93bb079ea27c6b80c92de72474fc2da2daddb/dungeon_main_menu.png">

It will allow you to:<br>
* Enable or disable the dungeon instance you created<br>
* Use a click timer for the dungeon<br>
* Allow players into the dungeon area when it's close<br>
* Specify the number of online players needed to activate the dungeon<br>
* Choose which mobs spawn in the dungeon<br>

### Enabled Dungeon
When you create a new instance of a dungeon, this setting is enabled by default.<br>
Clicking the icon toggles between Yes and No. You can leave this as is but I highly recommend<br>
setting this to "No" if you are creating a dungeon for the first time.<br>
Setting this option to "No" will stop the dungeon from generating in the world.<br>
<img src="https://github.com/ladyrayne10/dungeons/blob/09a4948622309a82e869e5f46b14cd58fb08a5dc/dungeon_enable.png">

### Click Timer
_(wiki entry in progress)_

### Player Roaming (Let players when close)
_(wiki entry in progress)_

### Minimal Online
_(wiki entry in progress)_

### Dungeon Mobs
_(wiki entry in progress)_
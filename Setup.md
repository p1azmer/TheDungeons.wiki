> [!IMPORTANT]
> Make sure you have the following plugins installed on your server:<br>
> * WorldEdit or FAWE
> * [Plazmer Engine](https://github.com/getplusm/Engine) (download the latest version)
>
> The plugin may not function properly if you do not have these additional plugins installed.

# Installation
1. Download the latest version of **TheDungeons** plugin via this [**Modrinth**](https://modrinth.com/plugin/dungeons) or [**Spigot**](https://www.spigotmc.org/resources/%E2%9A%94%EF%B8%8Fthedungeons-automatic-generation-in-any-world.111120/) link.
2. Place the downloaded plugins into your server's `plugins` folder.
<br>

Once installed, the plugin should run and come with a pre-built instance of a dungeon called **Preview Dungeon**.<br>
You can use this for testing out the plugin or you can create a new dungeon from scratch.

To open the dungeon GUI, you need only one action - enter the command `/dungeon editor` in the chat.<br>

A menu will appear where you can see the settings for the dungeon.<br>
<img src="https://github.com/ladyrayne10/dungeons/blob/1601c60d7b7fb097f87592c96b1e905e36fc5bef/dungeon_settings.png"><br>

Here you can do the following actions:<br>
* Create and setup the dungeon<br>
* Add and edit the dungeon announcements using the **Announce Editor**<br>
* Add and edit the keys that can be used in the dungeons<br>
* Add and edit the mobs that spawn in the dungeons using the **Mob Editor**<br>

***

# Creating a Dungeon
To start creating a new dungeon instance, click on the "Dungeons" icon. This will open the dungeon settings.<br>
<img src="https://github.com/ladyrayne10/dungeons/blob/d38574d68b9b542775870a78d2574441ae18a888/dungeons_menu.png"><br>

At the bottom of the dungeon settings menu, click on the "New Dungeon" icon to initiate a new dungeon instance.<br>
<img src="https://github.com/ladyrayne10/dungeons/blob/1601c60d7b7fb097f87592c96b1e905e36fc5bef/create_new.png"><br>

The dungeon settings menu will close, and you will be prompted to enter the dungeon ID in the chat.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/f0ae6c14-1d84-4ca0-b64d-2780caa76c42" width="720" height="400"><br>

> [!NOTE]
> _If you haven't decided on a dungeon ID yet, you can click **[Exit Edit Mode]** to return to the dungeon settings menu._

For this tutorial, we'll use "dungeon_test" as the new dungeon ID, but you can choose your own.<br>
<img src="https://github.com/ladyrayne10/dungeons/blob/1601c60d7b7fb097f87592c96b1e905e36fc5bef/create_dungeonID.png"><br>

Once you've typed the dungeon ID, send it in chat by pressing enter and a new dungeon instance will be created! 👍<br>
<img src="https://github.com/ladyrayne10/dungeons/blob/1601c60d7b7fb097f87592c96b1e905e36fc5bef/new_dungeon_instance.png"><br>

By default, the dungeon name will use the dungeon ID you typed in followed by a "Dungeon" suffix.<br>
You can change this later when you set up the display name for the dungeon.<br>

***

# Setting up the Dungeon
Before we begin setting up the dungeon and its parts, let's first understand how the dungeon generation process works.

## Stage Settings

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
When you create a new instance of a dungeon, this setting is enabled by default. Clicking the icon toggles between Yes and No.<br>
You can leave this as is but I highly recommend you set this setting to "No" if you are creating a dungeon for the first time.<br>
Setting this option to "No" will also stop the dungeon from generating in the world.<br>
<img src="https://github.com/ladyrayne10/dungeons/blob/09a4948622309a82e869e5f46b14cd58fb08a5dc/dungeon_enable.png">

### Click Timer
_(wiki entry in progress)_

### Player Roaming (Let players when close)
_(wiki entry in progress)_

### Minimal Online
_(wiki entry in progress)_

### Dungeon Mobs
_(wiki entry in progress)_

***

**_Now I will tell you how to set up a dungeon 👇_**

Select a dungeon item, then in the menu that opens, select any of the dungeons you need and click on it (in the menu, when you hover over an item, its name, ID and a brief description of the dungeon will be written)<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/11bc3b7d-a5ce-4a5f-a2ef-e59cb63e6abf" width="560" height="350"><br>

You are in the main settings menu of your dungeon, there are many tabs and minor settings in the same menu.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/37ee332e-8216-4798-b203-77ccd6d66c69" width="560" height="350"><br>

**Item - Name** ⚊ This setting allows you to change the name of your dungeon online, which is very convenient for many.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/0ceab2a9-0e88-4c7c-9688-19679087eea1" width="560" height="350"><br>

**Item - Attached Keys** ⚊ This setting is responsible for what keys the player needs to activate or open this dungeon.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/b990a9bd-fa0a-437e-9c7a-54debaa4d343" width="560" height="350"><br>

**Item - Open Hologram Text** ⚊ This is one of the settings for the dungeon holograms, specifically the text that is displayed when the dungeon is in the open stage after activating it. You can use different placeholders from another wiki tab.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/cb02c143-1f8f-40f9-837f-5e842b3165b2" width="560" height="350"><br>

**Item - Close Hologram Text** ⚊ This is the second type of hologram, which is responsible for the stage when the dungeon is already open by the players and the closing stage is underway.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/5398a42d-6937-467b-9fe5-b9a6ea8a460d" width="560" height="350"><br>

**Item - Wait Hologram Text** ⚊ The third and final type of hologram is when the dungeon is waiting to be opened. Whether it's opening by time or when a player clicks.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/ad708d6f-3894-42a0-aac9-02564c199a25" width="560" height="350"><br>

**Item - Hologram Y Offset** ⚊ This setting allows you to adjust the position of the hologram along the Y axis.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/316213f8-27ff-4858-b4e9-1622d2433568" width="560" height="350"><br>

**Item - Schematics** ⚊ This item allows you to specify which schematics this dungeon will use to display in the world. You can create any design, then save it using the WorldEdit or FAWE plugins and drop it into the plugin folder in /schematics/.
> 📍 If your schematic doesn't fit, the plugin will let you know.

<img src="https://github.com/getplusm/Dungeons/assets/48393153/a964d832-7aae-49fa-b381-c4c247040475" width="560" height="350"><br>

**Item - Opening Type** ⚊ The plugin currently supports two types. The first type is CLICK - Opens the dungeon when the player clicks on it. The second type is a TIMER - Opens the dungeon by time after it appears (the time is configured in the config)<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/e10657d1-a411-4cc2-b158-c692f1e693f2" width="560" height="350"><br>

**Item - Click Timer** ⚊ This setting is responsible for whether two types of opening will be used at the same time, that is, if yes, then when you click on a dungeon, the time before it will be opened will be activated.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/25e42f25-01ec-46de-ad89-45f9973b8938" width="560" height="350"><br>

**Item - Big Chest** ⚊ This setting is responsible for whether the dungeon chest will be small or large.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/29698ab8-0a3e-486c-bd37-46a03c575d3b" width="560" height="350"><br>

**Item - Random Slots** ⚊ This setting is responsible for whether the dungeon chest will be filled in random order, or whether all items will fill the chest for each slot in order.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/593e87bd-646d-4fd5-a597-861f59bf66fc" width="560" height="350"><br>

**Item - Underground** ⚊ This setting controls whether the dungeon is allowed to spawn underground. If not, the dungeon will only appear on the ground.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/be735770-4f61-41fc-b257-4d1d938c69ef" width="560" height="350"><br>

**Item - Blocks & Search Radius** ⚊ This setting is responsible for how many chest blocks will be used in the schematic, and also, this is the search radius for these chests (it is multiplied by the radius of the region).<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/6e56ffb1-2449-44a6-8915-85edb1a0e82c" width="560" height="350"><br>

**Item - Chest Block** ⚊ This setting controls which item the dungeon will use as the chest that players will activate.
> 📍 If this material is not in the schematic, the dungeon will not work!

<img src="https://github.com/getplusm/Dungeons/assets/48393153/48df224e-591f-4374-bf58-bda964187a16" width="560" height="350"><br>

**Item - Rewards** ⚊ This is the rewards tab, where you can set any items, their number and the chance of their appearance in the dungeon chest.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/371291a6-7a35-4c4c-8d0d-12bc35d7ffd4" width="560" height="350">
<img src="https://github.com/getplusm/Dungeons/assets/48393153/b8a6efef-82bf-4097-ae4d-479cb7ffe40e" width="560" height="350">
<img src="https://github.com/getplusm/Dungeons/assets/48393153/1a05cc4a-fd87-4a46-8b35-67493dfaa62f" width="560" height="350">
<img src="https://github.com/getplusm/Dungeons/assets/48393153/16ce177b-61c1-4a8f-805a-e6337aea43d2" width="560" height="350"><br>

**Item - Region** ⚊ This dungeon region setting. It has a setting for the name of the region (for now only for WG), a setting for enabling / disabling the region, a setting for ignoring air, the radius of this region (it is multiplied by 2) and flags for the region (for now only for WG).<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/73a9c450-2afc-4cfb-a7db-e6938e01374c" width="560" height="350">
<img src="https://github.com/getplusm/Dungeons/assets/48393153/debddc4b-852d-4899-99cd-1b9793d044d2" width="560" height="350">
<img src="https://github.com/getplusm/Dungeons/assets/48393153/a174dd3b-2be2-4574-8e9c-618a27f0005c" width="560" height="350">
<img src="https://github.com/getplusm/Dungeons/assets/48393153/92c7052a-4aa8-4b01-a423-1111b233d243" width="560" height="350">
<img src="https://github.com/getplusm/Dungeons/assets/48393153/354a95af-a29e-462e-8bd2-65c1673c7aa6" width="560" height="350">
<img src="https://github.com/getplusm/Dungeons/assets/48393153/cf4afe56-39cc-4cd7-b786-4fa95673ba64" width="560" height="350"><br>

**Item - Effects** ⚊ This is a region effects setting. In it, you can add buffs or debuffs to the dungeon region. There is a setting for the duration and strength of the effect.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/e2c75dba-0df0-4679-8080-d9b3e9da6f3e" width="560" height="350">
<img src="https://github.com/getplusm/Dungeons/assets/48393153/44d0ea1d-e535-4796-954c-d6bb7e9719c6" width="560" height="350">
<img src="https://github.com/getplusm/Dungeons/assets/48393153/c7b0419c-0f3d-4ad6-8e5d-c64e761d25d3" width="560" height="350">
<img src="https://github.com/getplusm/Dungeons/assets/48393153/0debab63-fa99-499e-b5a3-a2ad9d6eda25" width="560" height="350"><br>

**Item - Minimal Online** ⚊ This setting is responsible for what should be online on the server so that this dungeon can appear.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/8f5bcecd-7524-4ada-8f03-26f9e376134e" width="560" height="350"><br>

>  👏This completes the dungeon setup. If there are any mistakes or misunderstandings, I'm waiting for you in [my discord channel](https://discord.gg/ajnPb3fdKq), and then we move on to setting up the keys.

<br>

# Key settings
In order to proceed to setting the keys, you need to write the command /dungeon editor.<br>
In the menu that opens, select the right item - the keys.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/28bf3e70-ad5a-475f-9be4-24e248a36112" width="560" height="350"><br>
To create a key, click on the item "Create Key" and similarly with the creation of a dungeon - enter the ID for the key.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/b1af365d-d590-4a4a-b2df-137c6fb897d7" width="560" height="350"><br>
To set up a key, select the key you need and click on it.<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/b848b126-8012-46cb-8efc-f55d74686c5f" width="560" height="350"><br>
In the menu that opens, you have the setting for the name of the key and the Item.<br>
To change the name, simply click on the item and enter the name you need into the chat.<br>
To change a key item, take any item from your inventory and put it in the item for the key.<br>
I draw your attention to the fact that in the item only the name of the key will be changed to yours, but the description and texture will not be affected!<br>
<img src="https://github.com/getplusm/Dungeons/assets/48393153/7a9abe16-61ae-46d6-9472-da384f22d1ec" width="560" height="350">
<img src="https://github.com/getplusm/Dungeons/assets/48393153/9fbf8ddf-0a9d-4c68-b115-0fb52f89a9f0" width="560" height="350"><br>


***

## Congratulations, your dungeon is up and running!
If you have any suggestions or found a bug, please visit me [in my discord channel](https://discord.gg/ajnPb3fdKq).
***
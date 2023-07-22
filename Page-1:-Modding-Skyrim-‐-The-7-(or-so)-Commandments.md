# COMMANDMENTS OF SKYRIM MODDING
## 1. DON'T ADD/REMOVE/UPDATE MODS MID-PLAYTHROUGH
### 1.1 Best Practice
Never do any change to your modlist, that is the safest way. 

You can, and should create new saves everytime you make a change. If you just want to test something, you can also type `coc riverwood` in the console from the main menu, before loading a save or creating a new one, it will place you directly on the map with a default character.


### 1.2 Mods unsafe to change mid-playthrough
Mid-playthrough, avoid:
* any mod with scripts like the plague, unless explicitely confirmed by the mod author to be safe. Even so, be cautious.
* Updating any mod than changed from ESP to ESL or ESP-flagged-ESL (ESPFE): If you had a mod that was ESP loaded in your save, you cannot make it ESL/ESPFE and load that save. Make sure to ESLify mods before you add them.


### 1.3 Mods safer to change mid-playthrough
There are some types of mods that are **_generally_** safe to add/remove/update mid-playthrough
* MESHES & TEXTURES
* ANIMATION (if not scripted): DAR-OAR based mods for example are safe to add and remove at any time
* Most SKSE DLL mods (**read mod pages to confirm**! The mod author should explicitely say when their mod cannot be installed mid playthrough)
* Weapons & Armour mods (when they don't have a scripted distribution)


### 1.4 FALLRIM TOOLS IS NOT MAGIC, IT IS A LAST RESORT
Fallrim tools Resaver can recover a save, but it is a destructive process that can break saves permanently. 
It should only be used as a last resort to clean the save.

You can however have a look in your saves with it, it could show potential script bloat building up, you may be able to take corrective actions before it gets too bad.


***

## 2. READ MOD PAGES
This is a no-brainer. Don't be lazy, read the mod pages, specifically all there is to do with requirements, installation and compatibility. You may want to have a look in the Posts or Bugs sections, before you install a mod.

Most issues can be avoided by simply doing that.


***


## 3. USE MOD ORGANISER 2
Anyone who knows how to mod will recommend Mod Organiser 2 (MO2) over Vortex for Skyrim. If you are still on NMM (Nexus Mod Manager), swap as soon as possible.
MO2 can also be fully integrated with the nexus, allowing you to download mods directly in its download folder, and installing.

Good news, moving from Vortex to MO2 can be simplified greatly using this new tool!
https://www.nexusmods.com/skyrimspecialedition/mods/87160


There are several reasons why MO2 is better:


### 3.0 Does Not Touch Your Skyrim Folders
MO2 does not place files directly in your Skyrim Data folder. As such, you will NEVER have to reinstall Skyrim because of a mod messing up in there.

### 3.1 Easier Conflict Resolution
It allows for a more granular control over conflicts. It provides a clear interface for conflicts management, much clearer than Vortex's quite frankly very confusing visual map... 
It also allows hiding/deleting specific conflicting files in mods, which Vortex does not allow.

### 3.2 Mods Have a Priority
MO2 allows you to sort by priority, which allows a clearer understanding of which mod would potentially win conflicts, giving a clearer view on your entire list.

### 3.3 More Filtering Options
MO2 provides a lot of easily accessible options to filter your mod list, including filtering out by mods containing SKSE plugins, etc
You 

### 3.4 Easy Exporting of Your Modlist and Load Order
MO2 has an export function for your modlist.
You can then use this in modwatchto share that when needed: https://modwat.ch/ 

### 3.5 Has a Number of Helpful Plugins
MO2 has some very neat plugins to help on your modding journey.
* Grass precache: see 
* Root Builder: manage files in your skyrim root folder within MO2. That includes SKSE, ENB, Reshade, ... 
* Crash Log Viewer (only for Crash Logger, not .Net Script Framework)


***

## 4. STAY ORGANISED
### 4.1 Use Separators

Check this mod: Better Separators For Mod Organizer 2 (MO2) https://www.nexusmods.com/skyrimspecialedition/mods/79426


### 4.2 Avoid merging when installing
When you install mods that have several files, it is advisable to install each as a separate mod, for easier tracking. 
Of course, feel free to select Merge on the popup if you are fine with grouping them all into one mod... Be careful of updates though!


### 4.3 Create Output Mods for your Tools
Nemesis should be setup in a certain way in MO2, see this https://github.com/TheOneAndOnlyJ3w3ls/Nemesis-tutorial/wiki/How-to-setup-Nemesis-properly-in-MO2

Apply the same logic as above for all of your tools, the goal is to declutter your overwrite folder.
Ideally each tool that outputs files should get its own Output mod. That applies to SSEEdit, Wrye Bash, Bodyslide, Mator Smash...


### 4.4 KEEP YOUR OVERWRITE CLEAN
This goes in tandem with the previous point. Your overwrite folder should be empty or near empty. You can create an output mod for all mod settings or MCM config files that are generated at runtime (those will appear in overwrite too).

***

## 5. USE LOOT TO SORT PLUGINS (WITH CUSTOM RULES)
Use LOOT for proper sorting of plugins. However, do note that LOOT will make a few mistakes, especially if your plugins list goes up in the few hundreds/in the thousands. 

You will have to learn how to create custom rules, so that LOOT sorts some specific stuff properly (for example: Northern Road patches). Always double-check the load order after sorting with LOOT. If you see mods sorted incorrectly, you can force plugins to get sorted correctly

***

## 6. LEARN THE TOOLS OF THE TRADE
This will help you immensely in conflict resolution and debugging your game.
### 6.1 xEdit/SSEEdit
This is one of the most useful tool you will need. 

### 6.2 Wrye Bash


### 6.3 Cathedral Asset optimizer (CAO)


### 6.4 BSA Extractor
A Bethesda Softworks Archive (BSA) file is a compressed file (like a ZIP) that bbethesda games use to store assets. This tool can allow you to unpack those files. Note that MO2 has a built-in way to do that:

![image](https://github.com/TheOneAndOnlyJ3w3ls/Nemesis-tutorial/assets/127792510/f0bbf459-1696-4992-a83f-bab69c15fdaa)


### 6.5 BethINI


### 6.6 Bodyslide and Outfit Studio


### 6.7 EasyNPC


### 6.8 DynDOLOD


### 6.7 ...



***

## 7. RESPECT MOD AUTHORS (AND HELPFUL PEOPLE)
One very annoying and quite appalling trend is the entitlement and rudeness of mod users towards mod authors. You are NOT entitled to any support, you are NOT entitled to a second of their time. If a mod does not work as you expect, be kind, be polite, and be helpful towards the mod author. Treat them with respect, as they often have put a lot of hours into creating mods, and shared them with you, most of the time free of charge. That comment also applies to paywalled mods, however! 


***
***


# OTHER GOOD PRACTICES
## Get mods for your game version
With the Anniversary update, Bethesda caused a lot of confusion in the modding community, as it broke a lot of mods. While most have been ported/are now supported, there is still a lot of confusion between the game versions.

Skyrim SE = 1.5.97

Skyrim AE = 1.6.x, even if you don't have the Anniversary DLC content.

You need to get mods that match your game version. On AE, check the mod page to find out if the mod is compatible with AE. 
If not, check the Requirements section on the nexus page in the "Mods that require this file". Look for NG or AE versions of the mods.
 
IF NONE EXIST: DON'T PERSTER THE AUTHOR FOR AN UPDATE, IT IS POINTLESS AND COUNTER PRODUCTIVE!


## Do not merge, ESLify
Do not merge plugins. This is an outdated practice, and should only be used in extreme cases (massive amount of mods, in the several thousands) and only with mods you know won't ever update and don't have any dependency.

Instead, use the process of ESLifying (flagging ESP files as ESL), so that they do not count towards the max of 254 ESP+ESM (you can have up to 4096 ESL plugins if I am not mistaken).

Do note that not all plugins should be flagged ESL.

Have a read here:
https://www.nexusmods.com/skyrimspecialedition/articles/4514



## ABOUS FNIS AND NEMESIS
Let's make it simple: don't use FNIS, use Nemesis instead. While some older mods may still list FNIS as a requirement, Nemesis has a way to have them work without any issue (other than for bestiality mods, which I do not condone).

Remove all traces of FNIS and of its output, and move on to Nemesis.

Here is how Nemesis should be installed: https://github.com/TheOneAndOnlyJ3w3ls/Nemesis-tutorial/wiki/How-to-setup-Nemesis-properly-in-MO2



## ABOUT HDT-SMP
Use Faster HDT-SMP (FSMP), not the original "HDT-SMP" mod. It is outdated, and fully replaced by FSMP. Older mods may list the old one as a requirement but don't worry, FSMP fully replaces it.

However, a word of warning: using HDT-SMP will have an impact on your FPS, especially the more mods you install with SMP clothing or hair, and how many NPCs wear them around you.

FSMP's download page is a little cluttered, but I would recommend getting version 1.50.9-rc1 or above (at the time of writing). This version has a significant improvement built-in, in that it will offload the calculations on another core than the main one Skyrim uses. This should help with performance in dense areas with high drawcalls on top.


## ABOUT DAR AND OAR
Just upgrade to Open Animation Replacer (OAR). 

It is better than Dynamic Animation Replacer (DAR) in every way:
* it is retro-compatible with all DAR mods
* it has a user interface that allows you to view and edit animation conditions **ingame**, and view which animations play at any given time with an animation log.
* it is open source, and built on Commonlib NG, meaning it will live on longer thanks to the support of the community


## ABOUT GRASS PRECACHE AND GRASS LOD
There is a lot of confusion between the two. They are not one and the same. 

A grass precache (or grass cache) is something that must be generated using the tool on No Grass In Objects mod page. A Grass cache allows the game to read the grass on a file stored on the disk, rather than generating it on the fly as in vanilla Skyrim. As such, on its own, it allows gaining in stability (less stutter) when you change cells ingame, as reading the grass precache is faster than generating it on the fly.

A grass cache can then be **_used_** by DynDOLOD to create grass LOD. This will allow you to have grass far away (infinite grass). Grass LOD have an impact on FPS, sometimes quite significant depending on the chosen grass density or the grass itself. 


***
***


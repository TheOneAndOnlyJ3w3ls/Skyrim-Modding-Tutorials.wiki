# COMMANDMENTS
## 1. DON'T ADD/REMOVE/UPDATE MODS MID-PLAYTHROUGH
### BEST PRACTICE
Never do any change to your modlist, that is the safest way. Avoid changing any mod with scripts like the plague mid playthrough!

You can, and should create new saves everytime you make a change. If you just want to test something, you can also type `coc riverwood` in the console from the main menu, before loading a save or creating a new one, it will place you directly on the map with a default character.

### MODS THAT CAN BE CHANGED MID-PLAYTHROUGH
However, there are some types of mods that are **_generally_** safe to add/remove/update mid-playthrough
* MESHES & TEXTURES
* ANIMATION (if not scripted): DAR-OAR based mods for example are safe to add and remove at any time
* Most SKSE DLL mods (**read mod pages to confirm**! The mod author should explicitely say when their mod cannot be installed mid playthrough)
* Weapons & Armour mods (when they don't have a scripted distribution)

### MODS THAT CANNOT BE CHANGED MID-PLAYTHROUGH
Avoid mods with scripts, unless explicitely confirmed by the mod author to be safe. Even so, be cautious.


### FALLRIM TOOLS IS NOT MAGIC, IT IS A LAST RESORT
Fallrim tools Resaver can recover a save, but it is a destructive process that can break saves permanently. 
It should only be used as a last resort to clean the save.

You can however have a look in your saves with it, it could show potential script bloat building up, you may be able to take corrective actions before it gets too bad.


## 2. READ MOD PAGES
This is a no-brainer. Don't be lazy, read the mod pages, specifically all there is to do with requirements, installation and compatibility. You may want to have a look in the Posts or Bugs sections, before you install a mod.


## 3. USE MOD ORGANISER 2
Anyone who knows how to mod will recommend Mod Organiser 2 over Vortex for Skyrim. If you are still on NMM (Nexus Mod Manager), swap as soon as possible.
There are several reasons why.

### CONFLICT RESOLUTION
It allows for a more granular control over conflicts. It provides a clear interface for conflicts management, much clearer than Vortex's quite frankly very confusing visual map... 
It also allows hiding/deleting specific conflicting files in mods, which Vortex does not allow.

### MODS HAVE A PRIORITY
MO2 allows you to sort by priority, which allows a clearer understanding of which mod would potentially win conflicts, giving a clearer view on your entire list.

### MORE FILTERING OPTIONS
MO2 provides a lot of easily accessible options to filter your mod list, including filtering out by mods containing SKSE plugins, etc
You 

## 4. STAY ORGANISED
### USE SEPARATORS

Check this mod: Better Separators For Mod Organizer 2 (MO2) https://www.nexusmods.com/skyrimspecialedition/mods/79426


### AVOID MERGING DOWNLOADS
When you install mods that have several files, it is advisable to install each as a separate mod, for easier tracking. 
Of course, feel free to select Merge on the popup if you are fine with grouping them all into one mod... Be careful of updates though!


### CREATE OUTPUTS FOR YOUR TOOLS
Nemesis should be setup in a certain way in MO2, see this https://github.com/TheOneAndOnlyJ3w3ls/Nemesis-tutorial/wiki/How-to-setup-Nemesis-properly-in-MO2
Apply the same logic as above for all of your tools, the goal is to declutter your overwrite folder. 


### KEEP YOUR OVERWRITE CLEAN
This goes in tandem with the previous point. Your overwrite folder should be empty or near empty. You can create an output mod for all mod settings or MCM config files that are generated at runtime (those will appear in overwrite too).


## USE LOOT TO SORT PLUGINS (WITH CUSTOM RULES)
Use LOOT for proper sorting of plugins. However, do note that LOOT will make a few mistakes, especially if your plugins list goes up in the few hundreds/in the thousands. 

You will have to learn how to create custom rules, so that LOOT sorts some specific stuff properly (for example: Northern Road patches). Always double-check the load order after sorting with LOOT. If you see mods sorted incorrectly, you can force plugins to get sorted correctly


## 6. RESPECT MOD AUTHORS (AND HELPFUL PEOPLE)
One very annoying and quite appalling trend is the entitlement and rudeness of mod users towards mod authors. You are NOT entitled to any support, you are NOT entitled to a second of their time. If a mod does not work as you expect, be kind, be polite, and be helpful towards the mod author. Treat them with respect, as they often have put a lot of hours into creating mods, and shared them with you, most of the time free of charge. That comment also applies to paywalled mods, however! 


# OTHER GOOD PRACTICES
## Do not merge, ESLify
Do not merge plugins. This is an outdated practice, and should only be used in extreme cases (massive amount of mods, in the several thousands) and only with mods you know won't ever update and don't have any dependency.
Instead, use the process of ESLifying (flagging ESP files as ESL), so that they do not count towards the max of 254 ESP+ESM (you can have up to 4096 ESL plugins if I am not mistaken).

Do note that not all plugins should be flagged ESL.




# CONFLICT RESOLUTION IN MO2
A few more words on conflict resolution: 
* More Informative Console is your best friend ingame. 
* Outside the game, MO2's Conflicts tab will help you loads. Double click on the mod and go to the conflicts tab to see all the files that have a conflict with other mods. You will be using that a lot. You are also able to hide files here (right click > hide), to make the conflict disappear 
* You will want to learn about xEdit (also called SSEEdit) for resolution of conflicts within ESPs

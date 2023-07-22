# DON'T ADD/REMOVE/UPDATE MODS MID-PLAYTHROUGH
### BEST PRACTICE
Never do any change to your modlist, that is the safest way. Avoid changing any mod with scripts like the plague mid playthrough!
Do not add or remove mods mid-playthrough. You can, and should create new saves everytime you make a change. If you just want to test something, you can also type coc riverwood in the console from the main menu, before loading a save or creating a new one, it will place you directly on the map with a default character.

However, there are some types of mods that are **_generally_** safe to add/remove/update mid-playthrough
* MESHES & TEXTURES
* ANIMATION (if not scripted): DAR-OAR based mods for example are safe to add and remove at any time
* Most SKSE DLL mods (**read mod pages to confirm**! The mod author should explicitely say when their mod cannot be installed mid playthrough)
* Weapons & Armour mods (when they don't have a scripted distribution)

### FALLRIM TOOLS IS NOT MAGIC, IT IS A LAST RESORT
Fallrim tools Resaver can recover a save, but it is a destructive process that can break saves permanently. 
It should only be used as a last resort to clean the save.

You can however have a look in your saves with it, it could show potential script bloat building up, you may be able to take corrective actions before it gets too bad.


# READ MOD PAGES
This is a no-brainer. Don't be lazy, read the mod pages, specifically all there is to do with requirements, installation and compatibility. You may want to have a look in the Posts or Bugs sections, before you install a mod.


# USE MOD ORGANISER 2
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

# STAY ORGANISED
### USE SEPARATORS


### AVOID MERGING DOWNLOADS
When you install mods that have several files, it is advisable to install each as a separate mod, for easier tracking. 
Of course, feel free to select Merge on the popup if you are fine with grouping them all into one mod... Be careful of updates though!


### CREATE OUTPUTS FOR YOUR TOOLS
Nemesis should be setup in a certain way in MO2, see this https://github.com/TheOneAndOnlyJ3w3ls/Nemesis-tutorial/wiki/How-to-setup-Nemesis-properly-in-MO2
Apply the same logic as above for all of your tools, the goal is to declutter your overwrite folder. 


### KEEP YOUR OVERWRITE CLEAN
This goes in tandem with the previous point. Your overwrite folder should be empty or near empty. You can create an output mod for all mod settings or MCM config files that are generated at runtime (those will appear in overwrite too).


# USE LOOT TO SORT PLUGINS (WITH CUSTOM RULES)
Use LOOT for proper sorting of plugins. Do note that you will have to learn how to create custom rules, so that LOOT sorts some specific stuff properly (for example: Northern Road patches). Always double-check the load order after sorting with LOOT. 


# Precaching Grass on Anniversary Edition

### Step 1: Go back to Skyrim SE (1.5.97)
That is sadly unavoidable, but it is just temporary.

Option 1: Use this mod to switch between AE and SE easily
https://www.nexusmods.com/skyrimspecialedition/mods/58271

Option 2: Get a copy of a downgraded Skyrim version 1.5.97 (I personally keep a separate, clean, untouched game folder in version 1.5.97 just for that) 
* Use the Unofficial Skyrim Special Edition Downgrade Patcher and run it, I chose to install a new game folder somewhere else in version 1.5.97
* Download SKSE for version 1.5.97 and all tools you require for grass cache generation
* In MO2, go to Settings > Paths > Managed game and choose the exe of the newly created game folder. MO2 will restart.


### Downgrade all the get all related extenders/patches

### Step 2: Get Worldspaces information for grass from AE mod list (check NGIO mod for instructions)
* Install Worldspaces with Grass SSEEdit Script for No Grass In Objects
* Follow the instructions and get the list by using List worldspaces with grass script in SSEEdit (make sure to load all the mods)?
* Save this information somewhere, because you need it

### Step 3: Copy/clone your MO2 AE profile to another one, name it Grass Caching
* In MO2 it's as easy as Profile, <Mange...>, Copy

### Step 6: Disable mods not relevant to the grass generation (audio, armor weapons etc) on your new profile. 
Note: grass mods must match your AE modlist or you'll not see the correct grasses

### Step 7: Precache Grass with NGIO (see NGIO for instructions)
• Run LOOT again
• Log into Steam, Boot the game (SKSE via MO)
• Make sure you can start a New Game and there aren't any issues
• Start the Precache Grass, save the cache files from Override as a mod 

Step 8: Switch back to your Skyrim AE v1.6.xxx executables, enable ENB back
• Switch back to your Skyrim AE in MO2 (Settings > Paths > Managed Game and select the AE executable). MO2 will restart.
• Switch back to your AE MO2 profile
• Enable the mod you created with the Precache Grass files
• Run LOOT
• Do your TexGen and DynDOLOD generation, with Grass LOD options

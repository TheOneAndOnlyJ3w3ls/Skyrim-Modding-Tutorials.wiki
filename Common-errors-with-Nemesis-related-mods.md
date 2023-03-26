# GENERAL NOTE ABOUT GAME VERSIONS
Skyrim SE = 1.5.97
Skyrim AE = 1.6.x, even if you don't have the Anniversary DLC content
You need to get mods that match your game version. On AE, check the mod page to find out if the mod is compatible with AE. 
If not, check the Requirements section on the nexus page in the "Mods that require this file". Look for NG or AE versions of the mods. 
IF NONE EXIST: DON'T PERSTER THE AUTHOR FOR AN UPDATE, IT IS POINTLESS AND COUNTER PRODUCTIVE

As of 26/03/2023, the only valid choices for game versions are: 

### Skyrim SE 1.5.97
This still remains the most supported version, safest from further updates by bethesda breaking everything again
-SKSE version: 2.0.20
-DAR version: 1.1.0 (in old files)

### Skyrim AE 1.6.353
Most supported AE version
-SKSE version: 2.1.5
-DAR version: 1.1.2 (in old files)

### Skyrim AE 1.6.640
It's getting there, most mods are getting ported now to it.
-SKSE version: 2.2.3
-DAR version: 1.1.3 (latest)


# Nemesis ERROR(6002)
If when you run Nemesis, you get an error message mentioning 6002 error, the issue is likely due to your antivirus being overzealous.
Add the nemesis patcher to your antivirus’ exclusions. If it is already there, try deleting the rule and adding it again.

If it doesn’t work, try disabling your antivirus temporarily to see if the issue is solved.


# T-posing ingame
This is most often due to a missing requirement, more often than not Dynamic Animation Replacer.


# I've done everything correctly and I still T-pose ingame (MO2 specific)
It may be because the path to your Nemesis executable is too long. This unfortunately is a Windows limitation, and if you left the default base folder for MO2 (in your AppData), the path will be very long.
Try to find out the length of the path to the Nemesis executable: just copy it from the configuration window, paste it in Notepad++ or Word for example, you can then find out how many characters the path is. If it is close to 200 characters, you will have issues generating the behaviour files with Nemesis.
The solution here is simple: you have to shorten the path to Nemesis.
You can do this 2 ways:
1. Rename the "Project New Reign - Nemesis Unlimited Behavior Engine" mod in MO2 to something shorter (simply "Nemesis" for example). This should be good enough in most cases...
2. Move the MO2 base folder closer to the root of the drive.
This is a little more complex, but still quite easy to do. 
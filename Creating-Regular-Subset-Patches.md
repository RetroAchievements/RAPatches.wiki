## How Do I Create a Subset Patch?
In their current state, subsets require a patch to modify the ROM. This ensures that the hash will be different so it can be linked to a separate entry. You should not use existing patches or alternate versions of the ROM since this can flag the hash when ran against existing DATs. In other words, the hash needs to be **unique**. 

If you do not know how to create one of these patches, you can contact [RAdmin](https://retroachievements.org/user/RAdmin) and request for one to be made. 

### **Step 1** - Create a copy of the original game ROM
This will be the file you will be editing to become the bonus set ROM

### **Step 2** - Grab a hex editor or sprite-hacking tool.

You can skip this if you already have one. Several games already special ROM hacking tool chains.  A lot of them are available on GitHub, but there's a plethora of them on ROMHacking.net that make the task easier. You'll need to use a more generic tool for a game that doesn't have one. The edit needs to be enough to create a new hash for the ROM file. Tools to edit your ROM can be found on [ROMHacking.net's Utilities Page](https://www.romhacking.net/utilities/). 

Here are some narrowed searches which may help:

- Sprite Hacking tools - [ROMHacking.net Filtered Search](https://www.romhacking.net/?page=utilities&category=10&platform=25&game=&author=&os=&level=&perpage=20&title=&desc=&utilsearch=Go)
- Text and text table hex editors - [ROMHacking.net Filtered Search](https://www.romhacking.net/?page=utilities&category=13&platform=&game=&author=&os=&level=&perpage=20&title=&desc=&utilsearch=Go)

### **Step 3** - Create a BPS Patch for the [RAPatches Repository](https://github.com/RetroAchievements/RAPatches)

The easiest way to do this is with [Floating IPS](https://www.romhacking.net/utilities/1040/); all you do is click "Create Patch,", select the unmodified ROM then modified ROM, and save a BPS patch. Providing this patch is a **must** as it ensures players will be able to play the bonus set.

You can put the patch in the RAPatches repository by opening a pull request to add it to appropriate directory. If for any reason, you are not able to or are not comfortable doing so, you can contact [RAdmin](https//retroachievements.org/user/RAdmin) to make sure the patch finds its way into the repository. 

### **Step 4** - Link the Hash to the Bonus Set Entry

Linking the hash is no different than any other game. Be sure to provide the hash information in #hash-links-log on the RetroAchievements Discord or in the game's forum topic. Make sure all necessary information in the bonus set's game entry is filled out.

### **Step 5** - Create achievements for the set, announce, and release.

Again, just like any other set. Make sure the patch is linked in the forum so players are able to use it! Also, **remember that it is against the rules to release the patched ROM itself! You must release the patch by itself to meet with guidelines on not publicly releasing copyrighted content on RetroAchievements).**

## To Do
- Game Icon guidelines for subsets + include the border templates for Bonus and Multi icons.
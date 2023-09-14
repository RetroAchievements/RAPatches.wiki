Note: This guide is focused on patching custom Gecko codes to GameCube or Wii games. This could be used to disable debug modes or cheats, force extra restrictions, etc. The possibilities are endless with Gecko codes, as they support any amount of chained pointers. While it could be used to make general subset patches, that is not the primary focus of this guide. It is likely easier to simply modify the .iso in that scenario.

### **Required Programs**  
* **[Dolphin](https://dolphin-emu.org/download/)**  
* **[GeckoLoader](https://github.com/JoshuaMKW/GeckoLoader/releases/)**  
* **[Flips](https://github.com/RetroAchievements/RAPatches/blob/main/Utilities/flips64.exe)**

### **Optional Resources**  
* **[Online GCT Maker](https://mariokartwii.com/gct/)**

### **Extracting main.dol**

1. The first step in this process is to extract your game `.iso` using Dolphin to expose the `main.dol` file. Before starting, verify that the checksum of your `.iso` matches the [Redump](http://redump.org/) entry.

2. In `Dolphin`, right click on the .iso and select `Properties` > `Filesystem`. Then, right click on the disc and select `Extract Entire Disc…`. Extract the disc to an empty folder. The folder can be named anything you want:

![Step 2](https://i.imgur.com/l2j2DVi.png)

3. In the main toolbar, select `Options` > `Configuration` > `Paths`. Click `Add…`, and add the path to the `sys` folder in the disc that you just extracted. In this example, my empty folder that I extracted to was named “Super Mario Sunshine (USA)”:

![Step 3](https://i.imgur.com/QA1Uk1O.png)

4. Click the `Refresh` button in the main toolbar:

![Step 4](https://i.imgur.com/qSESjiB.png)

5. A new entry should appear in the game list if it didn't before the refresh. A `Size` of `0.00 B*` indicates the extracted game. In `Dolphin`, you can run a game from the `main.dol` file in the `sys` folder of an extracted game. The `main.dol` file is what we will be patching with `GeckoLoader`. In this example, I toggled the `File Name` field, so that I could more easily tell which entry was the extracted game by seeing the `main.dol` file name:

![Step 5](https://i.imgur.com/8a0Tlof.png)

6. Copy this `main.dol` to a safe place. We will need to original unmodified `main.dol` later for creating a `.bps` patch.

### **Creating a Gecko Code File & Patching to main.dol**

1. The next step is to create a patch file using Gecko codes. Gecko codes can be found anywhere on the web, but we are RA developers! Creating Gecko codes is something that we can easily do. Oftentimes it is something that we must do ourselves because the codes that we want don't exist on the web. Gecko codes found on the web are usually focused on providing advantage (aka cheating), not providing a disadvantage for achievement purposes. The code type documentation can be found **[here](http://wiigeckocodes.github.io/codetypedocumentation.html)**. I will make a more detailed tutorial on this in the future, but for now I will give a quick example. In this example, I wrote a code for Super Mario Sunshine to trigger the death sequence whenever Mario tries to use the Hover Nozzle for a Hoverless subset:

```
2240E0E8 00000000 // If gpMarioOriginal is not null
48000000 8040E0E8 // Load into Pointer Address (gpMarioOriginal)
58010000 000003E4 // Load into Pointer Address using pointer offset (F.L.U.D.D. pointer)
38001C84 00000404 // 16 bits If equal using pointer offset (if the Hover Nozzle is equipped)
38001C86 00000100 // 16 bits If equal using pointer offset (if the nozzle is spraying)
48000000 8040E0E8 // Load into Pointer Address (gpMarioOriginal)
1000011A 00000004 // 8 bits Write & Fill using pointer offset (Too Bad!)
E0000000 80008000 // Full Terminator
```

The first line ensures that Mario's pointer is not null, as I don't want the following lines to apply to memory when they are not applicable. The second line loads into Mario's pointer. Please note the `80` at the start of the address. Even though RA's addressing begins at 0x00000000, true GameCube addressing begins at 0x80000000, so this is how addresses must be references in Gecko codes. At this point I can use pointer offset to reference addresses by using special code types. The third line loads into FLUDDS's pointer. The `5801` instead of `4800` is extremely important here. This is how you would load into a chained pointer. The fourth line checks if the Hover nozzle is equipped, and the fifth line checks if the Hover nozzle is in a spraying state. The sixth line will load back into Mario's pointer, because I am done checking things related to FLUDD. The seventh line will trigger Mario's death sequence. The eighth and final line is extremely important. This is a Full Terminator and it will reset the code execution status. This includes resetting base address (ba), pointer offset (po), and applying Endifs to any If lines. I posted a video of the end-result of this code on **[YouTube](https://youtu.be/6QBwIbmvB5M)**.  

Alright, now that we have our code, we can head over to **[Online GCT Maker](https://mariokartwii.com/gct/)** to generate a `.gct` file, or you can generate a `.txt` file yourself using the right format. For the sake of this guide, we will generate a `.txt` file. Follow this template: 

```
* <XXXXXXXX> <YYYYYYYY>
...
* <XXXXXXXX> <YYYYYYYY>
```

The `*` is important and indicates that the corresponding code will be enabled. So for my example, I would have:

```
* 2240E0E8 00000000
* 48000000 8040E0E8
* 58010000 000003E4
* 38001C84 00000404
* 38001C86 00000100
* 48000000 8040E0E8
* 1000011A 00000004
* E0000000 80008000
```

2. Now we can use `GeckoLoader` to patch `main.dol` with the newly generated Gecko code file. Click `Open DOL`, and select the `main.dol` that you extracted earlier. Then click `Open Codes` and select the Gecko code file that you just made. If you made a `.txt` file, you will have to click the toggle on the bottom right to search for `.txt` files instead of `.gct` files (which is the default for GeckoLoader).

3. We have successfully patched `main.dol` using a custom Gecko code! From here, you can run the `main.dol` to test. You can also freely convert the folder filesystem to `.iso` or `.rvz` (`.rvz` is recommended to save space). They will all hash the same on RA.

### **Creating a .bps Patch for RAPatches**

1. We aren't done just yet; now we have to create a **.bps** patch for players to use that we will host on RAPatches.

2. Open the `Flips` patching utility, and create a `main.bps` patch from the new modified `main.dol` file in the `sys` folder of the extracted game. In detail, select `Create Patch` in `Flips` and select the original unmodified `main.dol`. Then, select the new modified `main.dol` file. Finally output the patch to a file named `main.bps` (can be named anything, but this will make it easier when the player applies the patch later, since it will output to be named `main.dol`).

3. Prepare a `.zip` file with the proper naming convention, and include a `readme.txt` with the `main.bps` patch. Either submit a pull request to RAPatches with this new file, or create a post in **[#rapatches on Discord](https://discord.com/channels/310192285306454017/1045956098101882940)** to have it added to the GitHub repo.
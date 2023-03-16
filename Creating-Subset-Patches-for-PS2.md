In their current form, subsets require a patch that will alter a file's RA Hash, enabling it to be linked to a separate entry. The writeup below will explain a way to change a PS2 game's RA hash without changing the serial. PCSX2 uses the serial in order to detect which game you are playing and applies the fixes it has to that game. To get a better understanding of the fixes for your game, you should view [PCSX2's Compatibility page](https://pcsx2.net/compat/). You may be able to change the serial and apply the fixes manually; however, when the user goes to update their emulator, they will lose it and need to place the file back into PCSX2.

### Recommended Programs
- HxD: [Download](https://mh-nexus.de/en/hxd/) (do not substitute with Notepad; you will corrupt the ISO that way)
- Apache PS2: [Download](https://gamebanana.com/tools/6653) (does not require an install!)

### Modifying the ISO
1. Make a copy of the ISO you want to generate a new RA Hash.
2. Mount the copy. Windows users can simply right-click and "Mount"
3. A new window should open that shows the mounted ISO as a new drive.
4. Find the file named after the serial number. A US serial looks like this: `SLUS_###.##` 
5. Copy the `SLUS_###.##` file to another location, such as your desktop.
6. Eject the mounted ISO.
7. Open the copied `SLUS_###.##` file in HxD.
8. Find some text you can edit. You do not want to edit text that may be part of the game, so you should look for something regarding error codes or compilers. The edit can be as little as replacing a single letter.
9. Once you have made the change, save the copied `SLUS_###.##` file.
10. Open Apache PS2 and load the copied ISO.
11. In the right panel, select the `SLUS_###.##` file.
12. Go to ISO Tools -> Update Selected File.
13. Select the copied `SLUS_###.##` file that you modified.
14. You should get a message saying the operation completed successfully.
15. Open PCSX2 and load the ISO, which should now have a different RA Hash and retains the serial.

The above example uses `SLUS`, which is the regional part of the serial. You may run into other serials that start with `SLPM`, `SLES`, `SLED`, `SLKA`, etc. You can find most serial numbers on [Redump's website](http://redump.org/discs/system/ps2/). 
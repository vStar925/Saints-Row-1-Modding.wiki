# Installing & Creating Mods
I. Everything You'll Need
------------------
* An .iso of Saints Row 1

* [wx360](https://digiex.net/attachments/wx360-1-6-rar.7293/)

* [Saints Row 1 Mod Tools](https://github.com/vStar925/Saints-Row-1-Modding/releases/tag/Tools)

* Photoshop, Paint.net, GIMP (if you're editing texture files. Not needed if you're just installing mods or modifying xml/xtbl files)

**_NOTE: Whether or not you are creating mods or installing mods, you will have to complete all steps but after you do it this first time, you can skip the first three steps so don't be put off by the length of this guide_**



	

II. Extracting the ISO
--------------------
You'll first need to extract the raw contents of the Saints Row .iso file. For the sake of this guide, I'm going to use [wx360](https://digiex.net/attachments/wx360-1-6-rar.7293/).

1. Run wx360 and navigate to the Saints Row 1 .iso.

![](https://i2.lensdump.com/i/1QT38r.png)

2. The file structure will look like this. Press the extract all files button. I like to keep them in my games folder right next to the original .iso, but it doesn't matter where you put it.

![](https://i3.lensdump.com/i/1QT4JF.jpg)

III. Extracting Contents from .vpp_xbox2 files
-------------------------------------------------------------
1. Open SR1 Mod Tools folder (right) and the folder containing your Saints Row 1 .iso contents (left)

![The two folders you'll be working with.](https://i.lensdump.com/i/1QTKe3.png)

2. Copy any .vpp_xbox2 file from the "packfiles" folder that you extracted from the Saints Row .iso into the "SR1 Mod Tools" folder. _**For the sake of this guide, I will be using pegfiles.vpp_xbox2**_

3. Once your .vpp_xbox2 file is inside SR1 Mod Tools, run _unpack_pegfiles.bat_ **_Note: This will only work if you're also extracting pegfiles. If not, read step 3b. If you are, skip to step 4_**

3b. If you're not trying to extract pegfiles.vpp_xbox2, the .bat command will fail. This is because it is trying to extract a file that isn't there. You'll have to right-click and edit the .bat file. Use the attached image to edit this file. Save and continue.

![](https://i1.lensdump.com/i/1QTSIM.png) 

4. Run _unpack_pegfiles.bat_ if you haven't already. A folder will be created in SR1 Mod Tools with the extracted contents. 

! **_Just installing mods and don't care about making your own? Skip to Section V_**
	
IV. Editing .peg_xbox2 files
---
1. Inside the newly created folder, find a .peg_xbox2 file you want to edit. _For the sake of this guide, I'm editing interface-backend.peg_xbox2._ Copy your file out of this folder and directly into SR1 Mod Tools.

2. Drag your .peg_xbox2 file onto PegConvert.exe. A new folder with the name of the file with the suffix __unpack_ is created. Go ahead and delete that suffix since you're going to need to do it later anyways.

Your folder should look something like this at this point.

![Your folder should look something like this by now.](https://i1.lensdump.com/i/1QEoWb.png)

V. Packing a peg_xbox2
----------------------



Notes and random shit I've noticed
-----------------------------------

REPLACING TEXTURES
----------------------
Don't use pack assembler. After you have finished editing a .dds texture, check @peg.xml for that texture. If it says DXT3 and has Alpha, save it as DXT5. If DXT1 and no Alpha, save as DXT1. If you change from DXT3 to DXT5, make sure you change that in @peg.xml. Once that's all done, drag the folder onto pegconvert.exe and a .peg_xbox2 will be created.
	


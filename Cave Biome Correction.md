# LTWA Cave Biome Correction

This program is a GUI editor to allow players to fix biome data under y=0 for Minecraft Bedrock Edition worlds that were created before "Caves & Cliffs Part II" (see \[[MCPE-151817](https://bugs.mojang.com/browse/MCPE/issues/MCPE-151817)\]).

Click [here](https://youtu.be/yXT2dP5FlKU) for a video instruction.

## Before you start: Backing up the world

This tool changes the world’s data. To prevent any damage, back up the world first. A bad edit can make a world unopenable.

![](./resource/image1.png)

1. In Minecraft, select your world and choose Edit World, then under File Management, choose Export World, then confirm Export World  
2. Move the file somewhere safe  
3. Check that the file exists and its size is not zero

If anything goes wrong later, import this file to get your world back. DO NOT SKIP THESE STEPS.

## Pre-requisites

1. Download [Python](https://www.python.org/downloads/release/python-3913/) 3.9.13 with Tcl/Tk  
   * Scroll down and choose the appropriate version. For Windows, choose “Windows installer (64-bit)”.  
2. Download and import [Chunk Generator Addon](https://github.com/Amulet-Team/Chunk-Generator-Addon)  
   * Scroll down, and follow through the “How do I install the addon section” (Steps 1-7)  
3. Download the program zip from [Releases](http://github.com/Screaper91/LTWA/releases) (Bedrock-Cave-Biome-Fixer-v1.zip)  
   * Once the download is complete, make sure to unzip the folder first  
4. Install libraries from "requirements.txt"  
   1. Go into the unzipped Bedrock-Cave-Biome-Fixer-v1 folder  
   2. Right-click on a blank space, and choose “Open in Terminal”  
   3. Type/paste in `python -m pip install --prefer-binary -r requirements.txt`  
* **ENSURE YOUR WORLD IS BACKED UP** (see steps above)

## Stage 1: Preparing World for Modification


1. Run `application.py` 
2. Open the world folder. To locate your world folder:
   1. Press Windows \+ R on your home screen, then type `%appdata%/Minecraft Bedrock/Users`, and press Enter  
   2. Open the folder with the long number  
   3. Choose games, then com.mojang, then minecraftWorlds. Each world is a folder with a random name. 
     * To find the most recently played world, simply sort the “minecraftWorlds” folder by Date Modified  
     * Alternatively, check the world’s name by clicking on a specific world folder, then open “levelname.txt”.  
3. Identify areas of the world that may be affected; Read the map colors
   * Yellow: Chunk was saved without any data below y \= 0\. Must be modified in-game first (below)  
   * Purple: Chunk contains data below y \= 0 and is ready to be corrected. Ready for Stage 3 

These are regions where the Overworld was loaded before the world height was expanded. Likely candidates include around the world spawn and chunks that appear yellow.

![](./resource/image2.png)

4. Record block coordinate positions in the top right
5. Close the python app completely and open the world in Minecraft  
6. Do one of the following:  
   * Small areas: go to each yellow chunk and place a block in it.  
   * Large areas: use the Chunk Generator Addon to modify a selection  
7. Close the world in Minecraft and re-open it in the python app to verify all chunks that will be modified are purple

## Stage 2: Creating Biome Reference World

The reference world has the same terrain seed as your world but was generated with the current cave biomes. The program copies cave biomes from it.

1. Create a new world using the same world seed  
   * To find your original world’s seed: Edit World, then Game, then scroll to Seed. Copy it exactly  
2. On the world creation screen, activate the Chunk Generator Addon under Behavior Packs  
3. Generate all chunks for the same regions in the target world

## Stage 3: Correcting Biomes using Reference World

1. Re-open the first world folder in the python app  
2. Open the world folder of the reference world  
3. Click on the “Add Rect” button to begin selecting a region to modify  
4. Right-click on the canvas to select the corners of the bounding rectangle

![](./resource/image3.png)

5. Reading new colors
   * Blue: Shows where chunks from the reference world overlap the original  
   * Red: (After selecting `Layers > Change reference overlay`) Shows where the reference world does not overlap within the bounding box  
   * Green: Cave biomes that were copied from the reference world  
   * Dark Purple: No changes were made to this chunk 

## Final Steps

* If you added the Chunk Generator Addon to a survival world and that disabled achievements:  
  * Remove the addon and then copy the “level.dat” file from the newly created backup  
* You can now navigate to modified chunks and the cave biomes will behave as their appearance suggests.


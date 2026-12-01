# LTWA Cave Biome Correction

This program is a GUI editor to allow players to fix biome data under y=0 for Minecraft Bedrock Edition worlds that were created before "Caves & Cliffs Part II" (see \[[MCPE-151817](https://bugs.mojang.com/browse/MCPE/issues/MCPE-151817)\]).

## Before you start: Backing up the world

This tool changes the world’s data. To prevent any damage, back up the world first. A bad edit can make a world unopenable.

* In Minecraft, select your world and choose Edit World

![](./resource/image1.png)

* Choose Export World, then confirm Export World (big green button)  
* Move the file somewhere safe  
* Check that the file exists and its size is not zero

If anything goes wrong later, import this file to get your world back. DO NOT SKIP THESE STEPS.

## Pre-requisites

* Download [Python](https://www.python.org/downloads/) 3.9.13 with Tcl/Tk  
* Download and import [Chunk Generator Addon](https://github.com/Amulet-Team/Chunk-Generator-Addon)  
* Download program zip from [Releases](http://github.com/Screaper91/LTWA/releases)  
* Install libraries from "requirements.txt"  
  `python -m pip install --prefer-binary -r requirements.txt`  
* **Ensure the world is backed up** (see steps above)

## Stage 1: Preparing World for Modification

* Run "application.py"  
* Open the world folder. To locate your world folder:&nbsp;  
* Press Windows \+ R on your home screen, then type `%appdata%/Minecraft Bedrock/Users`, and press Enter  
* Open the folder with the long number  
* Choose games, then com.mojang, then minecraftWorlds. Each world is a folder with a random name.&nbsp;  
  * To find the most recently played world, simply sort the “minecraftWorlds” folder by Date Modified  
  * Alternatively, check the world’s name by clicking on a specific world folder, then open “levelname.txt”.  
* Identify areas of the world that may be affected; record block coordinate positions in the top right

![](./resource/image2.png)

Read the map colors

* Yellow: Chunk was saved without any data below y \= 0\. Must be modified in-game first (below)  
* Purple: Chunk contains data below y \= 0 and is ready to be corrected. Ready for Stage 3  
* Green: Cave biomes that were copied from the reference world. Done  
* Dark Purple: No changes were made to this chunk. Do nothing

These are regions where the Overworld was loaded before the world height was expanded. Likely candidates include around the world spawn and chunks that appear yellow.

* Close the python app completely and open the world in Minecraft  
* Do one of the following:  
  * Small areas: go to each yellow chunk and place a block in it.  
  * Large areas: use the Chunk Generator Addon to modify a selection  
* Close the world in Minecraft and re-open it in the python app to verify all chunks that will be modified are purple

## Stage 2: Creating Biome Reference World

The reference world has the same terrain seed as your world but was generated with the current cave biomes. The program copies cave biomes from it.

* Create a new world using the same world seed  
  * To find your original world’s seed: Edit World, then Game, then scroll to Seed. Copy it exactly  
* On the world creation screen, activate the Chunk Generator Addon under Behavior Packs  
* Generate all chunks for the same regions in the target world

## Stage 3: Correcting Biomes using Reference World

* Re-open the first world folder in the python app  
* Open the world folder of the reference world  
* Click on the “Add Rect” button to begin selecting a region to modify  
* Right-click on the canvas to select the corners of the bounding rectangle

![](./resource/image3.png)

* Chunks colored green indicate that cave biomes have been copied from the reference world; dark purple indicates no changes were made to that chunk.

## Final Steps

* If you added the Chunk Generator Addon to a survival world and that disabled achievements:  
  * Remove the addon and then copy the “level.dat” file from the newly created backup  
* You can now navigate to modified chunks and the cave biomes will behave as their appearance suggests.


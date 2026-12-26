# CloneMC-V2.0-Entirely-In-C-and-Open-Gl-1.1
CloneMC is a recreation of Beta 1.7.3 designed to run especially on older systems and hardware with just C programming and Open Gl 1.1 Rendering. All of the documentation and what files and mutations cause within each other is in the docx files. This program had much better boilerplates and C code to actually be able to achieve massive frame rates and actually look like the real deal compared to the first version. However, this was mainly a side project, and beta 1.7.3 probably was old enough to run fine on older systems and this repo may not be updated frequently. Texture and UV mapping and core boilerplates was significantly improved compared to first verion. Even with the many metadata files, many of the core components and features have been added to look and run like the real deal with singleplayer/multiplayer. Can work on old windows and new windows currently. 

The github repo is a bit of a mess, but could be fixed soon

## Recommended to Extract Zip Folder With 7-zip and RENAME EXECUTABLE TO SOMETHING SHORTER as it may fail on some systems, it is recommended before starting the game to change the performance setting to Max FPS before creating/loading a world. Removing sounds/music subfolders in main asset folder can help with performance. Make sure before starting a world to currently disable "New Rendering" for Legacy Rendering as this is the most stable currently, especially in older systems.

## Update: COMPLETE Major Overhaul to CloneMC, including Smooth AO lighting, chunk rendering/optimizations, quality improvements in the game such as proper player animations, particle effects, dimension fixes, and so much more which are all considered complete. 

## Major Overhaul Includes in P4K 
- Fixed Smooth Lighting AO issues
- Fixed Player Animation and Lighting
- Added Proper Mobs Lighting
- Standardized Double Sprint Toggle in Controls
- Added Optional Open GL 1.5 for Advanced Open GL option, (3X Performance) and chunk rendering optimizations
- Fixed broken armor points bar
- Fixed pumpkin overlay and overall armor rendering in player (first and third person)
- Added Proper Mob AI and Animations
- Mipmap Level 2 Standardized so far distance terrain looks like the real deal
- WinMM support now has 8 simultaneous effect channels with priority based allocation with sound rejection and reusable audio buffers, though legacy WinMM support can still only use one reusable output channel.
- Fixed bug where levers/buttons couldn't be pressed while in boats/minecarts
- Standardized Multiplayer stability 

Smooth Lighting was figured out where Open GL_Smooth functions for directional shading which calculates brightness individually for each of the four vertices of a block face


<img width="1280" height="649" alt="2026-11-11_18 44 56" src="https://github.com/user-attachments/assets/22a200cd-08ba-4dce-ba14-cc2a23ed9c78" />

### Chunk Rendering Optimizations and Optional Massive Accleration with Open GL 1.5 VBOS "Advanced Open GL Actually Works If Supported" 


<img width="1280" height="720" alt="2026-12-23_16 17 27" src="https://github.com/user-attachments/assets/ef7aabfc-03a1-4df4-9f3c-49b18e7675f6" />


This is because CloneMC had terrain in 16x16x16 rendering sections which during mesh generation examined each of these blocks for hidden faces, generated visibly textured block faces, and to calculate lighting. Frustum culling helped remove sections out of camera's viewing volume a little while caching geometry per frame rebuilding budgets to reduce CPU workload mainly and frame spikes. What Open Gl 1.5 does with the helps of VBOs, allows functions like glBufferSubData and glMultiDrawArrays to reduce CPU to GPU communication and to remain vertex data in graphics memory for repeated rendering. 

THIS ALONE INCREASED THE FRAME RATE TO 3X. However for windows 95/98 systems, open gl 1.5 usually can't work on these systems as this GL version wasn't introduced when these systems were around so the base open gl 1.1 is still used though improvements were also slightly still made to performance overall. 

<img width="959" height="484" alt="Screenshot 2026-07-15 175633" src="https://github.com/user-attachments/assets/d742c675-1356-46f3-a832-6e696a3c0f0e" />


### In the beginning of the project, I used a tool that changed the extension of the files from .java to .c which also deleted all of its main data while leaving a bunch of its own junk metadata for some reason. Then over time using the initial java files from beta 1.7.3 and even release 1.2 which was made and implemented into the program using ONLY CLEAN ROOM IMPLEMENTATIONS AND REVERSE ENGINEERING, IT WAS ABLE TO GET THIS FAR. A COMPLETE PORT OF A JAVA FILE TO C FILES WAS LABELED AS DIRECT C89 PORT OF A JAVA FILE AND THE MANY METADATA FILES KEPT THE JUNK METADATA, EVEN IF THERE WAS SOME IMPLEMENTED CODE WRITTEN. 

To run the program, click on code and download the source code zip file, extract the contents and the exe should be there to click on as well as having assets folder, 

The project currently is designed to reproduce and basically has almost every implementations of gameplay, world behavior, visual style, menus, entities, redstone systems, and even able to load, render, and save Java worlds properly. Has Both Proper Singleplayer And Multiplayer Support In the Program

THERE WILL NOT AND SHOULD NEVER HAVE SUPPORT FOR OFFICAL MODERN MINECRAFT SERVERS, MINECRAFT ACCOUNTS, AND MORE RELATED TO AVOID COPYRIGHT ISSUES.

## Perfomance Design And Rendering Graph: 

<img width="348" height="327" alt="Screenshot 2026-07-25 195648" src="https://github.com/user-attachments/assets/0db691fd-ee00-4181-a50e-d0b788b6aee3" />

## Memory Management Graph, if gets too low:

<img width="794" height="341" alt="Screenshot 2026-07-25 215055" src="https://github.com/user-attachments/assets/0b4d8d5f-52c8-49c3-a58a-307a653e7fe3" />


CloneMC V2.0 this time also had extensive development and technical documentation for all aspects of the program

Complete engine architecture
Source-directory responsibilities
C, header, and include-manifest roles
State-mutation ownership
Rendering order
Chunk lifecycle
World saving
NBT and McRegion storage
Entities and models
Redstone
GUI systems
Performance budgets
Testing and debugging
How to add new blocks, items, entities, recipes, and screens

<img width="958" height="500" alt="Screenshot 2026-07-14 182134" src="https://github.com/user-attachments/assets/cb79f0d6-0bb0-4fa1-877c-ee035cb43ad6" />

Compiling/Development Instructions If Needed: If edits in the src folder and other files needed are done, install Open Watcom V2.0 compiler, and copy the src folder, linker file, makefile.wat, and project2finalalpharecreation.c, and from C:\Watcom, run owsetenv.bat which is curucial for activating build enviornment, then copy files into the C:\Watcom\binnt64 directory or the binnt in 32 bit systems then run wmake -f Makefile.wat and if everything goes right, it should produce an exe file in the binnt64/binnt folder where it should be placed in the same folder as where the assets folder in located. Make sure to delete the project2finalalpharecreation.obj file before starting another wmake command. 

### This project is kind of just a side project. The documentation could help people if they want to build like an efficient CAD program which is recommended.

## Example of CloneMC running on extremely old hardware

<img width="1024" height="768" alt="windowsnttest" src="https://github.com/user-attachments/assets/c9e8e13b-d3ab-4e07-b3b3-5f33c7ee4fa2" />
Running on Windows NT 4.0 on software open gl 1.1 rendering, 128mb ram, and Pentium 3

Example of Implementation: World Generation includes Java-derived behavior for:

Seeded deterministic generation
Perlin and octave noise
Terrain density interpolation
Biome temperature and humidity
Grass, dirt, sand, gravel, stone, and bedrock layers
Oceans, beaches, caves, ores, vegetation, and snow
Surface replacement based on biome
Population and decoration ordering
Overworld and Nether-style dimensions
Chunk loading, generation, population, lighting, and meshing as separate states
Terrain generation is isolated from rendering. Visibility checks and terrain drawing are not permitted to generate hidden chunks.

<img width="958" height="482" alt="Screenshot 2026-07-15 183611" src="https://github.com/user-attachments/assets/ca96722a-3162-44e3-9cac-632ed30321ec" />


## Made By: Saicharan Dasari


## Discovering Ore Deposits
To be able to mine any kind of ore, you must first discover a deposit. This can be achieved, in ascending order of efficacy, through the following ways:

- [Prospector's Pick](https://github.com/kubulll/Factory1-Resources/wiki/Gameplay#prospectors-pick)
- [Ore Scanner](https://github.com/kubulll/Factory1-Resources/wiki/Gameplay#ore-scanner)
- [Seismic Reader](https://github.com/kubulll/Factory1-Resources/wiki/Gameplay#seismic-reader)

#### Prospector's Pick
To use the Prospector's Pick, simply right-click it on any block. It will then tell you if there are ores in the chunk.

There are two tiers: normal and advanced - The normal one will just tell you whether there's ores or not, and it also has a chance to failing to discover existing ores. The advanced one always works and also tells you the rough size of the ore deposit. You will have to right-click multiple times to see all the ore types (like coal, iron, gold, etc.) that are present in a chunk (if there are multiple), as it can only display one at a time.

#### Ore Scanner
The Ore Scanner is a device that uses FE (Forge Energy) to scan for ores. To use it, you have to right-click it just like the Prospector's Pick. Like the Prospector's Pick, the Ore Scanner also has two tiers - normal and advanced. Both tiers are able to tell you which ores are present in the chunk at once, instead of having to right-click multiple times. The basic one only shows a rough measure of quantity of ore, whereas the advanced one shows the exact number of ore that is in the chunk.

#### Seismic Reader
The Seismic Reader is the most advanced way of searching for ore deposits. Upon right-clicking it, it opens a GUI. You will see it scan chunks and create a little minimap of the surrounding terrain. On the top left, you will see a slot. In this slot you insert the ore you want to search for, and it will show you if any of the chunks that were scanned onto the minimap contain the ore you put into the slot.

<br>
<br>
<br>

## Mining Ore Deposits
To mine ore deposits, you need a drill. There's two types of drills: Burner and Electric.

### Burner Drill
To make the Burner Drill, build a 2x2x2 cube of Burner Drill Component blocks. This is how the structure should be built:

![image](https://user-images.githubusercontent.com/55159077/184216299-a7999b8a-35a0-4b1b-acde-beee15942bbd.png)

Once the final block is placed, it will assemble automatically. You will know if you built it correctly, because once assembled it will hide the blocks and render a 3D model instead, like this:

![image](https://user-images.githubusercontent.com/55159077/184216374-58d2166f-d518-49df-b0e5-545cf173520d.png)

For the drill to work, make sure of multiple things:
- The drill is built on top of valid blocks. (That only includes stone by default, however it is configurable, so if you're playing a modpack consult the modpack author first.)
- An ore deposit exists at drill's location. (See [Discovering Ore Deposits](https://github.com/kubulll/Factory1-Resources/wiki/Gameplay#discovering-ore-deposits) for more info.)
- You have to set an output face. To do this, shift-right-click any face of the drill. If you build an inventory like a chest next to your selected face, it will place the mined ores inside of there. If you don't do that, it will just throw the ores into the world as dropped items.
- Right-click the drill to open its GUI. You will see two slots. The top one will take a drill head, whereas the bottom one will take fuel. Any Vanilla furnace fuel will work. Both of those can be inserted using hoppers.

Once assembled correctly and all of the above conditions are met, it should start mining. You will know that it's working because the rendered drill head will start spinning and spawning particles, and the drill should output mined blocks into the connected inventory as well as consume fuel. If you periodically scan for ores using one of the higher-tier methods that allows you to see the exact number of ores in a deposit, you should see said number drop.

Working drill:

![image](https://user-images.githubusercontent.com/55159077/184216005-4f9ad0d6-d01e-40bd-a1dd-e3dde401eb4d.png)

<br>

### Electric Drill
The electric drill is a drill that runs on power as opposed to solid fuels. (This power must come from another tech mod, such as Immersive Engineering, Mekanism, Thermal Expansion, or similar, as Factory1 - Resources does not come with its own methods of power production.)

Instead of a cubic 2x2x2 pattern, the electric drill is built in a 3x1x3 square pattern. It uses Drill Component blocks instead of Burner Drill Component blocks. The conditions for this drill to work are the same, except that instead of having a fuel requirement you must instead insert FE power into it before it will work.

Here is an example of a setup; unlike the previous image where the items get dropped into the world, this setup has a chest for an inventory:

![image](https://user-images.githubusercontent.com/55159077/184218649-2ba85278-7816-466a-b895-fee8b2ed6e70.png)

(The energy cable and source come from the [Mekanism](https://www.curseforge.com/minecraft/mc-mods/mekanism) mod.)

# Overview
X-Plane forests are defined by a .for file. The .for file contains forest-wide parameters such as spacing, randomization, material settings, and noise settings (for distribution), as well as a collection of trees.

Each tree has two parts, a billboard, and optionally one to three 3D meshes. In addition to the rendering data, trees contain min and max height properties, frequency's. Trees can be put into layers, which are placed independently (i.e. undergrowth and trees are placed independently in the same zone). Trees can also be placed into groups, these groups can be combined with CHOICE_PARAMS noise settings to clump similar trees together
# Forest
Each forest is built from a collection. This collection should have one or more child collections, each of these collections correspond to a layer in the forest.
The forest's properties can be configured in the X-Plane Forest section of the scene properties. It's properties include:
* **Export Path:** Relative path to a folder or filename to export to
* **Spacing X/Y:** Distance between each tree
* **Random X/Y:** The max random distance on X/Y for each tree. Note this can cause trees to extend beyond the polygon boundary
* **Density Params:** Whether to use noise to group trees into denser clumps
* **Choice Params:** Whether to use noise to group trees by group
* **Height Params:** Whether to use noise to group heights
* **Has Seasons:** Whether to use seasons. If this is checked, there are 8 more options, a 2D and 3D material choice for spring, summer, winter, and fall. As implied, the 2D material is used for the billboards, and 3D is used for 3D meshes. 2D is missing, the 3D material is used for both, and vice versa. If neither is present, that variant is not present. For each season that is present, another copy of the forest with those materials is exported as either <name>_SP.for, <name>_SU.for, <name>_FL.for, or <name>_WI.for
* **Surfaces to Skip:** The surface to skip. Typically this should only be water as it only terrain is loaded before forests are placed.
* **Noise parameters:** These are the parameters under density params, choice params, and height params. They control perlin noise that is used for randomization. There are 4 pairs of length and intensity. Higher intensities give more variation, and lengths control how large that "wave" of noise is in meters.
# Trees
Trees are represented by a Blender empty, their children define the **billboard** and **3D meshes** (more on this below). Trees contain the following properties, which can be found in their Object properties:
* **Weight:** An arbitrary weight, trees with more weight occur more often
* **Min Tree Height:** The minimum height of this tree
* **Max Tree Height:** The maximum height of this tree
* **LOD:** The max distance to draw this tree at. This is for the billboard
* **Group:** The group this tree is a member of, 1-4. This only matters if combined with CHOICE_PARAMS
# Billboards
Each tree must contain a billboard. A billboard is a vertical plane that is a child of the tree empty, it is autodeteced. It must be aligned on the X or Y axis, and must be unwrapped rectangularly. 

This should be aligned to a tree texture, as that is what will be drawn when the 3D meshes have been LODed out. The height should be between the min and max height (though *technically* it shouldn't matter) - the key is your height is consistent between the billboard and 3D meshes

**Background Note:** The .for format stores an aspect ratio for the texture, and for each tree, a height range, a nominal height, min/max UVs, and an offset from the left UV to the center of the tree. The UVs are extracted directly from your billboard plane, the height range comes from your tree empty params, the *nominal height* is used for scaling the 3D meshes, but comes from the height of the billboard, and the center offset is calculated by finding the UV coordinate offset from the left of the billboard to the *tree empty*. If you follow the earlier stated guidlances, this information is needless, however if something goes wrong, hopefully this context will help you diagnose the issue
# 3D Meshes
Each tree can have up to 3 3D meshes. These should be Blender mesh objects that are children of the tree empty, and scaled to match the billboard.

Wind effects are controlled by weights in vertex groups, just like in the official forest exporter. You should have three vertex groups:
**Stiffness:** This is how much this vertex moves, 1 moves fully, 0 doesn't move
**Edge_Stiffness:** This is how much this vertex flutter's. Typically this should be 1 at the edges of leaves, and 0 elsewhere.
**Phase:** This is the offset in the animation. Two vertices in the same phase will have identical movement, so you should vary the phase through the tree
Your naming doesn't have to be exact - the plugin will look for "stiffness", "edge" and "stiffness", and "phase" in the layer group names, and is case-insensitive. If the vertex group cannot be found, a warning will be given in the log.
Meshes also have the following properties:
* **Near LOD:** This *should* be the distance at which the mesh starts fading out - in practice it must be zero, *seemingly* due to an X-Plane bug
* **Far LOD:** This is the distance the mesh is fully faded out at
* **No Shadow:** Whether to disable shadows on this mesh
* **Wind Bend Ratio:** A factor that affects how much the tree bends
* **Branch Bending:** How far vertices with weight 1 are offset in meters at the given wind speed
* **Max Wind Speed:** The wind speed required to move vertices by the branch bending value
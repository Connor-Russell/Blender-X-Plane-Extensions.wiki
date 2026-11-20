**Note:** These docs are a WIP and the forest exporter is only available in the source code, not a release

This document describes the logic of X-Plane 12 forests, and how to create them in Blender using the X-Plane Extensions addon for Blender. Prior knowledge of Blender is assumed, prior knowledge of X-Plane’s .for format is not.

# Overview

The X-Plane Forest format (.for) allows you to place trees within an area, along a line, or at given positions. Each file contains material properties, placement properties, and tree definitions.

Each forest is created from one collection, one or more layer collections (children of the forest collection), one or more trees (empty objects, children of the layer collection), up to 3 3D meshes (children of the empty objects), and 1 billboard per tree (child of the empty object). Materials are determined automatically, unless seasons are turned on in which case they are explicitly assigned on the forest collection.

**Structure**

Your Blender file should be structured something like this:

- **Collection:** My.for
    - **Collection:** 01 (trees layer)
        - **Empty Object:** Birch01
            - **Mesh Object:** 3D mesh of a tree
            - **Mesh Object**: Stripped down 3D mesh of a tree
            - **Mesh Object:** Plane used for billboard
        - **Empty Object:** Conifer01
            - **Mesh Object:** 3D mesh of a tree
            - **Mesh Object**: Stripped down 3D mesh of a tree
            - **Mesh Object:** Plane used for billboard
    - **Collection:** 02 (undergrowth layer)
        - **Empty Object:** Fern
            - **Mesh Object:** 3D mesh of a fern
            - **Mesh Object:** Vertical plane used as billboard

# Forest Level Properties

Forests have a number of properties that apply to the whole forest. These can be configured in the forest collection’s settings, accessible in the X-Plane Forests section in the Scene properties Tab:

<img width="752" height="802" alt="Collection Properties" src="https://github.com/user-attachments/assets/90594bda-a405-47f1-8832-954d86d4df80" />

- **Export Path (1):** Controls the export path. Can be a relative path. If the extension is omitted, it will be added. If the name is omitted, the collection name is used
- **Spacing (2):** Controls the spacing between trees (see [Modes Spacing and Random](https://github.com/Connor-Russell/Blender-X-Plane-Extensions/wiki/X%E2%80%90Plane-Forests#modes-spacing-and-random))
- **Random (3):** Controls the random offset of trees (see [Modes Spacing and Random](https://github.com/Connor-Russell/Blender-X-Plane-Extensions/wiki/X%E2%80%90Plane-Forests#modes-spacing-and-random))
- **Cast Shadows (4):** If off, disables shadow casting for the whole forest
- **Has Seasons (5):** Enables automatic export of seasonal variations, and material choice for each season (see [Seasons](https://github.com/Connor-Russell/Blender-X-Plane-Extensions/wiki/X%E2%80%90Plane-Forests#seasons))
- **Groups (6):** Controls groups and weights (see [Layers and Groups](https://github.com/Connor-Russell/Blender-X-Plane-Extensions/wiki/X%E2%80%90Plane-Forests#layers-and-groups))
- **Noise Parameters (7):** Controls noise parameters for density, choice, and height (see [Noise Properties](https://github.com/Connor-Russell/Blender-X-Plane-Extensions/wiki/X%E2%80%90Plane-Forests#perlin-noise-properties))
- **Skip Surfaces (8):** Controls what surfaces individual trees will not be placed on (see [Skip Surfaces](https://github.com/Connor-Russell/Blender-X-Plane-Extensions/wiki/X%E2%80%90Plane-Forests#skip-surface))

## Placement

### Modes, Spacing, and Random

Forests can be placed in either **area** mode, **linear** mode, or **point** mode.

In **area** mode, X-Plane places trees on a perfect grid. The X axis is parallel with the placement's first edge, the Y axis is perpendicular. The **spacing** **property (2)** controls the spacing in meters of the grid on each axis. The **random** **property (3)** controls the max distance each tree can be randomly offset from its point on the grid in meters in each axis.

In **linear** mode, X-Plane places trees along a line. The **x** argument of the **spacing** **property (2)** controls the spacing from the prior tree. The x argument of the **random** **property (3)** controls how far the tree can deviate from the grid in meters.

In **point** mode, X-Plane ignores both the **spacing** and **random** properties, placing one the tree exactly on each forest placement node.

### Skip Surface

The **skip surface property (8)** tells X-Plane can skip placing *individuals* trees based on the underlying surface type.

Note that X-Plane loads scenery in small chunks as you fly, and the order is not guaranteed between elements, so skipping surfaces that are not a part of the *terrain* is unreliable. For example, skipping asphalt to keep trees off a road would be unreliable because X-Plane may load the forest before the road, and therefore not know to exclude trees where the road will be.

### Layers and Groups

Forest placement has 2 key concepts that control placement; **layers** and **groups**. Assignment of trees to layers and groups is done on a per-tree basis, while noise properties for groups is configured in the forest settings.

A forest **layer** is another set of trees placed in the same area - it is entirely independent of other layers (i.e. the spacing is independent, and groups are independent). Layers are generally used for logically independent sets of trees, for example, you might have redwood trees in layer 0 and ferns and undergrowth in layer 1. When you place it, you get both as if they were separate forests, but you only had to place 1.

**Groups** work with **Perlin noise properties** to allow you to group similar trees together. For example, you may have a mixed forest that contains both conifers and birch trees, you may want to group the birch trees in small clusters intermixed with the conifers. To do this, you would configure the conifers in one group, and birches in another. Then by using **choice params** you can cluster the groups together.

**Using Layers**

The layer the tree is in is determined by the collection. Within the forest collection, you should have one or more child collections, the order is determined by sorting (so it is recommended you name the collections by layer number, i.e. 0, 1, 2, etc)

**Defining Groups**

<img width="742" height="147" alt="Groups" src="https://github.com/user-attachments/assets/04f355ec-7006-485c-b3b9-66f45a26c4c3" />

In Blender X-Plane Extensions, groups are created on the forest collection level (see below). Here you can add groups (4), name groups (1), set their weight (2), and remove them (3).

**Assigning Trees to Groups**

<img width="770" height="277" alt="Tree Properties" src="https://github.com/user-attachments/assets/36c7775e-4d9a-4845-bb45-5d4ffbfda2aa" />

Each tree can then select which group it is a part of (6). If you have created groups, each tree must be assigned to a group. If you do not, the behavior is undefined. 

Groups are specific to the layer, but this is not indicated through the UI \*. Instead, the exporter collects the groups for that layer based on what groups are *used* by trees in that layer.

\* This decision was made to prevent overcrowding in the UI. Additionally by using group names, and allowing names in layers, it should be quite easy to map what groups are used where.

### Perlin Noise Properties

X-Plane can use Perlin noise to group certain randomized properties as opposed to the natural uniform random distribution. For example, rather than height be random among all trees, trees can be grouped into taller and shorter clusters.

You as the author do not have explicit control over where the grouping occurs, but you *can* control the *frequency* and *intensity* of the grouping with noise properties.

**Using Perlin Noise**

Each noise property contains 4 sets of wavelength (meters) and amplitude (0-1) pairs. The wavelength is, in effect the cluster size, and the amplitude is the intensity of the effect. Typically, you will want to combine multiple wavelengths, each shorter (that is, higher frequency), than the prior, to “muddy” the transitions. You may leave a wavelength 0 to leave a given pair unused

<img width="594" height="257" alt="Noise Params" src="https://github.com/user-attachments/assets/cb5f7808-d006-4bff-b862-4ee79108feab" />

**Density Params (1):** Varies the density in clusters, Amplitude of 1 produces clusters that are either full density or empty, amplitudes of 0 produce clusters that are the standard uniform density.  
**Choice Params (2):** Groups tree groups together vs uniform random distribution. Amplitude of 1 produces 1 group per cluster, 0 produces the default uniform random distribution  
**Height Params (3):** Groups trees into taller and shorter clusters. Amplitude of 1 produces clusters at the minimum and maximum tree heights, amplitude 0 leaves tree height uniformly random.

## Materials

X-Plane forests largely comply with the X-Plane Standard Shading Options, but the following properties are not supported:

- Draped geometry
- Detail textures (largely replaced by decals
- TODO: Decals? Control textures?
- TODO: Lit textures?
- Tiling shader

Forests consist of 2D billboards (used as the last LOD) and 3D meshes. Each use their own material. By default, the material you assign to the 3D meshes will be used for the 3D mesh, the material you assign to the 2D billboard meshes will be used for the 2D billboards.

For more details on material properties, see the \[Material Documentation\]([https://github.com/Connor-Russell/Blender-X-Plane-Extensions/wiki/X‐Plane-Materials](https://github.com/Connor-Russell/Blender-X-Plane-Extensions/wiki/X%E2%80%90Plane-Materials)).

### Seasons

Blender X-Plane Extensions has the capability to automatically export seasonal variants of the forest. It will automatically append the season suffix according to the X-Plane convention (this *can* be customized, but I haven't implemented a system for this). The suffixes as \_SU, \_SP, \_FL, \_WI, for summer, spring, fall, and winter, respectively.

If you want to provide seasonal variants, you may enable the **Has Seasons (5 in forest properties)** setting in the forest properties. You will then need to specify the 2D and 3D material for each season. If only one material is provided, it will be used for both 2D and 3D. If neither is provided, that season is omitted.

# Trees

Forests are made of trees. Trees must always have a 2D billboard. Trees can also have up to 3 3D meshes in up to 4 LOD levels (TODO: can we have 12 meshes, 3 per level, or 3 meshes across all levels?).

In Blender X-Plane Extension, trees are represented by an **empty**, their **meshes** are represented by child mesh objects, and the **billboard** is represented by a vertical plane.

Both meshes and the tree object have properties, these are specified in the Object properties for the mesh objects and empty object, respectively.

### Properties

Tree properties are controlled in the X-Plane Forests section in the Object Properties tab:

<img width="770" height="277" alt="Tree Properties" src="https://github.com/user-attachments/assets/f269be9c-cfe9-47d9-adc3-f786097eaf86" />

- **Exportable (1):** Whether this tree can be exported.
- **Weight (2):** This is how often this tree occurs relative to other trees within this layer and group. X-Plane expects a percentage, this can become hard to manage, so the addon allows you to provide a weighted value and it will automatically normalize the frequencies.
- **Minimum Height (3):** This is the smallest the tree will get, in meters.
- **Maximum Height (4):** This is the largest the tree will get, in meters.
    - **Note:** Your tree model can be *any* size, the addon writes the size of the mesh automatically (nominal height if you reference the official .for format), which is used to scale the tree appropriately. This height is derived from the billboard so your billboard should visually align with your meshes!
- **Max LOD (5):** This is the maximum LOD *for this tree*. It overrides the forest-level LOD for this tree, however exceeding the sim calculated max LOD will have no effect - the smaller of the two values will be used
- **Group (6):** The group this tree belongs to (see Layers and Groups)

## Meshes

A tree can contain up to 3 meshes. Trees can have up to 4 LOD levels, so you will traditionally have one mesh per LOD level. LODs are typically additive as they blend out.

### Properties

Mesh properties are controlled in the object properties tab, in the X-Plane Forest group:

<img width="775" height="220" alt="Mesh Properties" src="https://github.com/user-attachments/assets/5cee2ca3-59f5-4971-8f83-4f7459979a4d" />

- **Near LOD (1):** the distance in meters the tree will fully be blended in at.
- **Far LOD (2):** The distance in meters this mesh will be fully faded out at
- **No Shadow (3):** Disables shadow casting for this mesh
- **Bend Scale (4):** This is how much the *whole* tree automatically bends in the wind. The top will bend the most while vertices at Z 0 will not be moved. 
- **Max Displacement (5):** Max distance far this tree bends in meters
- **Max Displacement Speed (6):** The wind speed (in knots?) required to meet the max displacement

### Wind Control

X-Plane supports moving trees in the wind. You however do not create animations. Trees are animated in two ways, full tree bending (specified on the mesh level), and per-vertex "wind flutter" animations. Bend animations are controlled by the mesh bend parameters, and the flutter animations are controlled by vertex weights in 3 groups:

**Stiffness:** Each vertices' weight in this layer group controls how much this vertex can be displaced *laterally* by wind flutter animations, with higher values being more displacement

**Edge_Stiffness:** Each vertices' weight in this vertex group controls how much this vertex can be displaced *vertically* by wind flutter animations, with higher values being more displacement

**Phase:** Each vertices' weight in this vertex group controls the phase offset. X-Plane varies the wind effect over time so there isn’t a static bend amount, the phase offsets this variation. Varying this over the tree keeps the animation from being in sync.

### Billboard

In an X-Plane .for, the billboard is defined by providing min/max UVs. It is important to understand this, because this is why the billboard requitements in X-Plane Blender Extensions are so strict.

To create your tree billboard, you will need a 2D plane. Its bottom should be at Z 0, with the top at a positive Z value. It should be unwrapped at a uniform X and Y scale, with the top of the plane corresponding with the top of the texture.

An easy way to do this right is create a plane, align it to be slightly bigger than your 3D model, with its bottom at Z 0, then go to an orthographic view, face the plane straight on, choose Unwrap > Project From View, and align it to the desired portion of your texture.

# Performance Best Practices

- Try to avoid excessively high polycounts. 1000-2000 is appropriate for most trees, 3000-4000 for very large trees. But less is more, if you can get away with a lower polycount, do it
- Prefer using a texture for branches beyond the trunk vs using individual 3d leaves.
- Try to avoid excessive densities. We've all heard it, "Do not use the forest system for 3D grass!", this is because grass is small, and the typical implementation involves ridiculous densities (say spacing values of 0.5 meters or less), leading to an absurd number of tree points. This is very bad for performance.
    - IF you are going to make 3D grass, make the grass "trees" large so they can be spaced further apart, every time you halve the spacing you quadruple the number of trees (aka instances) the sim needs to draw. For a 32x32 area, grass that is 4x4 in scale results in 64 instances, grass that is 1x1 scale results in 1024 instances! I personally use grass that is around 4x4 meters, then along the edges I use a denser 1x1 then 0.5x0.5 size grass to get more precise edges. This drastically cuts down the number of grass instances, making performance manageable. However YMMV, and for legal reasons, follow LR's advise and don't make 3D grass ;) !
- Check your LODs in sim to make sure you aren't drawing stuff longer than it meaningfully contributes to visuals. You probably don't want to be drawing 3D past 1km, more likely 500m.
- You will likely also want at least 1 intermediate mesh LOD. Consider deleting faces that aren't facing away from the trees center (and therefore are less visible from a distance)

# Wind Best Practices

- Bend Scale, max displacement, and max displacement speed on the mesh control how much the *entire* tree bends, your vertex group simply control "flutter" style animations.
- Stiffness and edge stiffness should generally change gradually. If you have a 2D atlas connected to a 3D branch, the base of the atlas should have stiffness values similar to values at that part of the branch, so they move together.
    - You may want to make 2D atlases single sided while weight painting, then duplicate and flip normals when you're done, so one side doesn't have values that differ from the other.
- Similarly, phase should differ gradually, and in most cases, a single atlas face should have the same phase across its vertices, so it moves together.


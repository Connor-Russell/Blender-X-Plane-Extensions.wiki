# Overview
X-Plane Facades allow for geometry in sim along a polygonal data. The geometry used along the edges of this polygonal placement is defined by **walls**. The **wall** used can be chosen in WED on a per-edge basis, or auto-chosen based on a set of rules (min/max length and heading relative to the first segment). Each wall contains a set of **spellings**. **Spellings** define a set of **segments** that can be used to fill a given length of wall. Within an edge, X-Plane will choose a combination of **spellings** from the current **wall** that best fits the length of the edge. Segments are then compressed, or stretched, to precisely match the length of the edge. Lastly, each **segment** is made up a series of **meshes** and **attached objects**.

Beyond the wall geometry, facades can also have a various number of levels within the **roof**. These roof levels are useful for structures such as parking garages that have multiple floors. The topmost level in a **roof** can have **attached objects**.

Facades can have a variable height. This is implemented via **floors**. Each **floor** definition has it's own fully independent segments, walls, and roofs.

# Facade Implementation in Blender

Now that we know on a conceptual level what a facade is, let's discuss from the top level to the bottom level how a facade is implemented in Blender.

## Facade Definition
The topmost level of a facade is the **facade definition**. This is a set of properties that is tied to a **collection**. It's properties are:

**Name:** This is the name of the facade, it is treated as relative to the Blender file (so relative paths such as ../MyPath.fac are valid)

**Graded:** When enabled, this sets the facade to be flat at the elevation of it's first edge. Otherwise the facade will be draped - that is it's edges will follow the terrain. Typically buildings will be graded, and fences will be draped.

**Ring:** When enabled, this forces the facade to be closed. Otherwise, the facade polygon will be "open" (i.e. if you had 4 nodes in a square you will get a U rather than a square).

**Render Wall:** Whether to render the wall. If disabled, there will be no wall mesh rendered in sim.

**Wall Material:** This is a Blender Material, all params for the facade wall material will be taken from the [X-Plane Material](https://github.com/Connor-Russell/Blender-X-Plane-Extensions/wiki/X%E2%80%90Plane-Materials) data contained in the material

**Render Roof:** Whether to render the roof. If disabled, there will be no roof mesh rendered in sim.

**Roof Material:** This is a Blender Material, all params for the facade roof material will be taken from the [X-Plane Material](https://github.com/Connor-Russell/Blender-X-Plane-Extensions/wiki/X%E2%80%90Plane-Materials) data contained in the material

**Floors:** This is a list of **floors**, as defined in the next section.
## Floors
Each floor defines how to build the facade at a certain height. The floor is chosen by X-Plane based on which floor's height is closest to the height specified for the facade placement in the DSF. Floors contain the following properties:

**Roof Collection:** This is the collection that will be used for set the roof scale, levels, and attached objects for this floor.

**Two Sided Roofs:** Whether the roof levels are two sided in this floor definition. Useful for parking garages

**Roof Collisions:** Whether this roof is solid. Use conservatively as many collision meshes can have a significant impact on performance

**Walls:** This is a list of walls that are used for this floor, as defined in the next section

## Wall
Each wall defines what **segments** will be used along an edge of the facade. It's properties are as follows:

**Minimum Length:** The minimum length of this wall when in placed auto-pick-walls mode

**Maximum Length:** The maximum length of this wall when in placed auto-pick-walls mode

**Minimum Heading:** The minimum heading of this wall relative to the first when placed in auto-pick-walls mode

**Maximum Heading:** The maximum heading of this wall relative to the first when placed in auto-pick-walls mode

**Spellings:** The list of spellings used to select **segments** when building geometry on edges using this wall

- Each spelling has a list of entries. Each entry is a collection name. X-Plane auto calculates the length of the entire spelling, you only need to choose the segments

## Segments
Segments are implemented as **collections** in Blender. The contents of the segments, **meshes** and **attached objects** are implemented as Blender objects, and attached objects, respectively. More on these types below. 

The X-Plane Facade format allows for curved variants of segments, allowing walls to be subdivided for smoother curves, without the excess geometry on straight segments. You can specify curved variants of segments by creating another collection with the same name with "_Curved" appended to the name. When exporting, the plugin will automatically use the _Curved collection for the curved segment.

## Roof Collections
Roof collections are chosen at the floor level. Roof collections contain 1 or more plane objects and optional **attached objects**. The dimensions of the plane object defines the roof scale. Each plane defines another roof level, with the height of that level being the Z position of that plane object.

## Attached Objects
An attached object is an "empty" object in Blender. This object contains parameters in the "Object" properties tab, under the "X-Plane Attached Object" section. The properties are as follows:

**Exportable:** Whether the attached object should be exported

**Resource:** The .obj resource to use

**Draped:** Whether the object should be at ground level, or aligned with the wall position. Has no affect for roof attached objects

## Mesh
A mesh object is a normal object in Blender. Each mesh object has additional properties in the "Object" properties tab, under the "X-Plane Facade Mesh" section. The properties are as follows:

**Far LOD:** Maximum distance to draw in meters

**Group:** What group to draw this mesh in. Consider an offset to the LAYER_GROUP offset

**Cuts:** How many subdivisions this mesh has, used for curve calculations.

**Exportable:** Whether this object is exportable or not.

# Importing
To import a facade, import it with the File -> Import Facade (.fac) option. This will import all the meshes, segments, floors, and other properties. 
# Overview
X-Plane Autogen Point (.agp) files allow for multiple objects, trees, and facades, to be placed on a base texture. These assets are designed to create a self-contained scene that as a single object in WED. In addition, autogen point's ability to place multiple objects as a single object makes them ideal for large objects that contain multiple offset parts (i.e. for LOD optimization) and/or multiple textures. 


Each .agp consists of a base tile, and any number of "annotations", or attachments, to that base tile. These annotations can be objects, trees, tree lines, or facades. In addition, a base tile may have a "crop poly" - that is, a shape that defines a perimeter that is used to crop the base tile. Note that all annotations, and the crop-poly must be within the bounds of the base tile.

# Autogen Point Implementation in Blender

## Autogen Point Export Settings
The Autogen Point export settings are used to configure a collection for export as a .agp. You can find it in the Scene Properties, and you can configure the following properties:
- **Name:** The relative export path for the .agp
- **Layer Group:** The layer group to draw the base tile in
- **Layer Group Offset:** The offset to the layer group
- **Render Tile:** Whether to render the base tile in sim
- **Tile LOD:** The LOD of the tile. Default is 20000
- **Vegetation Asset:** The .for asset to use for trees and tree lines
- **Texture Tiling:** These settings allow you to cut your texture into a grid, which is reassembled in sim based on a mapping texture, allowing you remove tiling from your texture by rearranging the pieces of your texture in a pattern that doesn't repeat nearly as often. Please see the [X-Plane documentation](https://developer.x-plane.com/article/standard-shading-options-for-x-plane-10-scenery/#Tiling_Shader_Options) on this feature

## Base Tile
The base tile of the .agp is created with a simple plane. In order to designate a plane as a "Base Tile", you will need to set it's Type property to Base Tile, in Object Properties > X-Plane AGP Object.

The plane must be UV unwrapped with it's positive Y axis at the top of the texture, and positive X being on the right side of the texture. This orientation matches unwrapping via "project from view" after switching to the top-down view in Blender. The UV scale should be consistent for the X and Y axis. If the texture is not square, you must have a material configured via the included material panel, and have the image loaded, so that the plugin can autodetect the dimensions.

The plane should have it's scale applied. It can be rotated in increments of 90 degrees, the exported .agp will reflect this rotation.


If you don't want the base tile to render in sim, you can uncheck "Render Tile" in the .Agp export properties

### Crop Poly

In some cases, you may want the base tile to be cropped to a shape other than square. This can be done with a "Crop Poly". A Crop Poly is defined with a mesh that create a boundary (see boundary mesh section). In addition, it's type must be set to "Crop-Poly", and it must be a child of the Base Tile. Whether the boundary object is closed or not does not matter

## Boundary Meshes
Boundary meshes are used for tree lines, facades, and crop polygons in autogen points. A boundary mesh is simply an object that creates an outline. This object should be flat on the Z axis, however it may be extruded vertically for ease of use. Please see the below photo for an example.

![Boundary Mesh Example](https://github.com/user-attachments/assets/4e0c971b-df74-4741-97d1-67a2299c8537)

## Attached 
Objects
Objects can be attached to an autogen point with an Empty object. They must be a child of the Base Tile object, and their type must be set to Attached Object (in Object Properties > X-Plane AGP Object). You can also set the following properties:
- **Resource:** The resource of the .obj, this can be a path relative to the .agp, or a library path
- **Draped:** Whether this object is draped, sitting on the terrain, rather than at the MSL of the .agp
- **Show Between Low:** The object setting this object never shows below. When between this low and the next high, this object will show randomly some of the time.
- **Show Between High:** The object setting this object always appears when at or above

## Tree
Trees can be attached to an autogen point with an Empty object. They must be a child of the Base Tile object, and their type must be set to Tree (in Object Properties > X-Plane AGP Object). You can also set the following properties:
- **Layer:** The layer in the .for that should be used for this tree


The tree's width and height are determined by the size of the empty.
## Tree Line
Tree lines can be attached to an autogen point with a Boundary Mesh object. They must be a child of the Base Tile object, and their type must be set to Tree (in Object Properties > X-Plane AGP Object). You can also set the following properties:
- **Layer:** The layer in the .for that should be used for this tree

## Facades
Facades can be attached to an autogen point with a Boundary Mesh object. They must be a child of the Base Tile object, and their type must be set to Facade (in Object Properties > X-Plane AGP Object). You can also set the following properties:
- **Resource:** The .fac to place here. This can be a .fac relative to the .agp, or a library path

## Autosplit Objetcs
Autosplit objects are likely the feature you will find most useful for .agps. Autosplit objects allows you to create a full object like you normally would, but, you can use multiple materials. Upon export, the object will be broken up, the individual parts exported, and they will be recombined in the .agp to show in sim exactly how you'd expect. When you export, animations, lights, etc will be maintained, and everything will be reset after export, so your scene remains unchanged.

To use autosplit objects, simply add an empty to your .agp, parent it to the Base Tile, and set it's type to "Autosplit object". Then, take your object and parent it to the empty. 

**Disclaimer:** More objects with unique materials = more draw calls = less performance! PLEASE use this feature responsibly so as not to turn your user's smooth 60fps sim into a powerpoint presentation!

Autosplit objects have the following properties:
- **Name:** By default, the name of the empty will be used, however you can set a name to be used in the autosplit object parts with this property. The resulting object names will follow the pattern *\_PT\_\<autosplit obj name\>\_\<material name\>.obj*. Note: Blender does not allow duplicate object names, so if you leave this blank, all object part names are garunteed to be unique. If however you set two autosplit objects to use the same name property, you risk two objects with the same name overwriting eachother.
- **LODs:** You can specify the LODs to use for the autosplit object. Simply set the number of LOD buckets, and their min/max range in meters. This corresponds directly to the X-Plane2Blender object exporter LOD settings.
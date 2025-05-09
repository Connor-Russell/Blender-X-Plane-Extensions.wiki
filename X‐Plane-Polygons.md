# Overview

X-Plane Polygons are fairly simple. They consist of material parameters, a scale to repeat the texture, a layer group and an optional physical surface

X-Plane polygons can also optionally contain subtextures, which allow the user to select a part of the texture in the "Texture" panel in WED when using orthographic projection (think how the default draped signs work).

The polygon export settings can be found in the "Scene" tab, under "X-Plane Polygon Exporter". Each collection can have it's exporting enabled or disabled. You can also specify a name, which is treated as a path relative to the Blender file location.

# Material

To specify the material parameters for a polygon, simply create a new Blender material, and configure it as desired. See the [X-Plane Materials](https://github.com/Connor-Russell/Blender-X-Plane-Extensions/wiki/X%E2%80%90Plane-Materials) page for more details.

The polygon collection settings in the scene tab offers some additional polygon specific material options:

### Non-tiling Textures
This switches to NOWRAP textures, basically they don't repeat. Good for orthophotos

### Load Center
This allows you to specify a geographic locaiton to tie the texture to, adjusting the resolution of the textures in sim based on your distance. Lat/lon are of course the location it's resolution is based off, the size is how large the texture is in meters (used in X-Plane downscaling calculations). I.e. if this is an orthophoto that covers 2000 meters, your size should be 2000. And finally resolution is, well, the resolution of your texture

### Texture Tiling
Texture Tiling settings allow you to cut your texture into a grid, which is reassembled in sim based on a mapping texture, allowing you remove tiling from your texture by rearranging the pieces of your texture in a pattern that doesn't repeat nearly as often. Please see the [X-Plane documentation](https://developer.x-plane.com/article/standard-shading-options-for-x-plane-10-scenery/#Tiling_Shader_Options) on this feature

### LR Runway Markings
This is for creating polygons used for default runways. I don't actually know what exactly these parameters do in sim, but they map to the RUNWAY_MARKINGS command. It is plausible in the future we will be able to use our own runway textures, like we use our own service vehicle, hence this features inclusion.

# Geometry
The scale of the polygon is determined by the dimensions of the largest object in the collection. This object should be a flat plane.

# Sub-textures
To specify subtextures, add a smaller plane, and unwrap it on the portion of the texture you want the subtexture to cover. Unwrapping should be done in the usual convention for draped assets - positive Y being the top of the texture, positive X being the right of the texture. You can do this easily by going to the default Blender top down view, switching to an orthographic camera, then unwrapping via "Project to view".

You can have as many subtextures as you want, but, they must all be individual plane objects, you cannot merge them.
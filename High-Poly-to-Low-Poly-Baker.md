# Overview
The high poly to low poly baker allows you to rapidly bake textures from a high poly mesh to a low poly mesh. It is not some new capability - rather it simply automates setting up the materials, baking the individual channels using Blender's bake "Selected to active" functionality, and recombining all the channels in the X-Plane format.

# Usage
To use the high poly to low poly baker:
- Go to the "X-Plane Extensions" page of the Sidebar (also known as N Panel).
- Configure the desired resolution of the baked texture
- Configure the super sampling value (the super sampling value bakes the texture at this time the desired resolution then scales it down for better results (i.e. 1024 resolution with super sampling of 2 bakes at 2048 resolution then downsizes and saves at 1024 resolution, think of it like XP11s SSAA)
- Select all the object you want to bake from
- Then select the object you want to bake _to_ last (so it is the active object)
- Click "Bake from selected to low poly" to start the bake
- Blender will hang during the bake.
- When it is finished, you will find 3 textures saved in the .blend directory, <`collection_name`><`lod suffix`><`albedo suffix`>.png <`collection_name`><`lod suffix`><`combined normal suffix`>.png <`collection_name`><`lod suffix`><`lit suffix`>.png for the albedo, normal, and lit textures, respectively.

Please note the following restrictions:
- Transparency is not baked
- Black areas (i.e. areas nothing was baked to) are not cropped, that is left to you
- There can be any number of source materials, but they must be configured with the X-Plane Extensions material panel, and all textures must be present in the specified paths
- There can only be a single target object and it must have a material that is not a material used on a source object.
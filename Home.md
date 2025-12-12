This Blender Plugin provides additional functionality for X-Plane projects in Blender. It's primary features include:
- WYSIWYG X-Plane Materials
- Facade Exporter
- Facade Importer
- Line Exporter
- Line Importer
- Object Importer
- Polygon Exporter
- Polygon Importer
- Autogen Point Exporter
- Autogen Point Importer

Please note this is an **unofficial** plugin, and is in no way related to Laminar Research.

## Installation
- Download the latest version from the [Releases](https://github.com/Connor-Russell/Blender-X-Plane-Extensions/releases) page
- Open Blender, go to the Edit menu and click Preferences, and navigate to the "Addons" tab
- In the top right, choose "Install", then select "Blender-X-Plane-Extensions.zip" which you just downloaded

## Preferences
Blender X-Plane Extensions includes preferences to adapt the tools behavior to fit your workflow. The available settings are:
- **Show only relevant settings:** This hides the menus for per-object .agp settings, .fac settings, and .lin setting unless the collection the object is in is enabled for export for that type of asset (or in the case of .facs, any collection is enabled for export as a .fac). This can clean up the menu a bit.
- **Always fully reload images:** This changes the image reloading code for the material panel to always load a new image when reloading. This can be useful to turn on if you for some reason can't get an image to reload correctly (you should almost never need this however)
- **Suffixes:** These settings allow you to specify the suffixes used when autodetecting textures off a material name or just an albedo name, and they are used when saving textures from a high poly to low poly bake.

## Known Issues
- Blend modes are not always exporter correctly in autosplit objects in .agps, this is due to misusing the XP2B exporter system. The ultimate fix is using my own exporter, which is being investigated.
- Normal Decal maps do not have final roughness boost parameter set (basically this increases the roughness of the base normal map based on mip-map level in order to compensate for the decal loosing decal and it's effective impact on roughness). This requires calculating the impact on roughness based on the normal map data, which I haven't learned the formulas for yet. This is planned for the future.
- Facade wall naming after importing just uses numbers vs names. If you have an idea for a naming system that makes sense, please let me know!
- Facade/.agp attached object previews (coming in alpha 14) remain after their parent is removed. I'm not sure if this can be solved, other than a messy system of hooking the depscene changed event, which costs performance. For now, simply delete them if they become orphaned, or clear the preview before deleting an attached object.
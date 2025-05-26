# Overview
The X-Plane Material Properties in the Material Properties tab allows you to configure a material with the same parameters you use for X-Plane. With the exception of decals which are not show in Blender, these settings will produce a material that is nearly visually identical to what you would see in X-Plane. 

All texture paths should be relative to the Blender file. Changing any setting will trigger the plugin to sync the Blender visual *settings* and X-Plane2Blender settings to the settings set in the X-Plane Material Panel. Textures however will only be reloaded upon clicking the "Update Material" button. This allows you to reload textures at any point, without selecting them, and allow you to select all your textures at once then loading, vs having to wait for it to load every time you select a texture.

Please note only the NORMAL_METALNESS material model is supported, as this is what is typically used. If you have a specific use case for another model, please do reach out!

# Properties
**Use Separate Material Texture:** This allows you to use a material texture that is separate from your normal map. Mutually exclusive with "draped" property.

**Albedo Texture:** This is your base texture. It is relative to the Blender File

**Normal Texture:** This is your normal map texture. It is relative to the Blender file

**Material Texture:** This is your material map texture, used when Use Separate Material Texture is true. Red channel is metalness, green is glossiness. It is relative to the Blender file.

**Lit Texture:** This is your lit, or emissive, texture. It is relative to the Blender file.

**Brightness:** This is in nits. This setting will only show if you have a lit texture specified.

**Draped:** Whether geometry using this material will be draped on the ground in X-Plane. In addition, this material's albedo and normal will be used as the draped albedo and normal texture.

**Blend Alpha:** Whether this material should have blended alpha for translucency, or cutoff the alpha. This should generally be off for all materials except windows in order to avoid transparency artifacts.

**Blend Cutoff:** This is the level that textures alpha cut off at. Alphas below will be fully transparent, values above will be fully opaque.

**Polygon Offset:** This is used for to specify the polygon offset (also known as ATTR_poly_os). You generally shouldn't touch this except for some very special cases.

**Layer Group:** Specifies the draw layer in X-Plane

**Layer Group Offset:** Specifies the offset within the draw layer. 

**Decal Modulator Texture:** Specifies the control texture for decals. It is relative to the Blender file.

**Decal 1:** Enables the first decal slot. See decal properties

**Decal 2:** Enables the second decal slot. See decal properties


# Decals
Decals in X-Plane are not decals in the sense of a sticker or some form of overlay, rather decals are more accurately described as detail textures. Decals can be keyed to only show on parts of a texture that are a certain color, or be controlled with a control texture. For full details on the decal system, please see the [X-Plane Documentation](https://developer.x-plane.com/article/using-decals-to-add-detail-to-scenery/)

Decals in the X-Plane Material Properties panel are grouped into "slots". Each slot contains an albedo decal (which has an RGB and Alpha component), and a normal map. You can use an albedo, or a normal, or both, for each decal slot. The parameters for albedo and normal textures will only show if a texture is already selected. In addition, you can choose to have the normal map portion of the decal follow the scale, and keying of the RGB component of the albedo texture.

# Decal Properties
**Normal Follows Albedo:** This toggles whether the decal should follow the scale and application control of the RGB component of the albedo decal, or have it's own parameters

**Decal Albedo:** This is the path to the texture for the albedo decal

**Decal Normal:** This is the path to the texture for the normal map decal

**Projected:** This toggles between the decal tiling with the main texture at a given ratio, or projected top down in world space. Note as of this writing, projected decals have a bug in the normal component, causing the lighting of the normals to be rotated with the base texture. 

**Tile Ratio:** This is how many times the decal repeats to one repetition of the base textures

**Scale X/Y:** This is the scale in meters to be used if the decal is operating in Projected mode

**Application Control Parameters:** These control where the decal is applied to the texture. The RGB and Alpha components of the albedo have their own application control parameters, and if the normal follows albedo checkbox is disabled, then there will also be a set of application control paremeters for the normal map decal. Generally speaking, these values are normalized, and summed together to determine whether the decal is applied to a given pixel. For example, you could have a high constant strength (the decal is applied everywhere), and a negative red key, resulting in a decal being applied everywhere but red pixels. Or, 0 for all keys but constant, to get a decal everywhere. Again, for a better explanation, see the [X-Plane Documentation](https://developer.x-plane.com/article/using-decals-to-add-detail-to-scenery/). These parameters are:
- Constant Key Strength
- Modulator Key Strength (uses the control texture)
- Red Key Strength
- Green Key Strength
- Blue Key Strength
- Alpha Key Strength

# CS2 Weapon Sticker Shader for Blender

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/lollpdesu)

The add-on is free. If you want to support it, you can buy me a coffee on Ko-fi.

A Blender add-on that rebuilds the CS2 `csgo_weapon_sticker` pixel shader as shader nodes, translated from the decompiled Vulkan source. It reads stickers straight from your Counter-Strike 2 install with their textures and in-game material settings, and places them on CS2 weapon models in the game's own sticker slots. A console link from the game recreates every sticker of an item at once.

## Install

Download `cs2_weapon_sticker.zip` from the [latest release](https://github.com/lollpdesu/cs2-weapon-sticker-blender/releases/latest). In Blender 4.2 or newer, open **Edit > Preferences > Add-ons**, click the **⌄** menu in the top right, choose **Install from Disk…** and pick the zip.

Restart Blender before installing an update. Windows keeps the add-on's helper library (`pylib.pyd`) locked while it is loaded.

To remove the add-on, click **Uninstall Add-on** in its preferences. Your .blend files keep their sticker materials. On Windows, restart Blender afterwards so the helper library can be deleted.

Tested on Windows with Blender 5.1 and 5.3. The helper library is included for Linux and macOS, but those platforms are untested.

To build the zip yourself: `blender --command extension build --source-dir cs2_weapon_sticker`.

## Sticker browser

The browser is in **3D Viewport > Sidebar (N) > CS2 Sticker**.

The add-on finds the CS2 folder through Steam. If that fails, set it in the add-on preferences: it is the folder that contains `game/csgo/pak01_dir.vpk`.

The sticker list builds itself shortly after Blender starts. The first run reads `items_game.txt` and the English names, which takes about a second; later starts use a cache. Once a minute the add-on checks whether a CS2 update changed the game files and rebuilds the list in the background. New stickers appear in a banner and under **Collection > New in Latest CS2 Update**. **Update Sticker List Automatically** in the preferences turns the check off, and the refresh button at the bottom of the panel rebuilds the list by hand.

Search by name, team, player or tournament, and filter by **Collection** and **Type** (Paper, Glitter, Holo, Foil, Gold, Lenticular, Embroidered). Collections carry the game's capsule names, with each community capsule listed on its own, for example *Fruits And Veggies Sticker Collection*. The thumbnails are the game's preview images.

Click a sticker, pick a target under **Import To**, set **Wear**, and click **Import Sticker**:

* **New Plane** creates a plane with the sticker's aspect ratio at the 3D cursor.
* **Selected Objects** puts the sticker material on the active material slot of the selected objects and uses their own UVs. This is for legacy CS:GO sticker meshes.
* **Weapon (CS2 Model)** adds the sticker to a slot of the active weapon's material. See [Stickers on CS2 weapon models](#stickers-on-cs2-weapon-models).
* **Console Link** places every sticker of an item. See [Console link import](#console-link-import).

An import reads the sticker's compiled material (`stickers/<name>.vmat_c`) and copies every parameter it sets, such as Metallic, Holographic, Glitter, Color Boost, tint and Wear Bias. Parameters the material leaves out keep the shader defaults. The compiled textures (`.vtex_c`) are decoded into the texture slots; channels the shader reads on their own, like the sticker roughness and the glitter mask, become separate grayscale images. **Invert Glitter Mask** is switched on because the game stores that mask inverted. All images are packed into the .blend, so the file opens without CS2, and shared textures such as the scratch map are reused between stickers.

Wear belongs to the item in the game, so the material doesn't contain it. The import uses the value you set.

Sprays and stickers without a sticker material are not listed.

## Stickers on CS2 weapon models

CS:GO weapon models had a separate sticker mesh. CS2 models place stickers on the weapon's second UV map (`TEXCOORD_1`) at fixed positions per weapon and slot, and a sticker mask limits where they can appear. The add-on reads those slots from the weapon model in your game files (the `StickerMarkup` key values in `weapons/models/<weapon>/weapon_*.vmdl_c`), so they match the game and follow its updates.

1. Select the weapon model and set **Import To** to *Weapon (CS2 Model)*.
2. Pick the **Weapon**. 34 weapons are supported.
3. Pick the **Model**: *CS2* for the current model, *Legacy* for the model that legacy finishes use. The two models place their slots differently and use different sticker masks (`_sticker_mask_hd` or `_sticker_mask_legacy`). 21 weapons have a legacy model.
4. Pick the **Slot**. Most weapons have 4 slots; the G3SG1, M4A1-S, USP-S and R8 have 5 and the MP5-SD has 6. They are numbered from the most to the least valued position, following pinkxzy's community guides ([CS2](https://steamcommunity.com/sharedfiles/filedetails/?id=3168600963), [legacy](https://steamcommunity.com/sharedfiles/filedetails/?id=2590458348)), so Slot 1 on the AWP is the scope. Hovering a slot shows its values. Switching the model keeps the slot number.
5. **UV Map** can stay empty. The add-on then uses the second UV map, or the first if the mesh has only one.
6. **X / Y / R** (under Wear) move the sticker away from the slot like custom placement in the game. X and Y shift it along the weapon's UV map, with negative Y towards the top. R adds degrees to the slot's rotation. A console link stores the same three numbers.
7. Click **Import Sticker**. Importing into a slot that already has a sticker replaces it.

The add-on doesn't create a new material or object. It inserts one **CS2 Weapon Stickers** node between the weapon's shader and the Material Output of the active material. Its inputs:

* **BSDF** takes the weapon's own shader, which is wired in automatically. Stickers are drawn over it.
* **Mask** gets the weapon's sticker mask. The add-on loads `*_sticker_mask_hd` or `*_sticker_mask_legacy` from `weapons/models/<weapon>/materials/stickers/` and connects its red channel, sampled with the first UV map.
* **NormalMap** is for the weapon's normal map (Image Texture, Non-Color), so stickers follow its bumps.
* **Normal Strength** (0 to 1, default 0.1) sets how strongly that normal map shows through all stickers on the weapon.

Inside the node, every sticker is its own group (*Slot 1 | …*, *Slot 2 | …*), chained in slot order. Press **Tab** on the node to edit a sticker, for example its Wear. Each sticker group has a **Sticker Placement** panel:

* **UV Placement** is on for CS2 models. Off, the default, uses the Sticker UV unchanged, for planes and legacy sticker meshes.
* **Slot X** and **Slot Y** are the sticker's center relative to the middle of the UV map. Negative Y points towards the top, as in CS2.
* **Slot Scale** says how many times smaller than the UV map the sticker is.
* **Rotation** is in degrees, counter-clockwise. Some slots are rotated in the game, such as the grip slot on most pistols (22.7° on the Glock-18). The game stores this as a fraction of a full turn, and the add-on converts it.

The sticker UV is `(uv - (0.5 + X, 0.5 - Y)) * Scale + 0.5`, rotated around the sticker's center.

## Console link import

This places every sticker of a real or crafted CS2 item on the weapon, with its slot, custom position, rotation and wear.

1. Set **Import To** to *Console Link* and paste the link into **Link**. It looks like `csgo_econ_action_preview 00180920F405…`; a steam:// link with the same hex code works as well. The add-on decodes it offline.
2. Choose where the stickers go. **Selected Model** uses the weapon model you have selected. **Import from Game** imports the weapon from your CS2 files and names it after the skin, for example *AWP | Gungnir*. Each weapon file holds both the CS2 and the legacy model, and only the one the skin uses is imported, with both UV maps and the game's normals. Skin textures are not imported; the model gets a plain grey material of its own.
3. Click **Import from Link**.

The link sets the weapon, the stickers and their slots, offsets, rotations and wear. Whether the skin uses the legacy model comes from `use_legacy_model` in `items_game.txt`. Custom placement is applied the way the game does it: the offset is added to the slot's position, the rotation to the slot's rotation, and the size stays the slot's.

Moved stickers can share a slot number in a link, and each of them still gets its own group. Importing the same link again replaces its stickers. Every **Import from Game** creates a new model.

Older inspect links of the form `…S76561…A…D…` only reference an item on Valve's servers and contain no sticker data, so the add-on can't read them. Importing a model from the game is only available for console links; for the other targets, bring your own model.

## Sticker material

The material settings are in **Properties > Material > CS2 Weapon Sticker**.

* **New CS2 Sticker Material** creates a material in the active slot.
* **Add Sticker Shader to Material** adds the shader to an existing material and connects it to the output, leaving your other nodes in place.
* **Sun** picks the light whose direction drives the holographic spectrum lookup. A Sun lamp in the scene is picked automatically; without one, the direction points mostly straight up.
* **Rebuild Node Tree** regenerates the graph and keeps everything you set or connected.

Each material gets its own node group, `CS2 Weapon Sticker [<material>]`. Besides the finished **BSDF**, the group outputs the raw channels: Base Color, Metallic, Roughness, Normal, Emission, Glitter and Sticker Mask. They hold the sticker's own values without any surface blended in, so use **Sticker Mask** as their alpha if you build your own lighting or bake textures. Sticker Mask is the sticker's coverage, including the soft edge and wear.

On a sticker plane, the material is transparent wherever no sticker is drawn, including worn-away areas, so the plane works as a decal.

Parameters are named after the material's `g_*` values; *Wear*, for example, is `g_flSticker0Wear`. Switches are 0/1 values. Files made with an older version of the add-on get the current node graph when opened and keep their settings and textures.

## Texture slots

Grayscale masks are read from the red channel. The add-on sets the color space and alpha mode of each slot.

| Slot | Shader source | If left empty |
|---|---|---|
| Base Roughness | `g_tNormal` B | 0.5 |
| Sticker Color | `g_tSticker0` RGB (sRGB) | no sticker |
| Wear Mask | `g_tSticker0` A (also the sticker's coverage) | the Sticker Color image's alpha |
| Sticker Normal | `g_tNormalRoughnessSticker0` RG | flat |
| Sticker Roughness | `g_tNormalRoughnessSticker0` B | **0.1** |
| Self Illum Mask | `g_tNormalRoughnessSticker0` A | 0 |
| Holo Mask | `g_tSfxMaskSticker0` RGB (R mask, G/B spectrum offset) | 0 |
| Holo Spectrum | `g_tHoloSpectrumSticker0` (sRGB) | rainbow placeholder |
| Glitter Mask | `g_tSfxMaskSticker0` A, white = glitter | no glitter (with **Invert Glitter Mask** on: glitter everywhere) |
| Glitter Normal | `g_tGlitterNormalSticker0` RG | flat |
| Glitter Normal Mask | `g_tGlitterNormalSticker0` A | 1 |
| Sticker Scratches | `g_tStickerScratches` R | none |

The compiled `g_tSfxMaskSticker0` alpha holds the glitter mask inverted, with black meaning glitter. Turn on **Invert Glitter Mask** if your glitter mask comes from that channel.

**Foil Using Glitter Mask** (`g_bFoilUsingGlitterMaskSticker0`, SFX panel) arrived with the Singapore 2026 stickers. When it is on, the black areas of the glitter mask also count as metal, so a foil sticker is metallic only in parts. The import sets it from the sticker's material.

Set **Normal Format** to *Standard RGB* if your sticker normal maps are regular RGB normal maps instead of raw hemi-octahedral RG.

## Weapon normal map (Base Weapon panel)

The normal map of the weapon under the sticker (`g_tNormal`) is a node input. Open the group node's **Base Weapon** panel and connect an Image Texture set to *Non-Color* to **Base Normal**, sampled with the weapon's UV. The sticker's own normal is built on top of it, so bumps and scratches in the weapon show through. Left unconnected, the surface is flat.

* **Base Normal Hemi-Oct**: on for a raw compiled CS2 normal map (hemi-octahedral RG), off for a regular RGB normal map.
* **Base Normal DirectX**: on for DirectX-style RGB normal maps with a flipped green channel.
* **Base Normal Strength**: 0 is flat, 1 is full strength, default 0.1. On weapons, the **Normal Strength** slider of the CS2 Weapon Stickers node drives this value for every sticker.

These settings are separate from the sticker's **Normal Format**. Files from 1.0.0 that used the old *Base Normal* texture slot are converted when opened.

## Differences from the game

The surface computation is translated line by line: PBR color fitting (normal, legacy tint, metallic and dark-metallic levels), tint and saturation, color boost, glitter, the holographic spectrum, self-illum, wear, scratches, paper backing, roughness preservation, the sticker edge sample and normal blending. It matches a Python port of the GLSL to within 2×10⁻⁶. These parts differ:

* **Lighting.** Blender's renderer replaces CS2's lighting (light binner, cubemaps, lightmaps, BRDF lookup table, fog). The shader's outputs feed a Principled BSDF with GGX and F0 = 0.04, the same material model. Glitter is added as a Diffuse BSDF on top, as the engine adds it to the diffuse lighting.
* **Mip levels.** Shader nodes can't read mip levels or screen-space derivatives. The base normal and AO under the sticker are read at full resolution instead of mip 3 or lower, and the glitter distance fade is fixed at the close-up value.
* **Editor-only effects** are left out: the peel animation, mouse-over and drag highlights, store mode, wear preview and the level-load flash.
* **Holo under glitter.** In the game, glitter areas sample the holo mask and spectrum pixel-sharp, which looks broken in Blender close-ups. Here the holo always uses smooth sampling, the glitter mask only affects glitter, and the Holo Spectrum uses Smart interpolation.
* **Weapon surface and AO.** On sticker planes there is no weapon surface or ambient occlusion under the sticker. The game blends color, roughness, metalness, emission and glitter with that surface by the sticker's coverage; the plane uses the same coverage once, as transparency, so whatever is behind the decal stands in for the surface.

## Credits

* Reading the game files uses part of **[SourceIO](https://github.com/REDxEYE/SourceIO)** by REDxEYE (MIT License, see `cs2_weapon_sticker/sourceio/LICENSE`): its native helper library (VPK reader, BCn texture decoding, LZ4/Zstd, meshoptimizer decoding) and its binary KeyValues3 reader.
* File layouts follow **[ValveResourceFormat / Source 2 Viewer](https://github.com/ValveResourceFormat/ValveResourceFormat)** (MIT License).
* The slot order follows the community guides by **pinkxzy** on Steam ([CS2](https://steamcommunity.com/sharedfiles/filedetails/?id=3168600963), [legacy](https://steamcommunity.com/sharedfiles/filedetails/?id=2590458348)).
* Versions before 1.3.0 used the sticker slot table from **[KeisariKine/cs2-stickers-blender](https://github.com/KeisariKine/cs2-stickers-blender)**.
* Not affiliated with or endorsed by Valve. Counter-Strike and CS2 are trademarks of Valve Corporation. The add-on reads your own game install and contains no game files.

## License

MIT, see [LICENSE](LICENSE). The bundled SourceIO subset in `cs2_weapon_sticker/sourceio/` is MIT licensed by REDxEYE, see its own LICENSE file.

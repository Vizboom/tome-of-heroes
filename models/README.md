# 3D paperdoll models

Used by the Equip tab's 3D paperdoll (see the `3D PAPERDOLL` module near the end of `index.html`). Everything here is CC0 except the race bodies and the Higgsfield-made art below.

- **Universal Base Characters** (Standard) and **Modular Character Outfits – Fantasy** (Source: Knight, Noble, Wizard, Ranger and Peasant, first colourway) by [Quaternius](https://quaternius.com), licensed [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
- Converted from the packs' glTF exports: textures stripped out of the models (they are shared and live in `tex/`; UVs are kept), meshes quantized and meshopt-compressed; textures resized to 1024px WebP.
- The original packs are attached to the `Models-raw` release.

`Base_*` are the full-body characters; the viewer uses their skeleton and their head, eyes and brows (the outfits cover the rest). Their textures are in `tex/` as `Base_Male`, `Base_Female` (the pack's Light skin, drawn as shading and tinted to each race's tone), `Base_*_N`, `Base_Brows_1`/`_2` (tinted to the hair colour) and `Base_Eye`. `Female_*`/`Male_*` are outfit parts on the same skeleton.

## Race bodies (`Race_*`)

- **Characters – Fantasy Races Kit** (Source version) by [Quaternius](https://quaternius.com), licensed under the **Quaternius Asset License (QAL) v1.0** (https://quaternius.com/license.html), **not CC0**. They may be used in this app but must not be redistributed as assets: don't attach the original pack to a public release or copy these files into other asset collections.
- `Race_Elf`, `Race_Orc`, `Race_Dragonborn`, `Race_SeaElf` (Water Elf with ears) and `Race_Triton` (Water Elf with fins), `_Male`/`_Female`. The Ape bodies aren't used. They share the paperdoll's skeleton (Dragonborn adds tail bones), so every outfit part fits.
- Converted from the pack's GLB exports: textures stripped out (they live in `tex/` as `Race_<Race>_<Body>_<colourway>.webp`, `Race_<Race>_<Body>_N.webp`, `Race_Hair*.webp` and `Eye_*.webp`, 1024px WebP, eyes 128px), the Elf horn option removed, vertex colours and spare UV sets dropped, meshes quantized and meshopt-compressed.
- Only the head and neck of the body are drawn (the outfits cover the rest); eyes, hair, fin-ears and the Dragonborn tail are shown, and hair hides under helmets and hoods. The Dragonborn tail is rigged sticking straight back, so the viewer poses its bones to hang (`TAIL_REST`). Which race gets which body and colourway is `RACE_BODIES` in `index.html`; all other races keep the mannequin.

## Race heads (`heads/`)

- `Gnome_Male`, `Gnome_Female`, `Bugbear_Male`, `Bugbear_Female`, `Owlin_1` (great horned owl), `Owlin_2` (barn owl) and `Owlin_Wing` were generated with [Higgsfield](https://higgsfield.ai): a concept image each, then image-to-3D with PBR maps.
- So were `Human_*`, `Elf_*`, `Drow_*`, `Dragonborn_*`, `Satyr_*`, `Goliath_*` (each `_Male`/`_Female`) and `Satyr_Leg` (worn in place of the shoes when no boots are equipped; origin on the floor under the shin). Their hair is painted key green and the Dragonborn's scales key red: the viewer swaps that paint for the character's hair colour or dragon ancestry (`key` in `RACE_HEADS`, `DRAGON_COLS`, `KEY_LUM`).
- `Goliath_*` (stone-grey skin with lithoderm patches; the male's beard and the female's braid are the key paint) were scaled to `Human_Male`'s skull width (the male ×1.06), crown and face front, cut to 10,000 triangles, and faint green tints left on the skin by image-to-3D were turned grey.
- The Dragonborn still take their tail, recoloured, from `Race_Dragonborn_*`. `Race_Elf_*` is no longer used by the viewer; Sea Elves and Tritons keep their `Race_*` bodies.
- Metres on the unscaled figure, +Z front, origin at the `Head` bone (`Owlin_Wing`: at the shoulder joint, mirrored for the right side). They ride rigidly on that bone and replace the base head; the base neck stays, tinted. meshopt, WebP textures.
- Which race gets which head, its hand covering (`tex/Mat_fur`, `tex/Mat_feather`, `tex/Mat_scale`, also from Higgsfield) and how far headgear is let out to fit it is `RACE_HEADS` in `index.html`; heights and proportions are in `RACE_BUILD`.

## Repainted textures

- The head, ear, fin and tail areas of `Base_*` and `Race_*`, plus `Race_Hair`, `Knight`, `Noble`, `Peasant`, `Ranger` and `Wizard`, carry detail repainted with Higgsfield (scales, skin creases, hair strands, stitching, brocade, scratched steel). Only that detail was taken: UV layout and overall colours are the packs' own. Each body was repainted in its first colourway and the detail carried over to the others.
- The same detail is worked into the matching `*_N` normal maps. Outfit textures are 1536px, the rest 1024px; `*_ORM` maps are unchanged.
- `Eye_Orc` is `Eye_Brown` with an amber iris (the pack's was blank white).
- The race textures are still derived from QAL assets, so the terms above apply to them too.

## Weapons (`weapons/`)

- All generated with [Higgsfield](https://higgsfield.ai): a concept image each, then image-to-3D with PBR maps. They replaced the untextured Quaternius models, whose originals are attached to the `Models-raw` and `Weapons_Objects` releases.
- Every file is baked to the doll's convention: metres, grip at the origin, length along +Y; single blades face +X; bows bulge toward +X with the string (added while baking) on -X; shields face +X. The crossbow's stock runs along +Z.
- About 3,000-7,000 triangles each, meshopt-compressed, with WebP textures inside the GLB: colour 640px (shields 768px), the other maps 512px. `Mace`, `Crossbow` and `Wand` use 512px throughout.
- `Staff`, `IceStaff`, `GlassStaff`, `Claymore` and `Bow_Evil` carry a glow map; `GlassStaff` is part transparent.
- Which item shows which model is `_weaponModel` in `index.html`.

## Surfaces (`tex/Mat_*`)

- Tileable steel, gold, wood, leather, cloth and stone, generated with Higgsfield, evened out and made seamless, 512px WebP. `Mat_*_N` are normal maps derived from each one's brightness.
- Used for the hats, cape and code-built props (`surfMat`), and the floor.

## Interface art (`ui/`)

- `mannequin.webp` (2D paperdoll without a portrait) and `felt.webp` (dice table), generated with Higgsfield.

## Item icons (`icons/`)

- Weapons, shields and staffs are rendered from the models in `weapons/` (three.js, orthographic, transparent, 128px WebP), apart from `Mace`, `Crossbow` and `Wand`, which belong to the next group.
- The other icons are 128px WebP, repainted with Higgsfield from the renders described below, keeping each one's shape, angle and colours. `Wand`, `Rod`, `Spear`, `Crossbow`, `Mace`, `Whip`, `Boots`, `Cloak`, `Belt`, `Helmet`, `Orb` and `Tools` are new.

- The originals: rendered icons from the same Quaternius RPG items pack, CC0 1.0: trimmed and resized from the pack's 1000px PNGs to 96px WebP. Only the icons the app can pick are kept.
- Which item shows which icon is `itemIconName` in `index.html` (by name, then type); weapons, shields and staffs pick the same model the paperdoll shows. Items with no fitting icon (slings, nets, some wondrous items) keep the type's emoji.
- The original pack (Weapons and Objects zips, with Blender, FBX and OBJ exports) is attached to the `Weapons_Objects` release.

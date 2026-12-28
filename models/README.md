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

## Repainted textures

- The head, ear, fin and tail areas of `Base_*` and `Race_*`, plus `Race_Hair`, `Knight`, `Noble`, `Peasant`, `Ranger` and `Wizard`, carry detail repainted with Higgsfield (scales, skin creases, hair strands, stitching, brocade, scratched steel). Only that detail was taken: UV layout and overall colours are the packs' own. Each body was repainted in its first colourway and the detail carried over to the others.
- The same detail is worked into the matching `*_N` normal maps. Outfit textures are 1536px, the rest 1024px; `*_ORM` maps are unchanged.
- `Eye_Orc` is `Eye_Brown` with an amber iris (the pack's was blank white).
- The race textures are still derived from QAL assets, so the terms above apply to them too.

## Weapons (`weapons/`)

- **Medieval Weapons** by [Quaternius](https://quaternius.com), CC0 1.0 (licence file in the pack): swords, claymore, daggers, axes, hammers, spear, scythe, bows and shields.
- **RPG Asset Pack** by [Quaternius](https://quaternius.com), CC0 1.0 per the pack's listing (the zip itself carries no licence file): `IceStaff`, `Staff`, `WoodenStaff`. Its exports have no material colours (they live in the Blender node materials), so these were coloured by material name (Wood, Gem, Ice, Staff).
- Converted from the packs' OBJ exports: each weapon merged to one mesh, then welded and meshopt-compressed. The originals are attached to the `Models-raw` release.
- Every file is baked to the doll's convention: metres, grip at the origin, length along +Y, blade edges along ±X; bows bulge toward +X with the string on -X; shields face +X. Staffs are 1.6 m with the grip a third of the way up.
- **RPG items pack** (`Objects.zip`; its licence file calls it "LowPoly Models") by [Quaternius](https://quaternius.com), CC0 1.0: the golden variants `Sword_Big_Golden`, `Dagger_Golden`, `Axe_Small_Golden`, `Axe_Double_Golden` and `Hammer_Double_Golden`, used for legendary and artifact gear. These share their meshes with the Medieval Weapons ones, so each was baked with the transform that maps its steel twin onto the existing model (the hammer is matched on its haft, where the hand grips). `Axe_Double_Golden` is a different axe from `Axe_Double`, so it is scaled to the same length with the grip at mid-haft.
- Which item shows which model is `_weaponModel` in `index.html`; only whips are still built in code.
- `Mace`, `Crossbow` and `Wand` were generated with [Higgsfield](https://higgsfield.ai) (image, then image-to-3D with PBR maps), baked to the same convention, with 512px WebP textures inside the GLB. The crossbow's stock runs along +Z.
- The Quaternius weapons carry no texture coordinates or textures: the viewer box-projects them and gives each material name a shared surface (`WEAPON_SURF`, `_boxUV`).

## Surfaces (`tex/Mat_*`)

- Tileable steel, gold, wood, leather, cloth and stone, generated with Higgsfield, evened out and made seamless, 512px WebP. `Mat_*_N` are normal maps derived from each one's brightness.
- Used for the weapons, hats, cape and code-built props (`surfMat`), and the floor.

## Interface art (`ui/`)

- `mannequin.webp` (2D paperdoll without a portrait) and `felt.webp` (dice table), generated with Higgsfield.

## Item icons (`icons/`)

- All icons are 128px WebP, repainted with Higgsfield from the renders described below, keeping each one's shape, angle and colours. `Wand`, `Rod`, `Spear`, `Crossbow`, `Mace`, `Whip`, `Boots`, `Cloak`, `Belt`, `Helmet`, `Orb` and `Tools` are new.

- The originals: rendered icons from the same Quaternius RPG items pack, CC0 1.0: trimmed and resized from the pack's 1000px PNGs to 96px WebP. Only the icons the app can pick are kept.
- The pack has no shields or staffs, so `Shield_*`, `Staff`, `IceStaff` and `WoodenStaff` were rendered from the GLBs in `weapons/` (three.js, orthographic three-quarter view, transparent background) and put through the same trim and resize.
- Which item shows which icon is `itemIconName` in `index.html` (by name, then type); shields and staffs pick the same model the paperdoll shows. Items with no fitting icon (slings, nets, some wondrous items) keep the type's emoji.
- The original pack (Weapons and Objects zips, with Blender, FBX and OBJ exports) is attached to the `Weapons_Objects` release.

# Hearthland texture checklist

Textures of minetest_game. `[x]` = reworked in this pack, `[~]` = work in progress (in the pack, not happy with it yet). `[-]` = left as the original on purpose.

## Status

Last updated 2026-12-23.

- Done and liked: dirt, dry dirt, grass, dry grass (russet), snow, the three sands, stone, desert stone, the three sandstones (painted from scratch in Krita, `.tools/sandstone/v9_krita_dressed/`, with stairs and slabs), cobble, desert cobble, mossy cobble (sides and top), and stone/desert stone/sandstone bricks and blocks (Krita dressed stone bases `.tools/masonry/v1/` + runtime overlays `mtgwa_brick_overlay.png` / `mtgwa_block_overlay.png` from `.tools/masonry/v3/`, with stairs and slabs).
- Trees: apple bark and cut top (`.tools/trees/v3/`) and apple planks with stairs and slabs (`.tools/planks/v10/`, three boards per 32px tile with nails, not world-aligned so rotation works) done. Bark: one 32px tile per node, not world-aligned so rotated logs work, sides shaded to look rounded.
- Apple wood is done and liked: bark, top, planks, fence, rail and gate (gate and fence sources in `.tools/fences/v1/`).
- Pine bark and top are done (`.tools/trees/pine_v2/`, top from `pine_v1`); warm pine planks and fences (`.tools/planks/v7/`) done too.
- Jungle bark and top are done (`.tools/trees/jungle_v9/gen.py`, which adds ridges and vines to the `jungle_v8` bark); jungle planks and fences (`.tools/planks/v12/`) done too.
- Aspen bark A, top and three-board planks done (`.tools/trees/aspen_v1/`, `.tools/planks/v9/`).
- Acacia bark and top done (`.tools/trees/acacia_v2/`, variant A; top rim recoloured in `acacia_top.png`); acacia planks and fences done too.
- Idea: other patterns for the full plank nodes.
- `.tools/planks/v5/wire.py` writes the planks, stairs, fence and gate lines in override.txt; rerun `.tools/planks/v7/gen.py` `v12/gen.py`, `v9/gen.py` and `v10/gen.py` after it to keep the pine, jungle and three-board aspen and apple textures.
- Wood and steel doors with their inventory icons are done and liked (`.tools/door/v4/`, `steel_v2/`, `items_v1/`). The door model mirrors both faces, so door textures are painted flipped.
- Leaves are done and liked: the 10 default ones, scripted with a leaf form per species (`.tools/leaves/v1/gen.py`, which also rewrites the leaves block at the end of override.txt; acacia is drawn by `.tools/leaves/acacia_v3/gen.py A wire` with separate canopy sides from `.tools/leaves/acacia_sides_v1/gen.py wire`). Canopies are world-aligned `mtgwa_*` files; the 32px files under the original names serve simple mode and bushes.
- Ores (done and liked): coal, iron (rust), copper, tin (silvery), gold from Strata overlays (`.tools/ores/v1/`, recolors in `.tools/ores/v2/`), mese and diamond generated (`.tools/ores/v4_embedded/gen.py`); all are `mtgwa_mineral_<ore>.png` overlays on `mtgwa_stone.png` in override.txt. Own 32x32 `default_stone.png` is the fallback base for other mods' ores.
- Also done: gravel, clay, ice, permafrost (plain, moss, stones), coniferous and rainforest litter, and the metal, coal, mese and diamond blocks (`.tools/metal_blocks/`, `.tools/crystal_blocks/`, `.tools/coal_block/`).
- Chest and locked chest are done and liked: plank panels in a darker wood frame (`.tools/chest/v1/gen.py A`; it also writes the chest lines in override.txt).
- Furnace is done and liked: dressed stone with an arched mouth, 12 frame fire when lit (`.tools/furnace/v1/gen.py wire`, which also writes the furnace lines in override.txt).
- Fire is done and liked: the furnace flames on transparency, 12 frame loop (`.tools/fire/v1/gen.py wire`).
- Green and dry grass tufts are done and liked: thin blades, dark base, a slightly different tip tint per height (`.tools/grasses/v5_tints/gen.py wire`). Jungle grass is done and liked too: 54x54 to match its 1.69 visual scale, loose muted leaves (`jungle_v2/gen.py wire`). Marram grass (`v4_dry_marram/`, whose `wire` also overwrites the dry grass) is done and liked.
- Farming soils and straw are done and liked: `mtgwa_furrows*` and `mtgwa_wet_side` overlays on the three grounds, straw world-aligned with stairs and slabs (`.tools/farming/soil_v1/gen.py wire`, which also rewrites the farming block in override.txt).
- Farming crops and seeds are done and liked (`.tools/farming/crops_v1/gen.py wire`): cotton flowers at stage 7, only wheat 8 is gold.
- Ferns and dry shrub (`.tools/ferns_shrub/v1/gen.py wire`) are done and liked.
- Flowers and mushrooms (`.tools/flowers/v1/gen.py wire`) are done and liked.
- Water lily (`.tools/waterlily/v2/gen.py wire`) is done and liked.
- Bush stems (`.tools/bush_stems/v1/gen.py wire`) are done and liked.
- Saplings (`.tools/saplings/v1/gen.py wire`, reuses the bush stem and flower scripts) are done and liked.
- Papyrus, kelp and all six corals (`.tools/water_plants/v1/gen.py wire`) are done and liked.
- Cactus and its seedling (`.tools/cactus/v2/gen.py wire`) are done and liked.
- Apple, butterflies and firefly, with icons (`.tools/critters/v1/gen.py wire`) are done and liked.
- Glass, drinking glass, steel and firefly bottles, with their inventory icons (`.tools/vessels/v1/gen.py wire`), are done and liked.
- Obsidian, obsidian brick and block (baked, lit in the obsidian palette), clay brick (two courses per node, own top and bottom, left and right faces one course out of step so corners interlock) and its item, with stairs and slabs (`.tools/obsidian_brick/v2/gen.py wire`), are done and liked.
- Bookshelf and vessels shelf, with their empty slot icons (`.tools/shelves/v1/gen.py wire`, which also puts the apple planks on their other faces), are done and liked.
- Glass and obsidian glass: nodes, stairs and slabs, pane edges, doors and door icons (`.tools/glass/v1/gen.py wire`), done and liked.
- Wool, all 15 colours: fine knit in natural dye colours (`.tools/wool/v2/gen.py wire`), done and liked. `.tools/wool/v1` holds the other weaves.
- Simple and fancy bed with their icons: wool red and white cloth, apple fence wood (`.tools/beds/v3/gen.py wire`), done and liked.
- Water and river water, still and flowing (`.tools/water/v3/gen.py wire`, generated gentle waves; `v1` glints and `v2` old-project normal maps also have a `wire` option for comparing), done and liked. Test with reflections on and off; reflections need waving water and dynamic shadows on, and halve the texture colour.
- Lava, still and flowing (`.tools/lava/v3/gen.py wire`, hard crust plates that drift, merge and split; `v2` has still plates in three crust amounts), done and liked.
- Green and dry grass tops reworked to 16x16 nodes without broad patches (`.tools/grass_top/v2/gen.py wire` and `dry_v2/gen.py wire`), done and liked. `gen_grass.py` would overwrite them.
- Trapdoors, steel bars and wall signs (`.tools/nodeboxes/v2/gen.py wire`) are done and liked.
- Steel bar door with its icon, and the two sign icons (`.tools/nodeboxes/bar_door_v1/gen.py wire`) are done and liked.
- Ladders and the torch with its icon (`.tools/ladder_torch/v2/gen.py wire`) are done and liked.
- Rails: normal, powered and brake (`.tools/rails/v1/gen.py wire`), and the moreores copper rail (`.tools/rails/copper_v1/gen.py wire`), are done and liked.
- Rail cart with its icon faces (`.tools/cart/v5/gen.py wire`, body covers the wheel tops, see-through below) is done and liked.
- TNT, gunpowder trails, TNT stick and explosion particles (`.tools/tnt/v2/gen.py wire`) are done and liked.
- Bones block (`.tools/bones/v2/gen.py wire framed`; `plain` has no frame) is done and liked.
- Cloud block and footprint (`.tools/cloud_footprint/v1/gen.py wire`) are done and liked.
- Lumps and flint, silver and mithril included (`.tools/lumps/v2/gen.py wire`), are done and liked.
- Ingots, silver and mithril included (`.tools/ingots/v2/gen.py wire`, which also keeps our steel ingot when technic renames it to wrought iron), are done and liked.
- Diamond, mese crystal and fragment, obsidian shard (`.tools/gems/v1/gen.py wire`) are done and liked.
- Wooden tools and hoe (`.tools/tools/v3/gen.py wire`) are done and liked.
- Stone tools and hoe, own chipped shapes (`.tools/tools/stone_v1/gen.py wire`), are done and liked.
- Steel tools and hoe (`.tools/tools/metal_v1/gen.py wire steel`, shapes shared with the other metals) are done and liked.
- Silver tools and hoe (`.tools/tools/metal_v1/gen.py wire silver`) are done and liked.
- Bronze tools and hoe, plainer shapes (`.tools/tools/metal_v1/gen.py wire bronze`), are done and liked.
- Mithril tools and hoe, plus the Farming Redo scythe (`farming_scythe_mithril.png`, not counted below), steel shapes drifting from blue to purple (`.tools/tools/metal_v1/gen.py wire mithril`), are done and liked.
- Mese tools and hoe, own faceted crystal shapes held in steel sockets and prongs (`.tools/tools/crystal_v2/gen.py wire mese`; `crystal_v1` ties them on with cord instead), are done and liked.
- Diamond tools and hoe, based on the mese shapes, with dark gunmetal fittings, handle caps and a flared hoe (`.tools/tools/crystal_v2/gen.py wire diamond`), are done and liked.
- Stick, flint and steel, bug net and both keys (`.tools/hand_items/v1/gen.py wire`) are done and liked.
- Steel buckets, empty and with water, river water and lava (`.tools/buckets/v1/gen.py wire`), are done and liked.
- Wheat, flour, bread, cotton and string items (`.tools/farming/items_v1/gen.py wire`) are done and liked.
- All 15 dyes, pigment in a wooden dish in the wool colours (`.tools/dyes/v1/gen.py wire`), done and liked.
- Mese lamp, leaded glass panes around an octagon (`.tools/meselamp/v6/gen.py wire leaded`), done and liked.
- Mese post light, one tall leaded pane with a small pane above and below (`.tools/meselamp/post_v1/gen.py wire`), done and liked. `.tools/nodeboxes/v2/gen.py wire` would overwrite it with the old design.
- Paper, both books, blueberries, glass fragments, screwdriver, binoculars and boat (`.tools/items_v1/gen.py wire`; the boat icons are renders of the game's model with our planks) are done and liked.
- Snowball and mapping kit (`.tools/items_v2/gen.py wire`; rerun it after `items_v1`, which installs the old ones) are done and liked.
- HUD: wooden hotbar with iron corners, brass selected slot, hearts and bubbles (`.tools/hud/v1/gen.py wire`, then `.tools/hud/v4/gen.py wire` for the see-through empty bubble and `.tools/hud/v5/gen.py wire` for both hearts) are done and liked. `heart_gone.png` and `bubble_gone.png` replace the engine's invisible ones (not counted below).
- GUI: dressed stone form background in a wooden frame, hotbar row slots, furnace fire and arrows, crafting arrow (`.tools/gui/v1/gen.py wire`, then `.tools/gui/v2/gen.py wire`) are done and liked.
- Digging cracks (16 stages; the engine takes the count from height / width), item smoke and the bare hand (`.tools/crack_smoke_hand/v1/gen.py wire`, then `.tools/crack_smoke_hand/v2/gen.py wire` for the plain hand and `.tools/crack_smoke_hand/v3/gen.py wire` for the 70% opaque cracks) are done and liked.
- Creative and craft guide icons (`.tools/menu_icons/v1/gen.py wire`, then `.tools/menu_icons/v2/gen.py wire` for the faint trash icon, which sits behind a slot, and `.tools/menu_icons/v3/gen.py wire` for the arrows; the furnace icon is the first frame of our lit furnace) are done and liked.
- Player skin `character.png` (not counted below), the settler outfit, and the flat player sprites made from it (`.tools/player_skin/v1/gen.py wire settler`, then `.tools/player_skin/v2/gen.py wire` for the 64x32 skin; `sam` and `traveller` are the other outfits) are done and liked.
- `character.png` must stay 64x32: `skinsdb` cuts its previews from fixed pixel positions, so a larger skin breaks them.
- Fence and fence rail icon stencils, 32x32 (`.tools/fences/overlay_v1/gen.py wire`), are done and liked.
- Fence rework without the dark outlines, about 10% darker (`.tools/fences/v2/gen.py wire`): fence, rail and gate in all five woods are done and liked. Rerunning `.tools/planks/v5/wire.py`, `v7/gen.py` or `v12/gen.py` brings the outlines back; run `v2` after them.
- Planks with lighter board lines and nails (`.tools/planks/v13/gen.py wire`): all five woods are done and liked. Rerun it after any older `.tools/planks` script, which would bring the dark lines back.
- Unified Inventory panels and slots (`.tools/unified_inventory/v1/gen.py wire`; the form panel is a copy of `gui_formbg.png`, so rerun it if that changes) are done and liked.
- Unified Inventory page arrows, search, trash slot, crafting arrows, clear, rotate and mapgen ore icons (`.tools/unified_inventory/icons_v1/gen.py wire`; search and clear are copies of the creative ones, so rerun it if those change) are done and liked.
- Unified Inventory tab, category, bag and symbol icons (`.tools/unified_inventory/icons_v2/gen.py wire`) are done and liked.
- Unified Inventory waypoint page and craft patterns (`.tools/unified_inventory/waypoints_v1/gen.py wire`; the button backgrounds, XYZ and `ui_no.png` are layered unscaled, so keep them all 32x32) are done and liked.
- Pack preview `screenshot.png` (900x600) and eleven full-size page shots in `.tools/preview/v1/page/`, from a homestead built by `.tools/preview/v1/build.lua` on a scratch copy of the xlog2 seed (`shoot.sh`), are made; the preview is the left 3:2 part of `2_homestead_sun.png`.
- Sun and moon (`.tools/sky/v1/gen.py wire`, not counted below; the engine draws plain squares without them, and the moon is painted dark because bloom lifts it) are done and liked.
- Left as the original on purpose (`[-]` below): `default_invisible_node_overlay.png` (developer marker for hidden nodes), `doors_hidden_segment.png` (icon of a hidden node, never seen in normal play) and the two unused torch files.

## Notes

- Other mods (not counted below): `moreores:silver_block` is done (`.tools/metal_blocks/v11/`), `moreores:mithril_block` is done (`.tools/metal_blocks/v12/`), silver and mithril ores are done (`.tools/ores/v5/`), `basic_materials:brass_block` is done (`.tools/metal_blocks/v13/`).
- `3d_armor` (not counted below, 166 textures) is all done and liked. The steel set with shield, previews and icons, and the character preview are done and liked (`.tools/armor/plate_v1/gen.py wire`, then `.tools/armor/plate_v3/gen.py wire` for the redrawn helmet and boots icons; build further metals from v3; the left and right legs overlap in the model, so `weld()` in `plate_v1/gen.py` makes the shared inner pixels equal (2 columns on leggings, 3 on boots), needed for every set; the shallow neckline is in `plate_v1/gen.py`, the first open one in `plate_v1/gen_open_neck.py`; `.tools/armor/model.py` renders sets on the real model). Bronze (hammered, leather trim), gold (red trim, `fluted` is used for now; `polished` and `feathered` are kept in `.tools/armor/metals_v2/`) and mithril (scaled, blue to violet, silver trim) with shields are done and liked (`.tools/armor/metals_v1/gen.py wire`, then `.tools/armor/metals_v2/gen.py wire <gold variant>` for bronze and gold, then `.tools/armor/mithril_v2/gen.py wire` for mithril with a scaled waist and shield and no rivets). Diamond and crystal (cut gem panels in thin gunmetal frames, sparkles and slight colour fringes) with shields are done and liked (`.tools/armor/gems_v3/gen.py wire`). Wood (planks tied with cord) and cactus (ribbed hide with spines and stitched edges) with plain and steel-rimmed enhanced shields are done and liked (`.tools/armor/plants_v1/gen.py wire`, then `.tools/armor/wood_v2/gen.py wire` for wood with single nailed boards on helmet and boots). Nether (rough dark plate with glowing cracks, `.tools/armor/nether_v1/gen.py wire`) and admin (see-through with cyan and magenta neon lines, `.tools/armor/admin_v1/gen.py wire`; worn armor pixels can only be fully opaque or fully clear) with shields are done and liked. Armor stands (wood on stone; cord, steel or copper fittings), faint slot icons and `inventory_plus_armor` are done and liked (`.tools/armor/stand_v1/gen.py wire`).
- Scope: other mods covered are `moreores` (silver, mithril and the copper rail, listed under "moreores" below), the brass block, `3d_armor`, and `unified_inventory` with `unified_inventory_plus` (listed below). Further mod support goes in separate texture packs. Planned: one combined pack for `basic_materials`, `moreblocks` and `moretrees` (the last from the existing `hearthland_more_trees`), and `technic`.
- Metal block colours: steel is neutral grey (`.tools/metal_blocks/v4/`). Cool blue (option A in `.tools/metal_blocks/v3/colour_options.png`) is kept for silver; slightly warm (C) is a candidate for tin.
- Every finished texture also exists under its original name as a 32x32 fallback, for nodes and mods not in override.txt (`.tools/fallbacks/v1/gen.py wire`; rerun it after changing a base texture, and add new world-aligned textures to it).
- `default:dirt_with_grass_footsteps` uses the fallbacks with `default_footprint.png` on top.
- World-aligned art is 8x8 nodes (256x256, 32px per node).

Done: 443 of 447 (the other 4 left original on purpose)

## Full blocks (world-align candidates) (123/123)

### bones

- [x] bones_bottom.png
- [x] bones_front.png
- [x] bones_rear.png
- [x] bones_side.png
- [x] bones_top.png

### default

- [x] default_acacia_tree.png
- [x] default_acacia_tree_top.png
- [x] default_acacia_wood.png
- [x] default_aspen_tree.png
- [x] default_aspen_tree_top.png
- [x] default_aspen_wood.png
- [x] default_bookshelf.png
- [x] default_brick.png
- [x] default_bronze_block.png
- [x] default_cactus_side.png
- [x] default_cactus_top.png
- [x] default_chest_front.png
- [x] default_chest_lock.png
- [x] default_chest_side.png
- [x] default_chest_top.png
- [x] default_clay.png
- [x] default_cloud.png
- [x] default_coal_block.png
- [x] default_cobble.png
- [x] default_coniferous_litter.png
- [x] default_coniferous_litter_side.png
- [x] default_copper_block.png
- [x] default_coral_brown.png
- [x] default_coral_orange.png
- [x] default_coral_skeleton.png
- [x] default_desert_cobble.png
- [x] default_desert_sand.png
- [x] default_desert_sandstone.png
- [x] default_desert_sandstone_block.png
- [x] default_desert_sandstone_brick.png
- [x] default_desert_stone.png
- [x] default_desert_stone_block.png
- [x] default_desert_stone_brick.png
- [x] default_diamond_block.png
- [x] default_dirt.png
- [x] default_dry_dirt.png
- [x] default_dry_grass.png
- [x] default_dry_grass_side.png
- [x] default_footprint.png
- [x] default_furnace_bottom.png
- [x] default_furnace_front.png
- [x] default_furnace_front_active.png
- [x] default_furnace_side.png
- [x] default_furnace_top.png
- [x] default_gold_block.png
- [x] default_grass.png
- [x] default_grass_side.png
- [x] default_gravel.png
- [x] default_ice.png
- [x] default_jungletree.png
- [x] default_jungletree_top.png
- [x] default_junglewood.png
- [x] default_mese_block.png
- [x] default_mineral_coal.png
- [x] default_mineral_copper.png
- [x] default_mineral_diamond.png
- [x] default_mineral_gold.png
- [x] default_mineral_iron.png
- [x] default_mineral_mese.png
- [x] default_mineral_tin.png
- [x] default_moss.png
- [x] default_moss_side.png
- [x] default_mossycobble.png
- [x] default_obsidian.png
- [x] default_obsidian_block.png
- [x] default_obsidian_brick.png
- [x] default_permafrost.png
- [x] default_pine_tree.png
- [x] default_pine_tree_top.png
- [x] default_pine_wood.png
- [x] default_rainforest_litter.png
- [x] default_rainforest_litter_side.png
- [x] default_sand.png
- [x] default_sandstone.png
- [x] default_sandstone_block.png
- [x] default_sandstone_brick.png
- [x] default_silver_sand.png
- [x] default_silver_sandstone.png
- [x] default_silver_sandstone_block.png
- [x] default_silver_sandstone_brick.png
- [x] default_snow.png
- [x] default_snow_side.png
- [x] default_steel_block.png
- [x] default_stone.png
- [x] default_stone_block.png
- [x] default_stone_brick.png
- [x] default_stones.png
- [x] default_stones_side.png
- [x] default_tin_block.png
- [x] default_tree.png
- [x] default_tree_top.png
- [x] default_wood.png

### farming

- [x] farming_desert_sand_soil.png
- [x] farming_desert_sand_soil_wet.png
- [x] farming_desert_sand_soil_wet_side.png
- [x] farming_soil.png
- [x] farming_soil_wet.png
- [x] farming_soil_wet_side.png
- [x] farming_straw.png

### tnt

- [x] tnt_bottom.png
- [x] tnt_side.png
- [x] tnt_top_burning_animated.png

### vessels

- [x] vessels_shelf.png

### wool

- [x] wool_black.png
- [x] wool_blue.png
- [x] wool_brown.png
- [x] wool_cyan.png
- [x] wool_dark_green.png
- [x] wool_dark_grey.png
- [x] wool_green.png
- [x] wool_grey.png
- [x] wool_magenta.png
- [x] wool_orange.png
- [x] wool_pink.png
- [x] wool_red.png
- [x] wool_violet.png
- [x] wool_white.png
- [x] wool_yellow.png

## Plants, flowers, crops (redraw) (74/74)

### butterflies

- [x] butterflies_butterfly_red_animated.png
- [x] butterflies_butterfly_violet_animated.png
- [x] butterflies_butterfly_white_animated.png

### default

- [x] default_acacia_bush_sapling.png
- [x] default_acacia_bush_stem.png
- [x] default_acacia_sapling.png
- [x] default_apple.png
- [x] default_aspen_sapling.png
- [x] default_blueberry_bush_sapling.png
- [x] default_bush_sapling.png
- [x] default_bush_stem.png
- [x] default_coral_cyan.png
- [x] default_coral_green.png
- [x] default_coral_pink.png
- [x] default_dry_grass_1.png
- [x] default_dry_grass_2.png
- [x] default_dry_grass_3.png
- [x] default_dry_grass_4.png
- [x] default_dry_grass_5.png
- [x] default_dry_shrub.png
- [x] default_emergent_jungle_sapling.png
- [x] default_fern_1.png
- [x] default_fern_2.png
- [x] default_fern_3.png
- [x] default_grass_1.png
- [x] default_grass_2.png
- [x] default_grass_3.png
- [x] default_grass_4.png
- [x] default_grass_5.png
- [x] default_junglegrass.png
- [x] default_junglesapling.png
- [x] default_kelp.png
- [x] default_large_cactus_seedling.png
- [x] default_marram_grass_1.png
- [x] default_marram_grass_2.png
- [x] default_marram_grass_3.png
- [x] default_papyrus.png
- [x] default_pine_bush_sapling.png
- [x] default_pine_bush_stem.png
- [x] default_pine_sapling.png
- [x] default_sapling.png

### farming

- [x] farming_cotton_1.png
- [x] farming_cotton_2.png
- [x] farming_cotton_3.png
- [x] farming_cotton_4.png
- [x] farming_cotton_5.png
- [x] farming_cotton_6.png
- [x] farming_cotton_7.png
- [x] farming_cotton_8.png
- [x] farming_cotton_wild.png
- [x] farming_wheat_1.png
- [x] farming_wheat_2.png
- [x] farming_wheat_3.png
- [x] farming_wheat_4.png
- [x] farming_wheat_5.png
- [x] farming_wheat_6.png
- [x] farming_wheat_7.png
- [x] farming_wheat_8.png

### fire

- [x] fire_basic_flame_animated.png

### fireflies

- [x] fireflies_bottle_animated.png
- [x] fireflies_firefly_animated.png

### flowers

- [x] flowers_chrysanthemum_green.png
- [x] flowers_dandelion_white.png
- [x] flowers_dandelion_yellow.png
- [x] flowers_geranium.png
- [x] flowers_mushroom_brown.png
- [x] flowers_mushroom_red.png
- [x] flowers_rose.png
- [x] flowers_tulip.png
- [x] flowers_tulip_black.png
- [x] flowers_viola.png

### vessels

- [x] vessels_drinking_glass.png
- [x] vessels_glass_bottle.png
- [x] vessels_steel_bottle.png

## Leaves (10/10)

### default

- [x] default_acacia_leaves.png
- [x] default_acacia_leaves_simple.png
- [x] default_aspen_leaves.png
- [x] default_blueberry_bush_leaves.png
- [x] default_blueberry_overlay.png
- [x] default_jungleleaves.png
- [x] default_jungleleaves_simple.png
- [x] default_leaves.png
- [x] default_leaves_simple.png
- [x] default_pine_needles.png

## Glass and liquids (14/14)

### default

- [x] default_glass.png
- [x] default_glass_detail.png
- [x] default_lava.png
- [x] default_lava_flowing_animated.png
- [x] default_lava_source_animated.png
- [x] default_meselamp.png
- [x] default_obsidian_glass.png
- [x] default_obsidian_glass_detail.png
- [x] default_river_water.png
- [x] default_river_water_flowing_animated.png
- [x] default_river_water_source_animated.png
- [x] default_water.png
- [x] default_water_flowing_animated.png
- [x] default_water_source_animated.png

## Nodeboxes (45/45)

### beds

- [x] beds_bed_foot.png
- [x] beds_bed_head.png
- [x] beds_bed_side1.png
- [x] beds_bed_side2.png
- [x] beds_bed_side_bottom.png
- [x] beds_bed_side_bottom_r.png
- [x] beds_bed_side_top.png
- [x] beds_bed_side_top_r.png
- [x] beds_bed_top1.png
- [x] beds_bed_top2.png
- [x] beds_bed_top_bottom.png
- [x] beds_bed_top_top.png
- [x] beds_bed_under.png

### default

- [x] default_fence_acacia_wood.png
- [x] default_fence_aspen_wood.png
- [x] default_fence_junglewood.png
- [x] default_fence_pine_wood.png
- [x] default_fence_rail_acacia_wood.png
- [x] default_fence_rail_aspen_wood.png
- [x] default_fence_rail_junglewood.png
- [x] default_fence_rail_pine_wood.png
- [x] default_fence_rail_wood.png
- [x] default_fence_wood.png
- [x] default_mese_post_light_side.png
- [x] default_mese_post_light_side_dark.png
- [x] default_sign_wall_steel.png
- [x] default_sign_wall_wood.png

### doors

- [x] doors_trapdoor.png
- [x] doors_trapdoor_side.png
- [x] doors_trapdoor_steel.png
- [x] doors_trapdoor_steel_side.png

### flowers

- [x] flowers_waterlily.png
- [x] flowers_waterlily_bottom.png

### stairs

- [x] stairs_glass_outer_stairside.png
- [x] stairs_glass_split.png
- [x] stairs_glass_stairside.png
- [x] stairs_obsidian_glass_outer_stairside.png
- [x] stairs_obsidian_glass_split.png
- [x] stairs_obsidian_glass_stairside.png

### xpanes

- [x] xpanes_bar.png
- [x] xpanes_bar_top.png
- [x] xpanes_edge.png
- [x] xpanes_edge_obsidian.png
- [x] xpanes_trapdoor_steel_bar.png
- [x] xpanes_trapdoor_steel_bar_side.png

## Rails, signs, torches (24/24)

### carts

- [x] carts_rail_crossing.png
- [x] carts_rail_crossing_brk.png
- [x] carts_rail_crossing_pwr.png
- [x] carts_rail_curved.png
- [x] carts_rail_curved_brk.png
- [x] carts_rail_curved_pwr.png
- [x] carts_rail_straight.png
- [x] carts_rail_straight_brk.png
- [x] carts_rail_straight_pwr.png
- [x] carts_rail_t_junction.png
- [x] carts_rail_t_junction_brk.png
- [x] carts_rail_t_junction_pwr.png

### default

- [x] default_ladder_steel.png
- [x] default_ladder_wood.png

### farming

- [x] farming_cotton_seed.png
- [x] farming_wheat_seed.png

### tnt

- [x] tnt_gunpowder_burning_crossing_animated.png
- [x] tnt_gunpowder_burning_curved_animated.png
- [x] tnt_gunpowder_burning_straight_animated.png
- [x] tnt_gunpowder_burning_t_junction_animated.png
- [x] tnt_gunpowder_crossing.png
- [x] tnt_gunpowder_curved.png
- [x] tnt_gunpowder_straight.png
- [x] tnt_gunpowder_t_junction.png

## Mesh and other node models (7/7)

### default

- [x] default_chest_inside.png
- [x] default_torch_on_floor_animated.png

### doors

- [x] doors_door_glass.png
- [x] doors_door_obsidian_glass.png
- [x] doors_door_steel.png
- [x] doors_door_wood.png

### xpanes

- [x] xpanes_door_steel_bar.png

## Items, entities, GUI and overlays (146/150, the other 4 left original on purpose)

### beds

- [x] beds_bed.png
- [x] beds_bed_fancy.png

### binoculars

- [x] binoculars_binoculars.png

### boats

- [x] boats_inventory.png
- [x] boats_wield.png

### bucket

- [x] bucket.png
- [x] bucket_lava.png
- [x] bucket_river_water.png
- [x] bucket_water.png

### butterflies

- [x] butterflies_butterfly_red.png
- [x] butterflies_butterfly_violet.png
- [x] butterflies_butterfly_white.png

### carts

- [x] carts_cart.png
- [x] carts_cart_front.png
- [x] carts_cart_side.png
- [x] carts_cart_top.png

### creative

- [x] creative_clear_icon.png
- [x] creative_next_icon.png
- [x] creative_prev_icon.png
- [x] creative_search_icon.png
- [x] creative_trash_icon.png

### default

- [x] bubble.png
- [x] crack_anylength.png
- [x] default_blueberries.png
- [x] default_book.png
- [x] default_book_written.png
- [x] default_bookshelf_slot.png
- [x] default_bronze_ingot.png
- [x] default_clay_brick.png
- [x] default_clay_lump.png
- [x] default_coal_lump.png
- [x] default_copper_ingot.png
- [x] default_copper_lump.png
- [x] default_diamond.png
- [x] default_fence_overlay.png
- [x] default_fence_rail_overlay.png
- [x] default_flint.png
- [x] default_furnace_fire_bg.png
- [x] default_furnace_fire_fg.png
- [x] default_gold_ingot.png
- [x] default_gold_lump.png
- [-] default_invisible_node_overlay.png
- [x] default_iron_lump.png
- [x] default_item_smoke.png
- [x] default_mese_crystal.png
- [x] default_mese_crystal_fragment.png
- [x] default_obsidian_shard.png
- [x] default_paper.png
- [x] default_sign_steel.png
- [x] default_sign_wood.png
- [x] default_snowball.png
- [x] default_steel_ingot.png
- [x] default_stick.png
- [x] default_tin_ingot.png
- [x] default_tin_lump.png
- [x] default_tool_bronzeaxe.png
- [x] default_tool_bronzepick.png
- [x] default_tool_bronzeshovel.png
- [x] default_tool_bronzesword.png
- [x] default_tool_diamondaxe.png
- [x] default_tool_diamondpick.png
- [x] default_tool_diamondshovel.png
- [x] default_tool_diamondsword.png
- [x] default_tool_meseaxe.png
- [x] default_tool_mesepick.png
- [x] default_tool_meseshovel.png
- [x] default_tool_mesesword.png
- [x] default_tool_steelaxe.png
- [x] default_tool_steelpick.png
- [x] default_tool_steelshovel.png
- [x] default_tool_steelsword.png
- [x] default_tool_stoneaxe.png
- [x] default_tool_stonepick.png
- [x] default_tool_stoneshovel.png
- [x] default_tool_stonesword.png
- [x] default_tool_woodaxe.png
- [x] default_tool_woodpick.png
- [x] default_tool_woodshovel.png
- [x] default_tool_woodsword.png
- [-] default_torch_animated.png
- [-] default_torch_on_ceiling_animated.png
- [x] default_torch_on_floor.png
- [x] gui_formbg.png
- [x] gui_furnace_arrow_bg.png
- [x] gui_furnace_arrow_fg.png
- [x] gui_hb_bg.png
- [x] gui_hotbar.png
- [x] gui_hotbar_selected.png
- [x] heart.png
- [x] wieldhand.png

### doors

- [-] doors_hidden_segment.png
- [x] doors_item_glass.png
- [x] doors_item_obsidian_glass.png
- [x] doors_item_steel.png
- [x] doors_item_wood.png

### dye

- [x] dye_black.png
- [x] dye_blue.png
- [x] dye_brown.png
- [x] dye_cyan.png
- [x] dye_dark_green.png
- [x] dye_dark_grey.png
- [x] dye_green.png
- [x] dye_grey.png
- [x] dye_magenta.png
- [x] dye_orange.png
- [x] dye_pink.png
- [x] dye_red.png
- [x] dye_violet.png
- [x] dye_white.png
- [x] dye_yellow.png

### farming

- [x] farming_bread.png
- [x] farming_cotton.png
- [x] farming_flour.png
- [x] farming_string.png
- [x] farming_tool_bronzehoe.png
- [x] farming_tool_diamondhoe.png
- [x] farming_tool_mesehoe.png
- [x] farming_tool_steelhoe.png
- [x] farming_tool_stonehoe.png
- [x] farming_tool_woodhoe.png
- [x] farming_wheat.png

### fire

- [x] fire_basic_flame.png
- [x] fire_flint_steel.png

### fireflies

- [x] fireflies_bottle.png
- [x] fireflies_bugnet.png
- [x] fireflies_firefly.png

### keys

- [x] keys_key.png
- [x] keys_key_skeleton.png

### map

- [x] map_mapping_kit.png

### mtg_craftguide

- [x] craftguide_clear_icon.png
- [x] craftguide_furnace.png
- [x] craftguide_next_icon.png
- [x] craftguide_prev_icon.png
- [x] craftguide_search_icon.png
- [x] craftguide_shapeless.png

### player_api

- [x] player.png
- [x] player_back.png

### screwdriver

- [x] screwdriver.png

### sfinv

- [x] sfinv_crafting_arrow.png

### tnt

- [x] tnt_blast.png
- [x] tnt_boom.png
- [x] tnt_gunpowder_inventory.png
- [x] tnt_smoke.png
- [x] tnt_tnt_stick.png
- [x] tnt_top.png
- [x] tnt_top_burning.png

### vessels

- [x] vessels_drinking_glass_inv.png
- [x] vessels_glass_fragments.png
- [x] vessels_shelf_slot.png

### xpanes

- [x] xpanes_item_steel_bar.png

## moreores (18/18, not in the total)

Blocks and ores are already done (see Notes). Make the lumps, ingots and tools together with the default ones, so they share shapes.

- [x] moreores_copper_rail.png
- [x] moreores_copper_rail_curved.png
- [x] moreores_copper_rail_t_junction.png
- [x] moreores_copper_rail_crossing.png
- [x] moreores_silver_lump.png
- [x] moreores_silver_ingot.png
- [x] moreores_mithril_lump.png
- [x] moreores_mithril_ingot.png
- [x] moreores_tool_silverpick.png
- [x] moreores_tool_silvershovel.png
- [x] moreores_tool_silveraxe.png
- [x] moreores_tool_silversword.png
- [x] moreores_tool_silverhoe.png
- [x] moreores_tool_mithrilpick.png
- [x] moreores_tool_mithrilshovel.png
- [x] moreores_tool_mithrilaxe.png
- [x] moreores_tool_mithrilsword.png
- [x] moreores_tool_mithrilhoe.png

## unified_inventory and unified_inventory_plus (62/62, not in the total)

Icons 32x32 like our other menu icons. The craft patterns are 16x16, since they are only drawn about 20 px wide. `ui_crafting_long_arrow.png`, `pattern_*` belong to `unified_inventory_plus`, the rest to `unified_inventory`.

Skipped: `ui_group.png`, `ui_home_icon.png` and `pattern_rotate2.png` (unused), `ui_blank_image.png` (blank placeholder).

### Panels and slots

- [x] ui_formbg_9_sliced.png
- [x] ui_smallbg_9_sliced.png
- [x] ui_single_slot.png
- [x] ui_single_slot_bright.png

### Adapt from our existing art

- [x] ui_left_icon.png
- [x] ui_right_icon.png
- [x] ui_doubleleft_icon.png
- [x] ui_doubleright_icon.png
- [x] ui_skip_backward_icon.png
- [x] ui_skip_forward_icon.png
- [x] ui_search_icon.png
- [x] ui_trash_slot_icon.png
- [x] ui_crafting_arrow.png
- [x] ui_crafting_long_arrow.png
- [x] ui_craft_mapgen_ore.png
- [x] pattern_clear.png
- [x] pattern_rotate.png

### New icons

- [x] ui_craft_icon.png
- [x] ui_craftguide_icon.png
- [x] ui_craftgrid_icon.png
- [x] ui_bags_icon.png
- [x] ui_sethome_icon.png
- [x] ui_gohome_icon.png
- [x] ui_sun_icon.png
- [x] ui_moon_icon.png
- [x] ui_trash_icon.png
- [x] ui_reset_icon.png
- [x] ui_waypoints_icon.png
- [x] ui_category_all.png
- [x] ui_category_none.png
- [x] ui_no.png
- [x] ui_ok_icon.png
- [x] ui_pencil_icon.png
- [x] ui_teleport.png
- [x] bags_small.png
- [x] bags_medium.png
- [x] bags_large.png

### Waypoint page

- [x] ui_1_icon.png
- [x] ui_2_icon.png
- [x] ui_3_icon.png
- [x] ui_4_icon.png
- [x] ui_5_icon.png
- [x] ui_xyz_icon.png
- [x] ui_on_icon.png
- [x] ui_off_icon.png
- [x] ui_waypoint_set_icon.png
- [x] ui_circular_arrows_icon.png
- [x] ui_red_icon_background.png
- [x] ui_green_icon_background.png
- [x] ui_blue_icon_background.png

### Craft patterns

- [x] pattern_1.png
- [x] pattern_3.png
- [x] pattern_3b.png
- [x] pattern_4.png
- [x] pattern_5.png
- [x] pattern_6.png
- [x] pattern_6b.png
- [x] pattern_6c.png
- [x] pattern_7.png
- [x] pattern_8.png
- [x] pattern_9.png
- [x] pattern_10.png

## Later

- [x] `3d_armor` (in Hearthland itself, see Notes)
- [x] `unified_inventory` / `unified_inventory_plus` (in Hearthland itself, 62 textures listed above)
- [x] PNGs optimised on 2026-12-23: `optipng -o4 -strip all` on everything (pixel-identical), then `pngquant --quality 85-100 --speed 1 --strip 256` only on fully opaque textures over 40 KB (on overlays it changes the colours hidden under transparent pixels) and on `screenshot.png`. Rerun both after any `.tools` script has written textures again.

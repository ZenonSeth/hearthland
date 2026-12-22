# Hearthland texture checklist

Textures of minetest_game. `[x]` = reworked in this pack, `[~]` = work in progress (in the pack, not happy with it yet).

## Status

Last updated 2026-12-22.

- Done and liked: dirt, dry dirt, grass, dry grass (russet), snow, the three sands, stone, desert stone, the three sandstones (painted from scratch in Krita, `tools/sandstone/v9_krita_dressed/`, with stairs and slabs), cobble, desert cobble, mossy cobble (sides and top), and stone/desert stone/sandstone bricks and blocks (Krita dressed stone bases `tools/masonry/v1/` + runtime overlays `mtgwa_brick_overlay.png` / `mtgwa_block_overlay.png` from `tools/masonry/v3/`, with stairs and slabs).
- Trees: apple bark and cut top (`tools/trees/v3/`) and apple planks with stairs and slabs (`tools/planks/v10/`, three boards per 32px tile with nails, not world-aligned so rotation works) done. Bark: one 32px tile per node, not world-aligned so rotated logs work, sides shaded to look rounded.
- Apple wood is done and liked: bark, top, planks, fence, rail and gate (gate and fence sources in `tools/fences/v1/`).
- Pine bark and top are done (`tools/trees/pine_v2/`, top from `pine_v1`); warm pine planks and fences (`tools/planks/v7/`) done too.
- Jungle bark and top are done (`tools/trees/jungle_v8/`, run its `paint.py` then `finish.py`); jungle planks and fences (`tools/planks/v12/`) done too.
- Aspen bark A, top and three-board planks done (`tools/trees/aspen_v1/`, `tools/planks/v9/`).
- Acacia bark and top done (`tools/trees/acacia_v2/`, variant A; top rim recoloured in `acacia_top.png`); acacia planks and fences done too.
- Idea: other patterns for the full plank nodes.
- `tools/planks/v5/wire.py` writes the planks, stairs, fence and gate lines in override.txt; rerun `tools/planks/v7/gen.py` `v12/gen.py`, `v9/gen.py` and `v10/gen.py` after it to keep the pine, jungle and three-board aspen and apple textures.
- Wood and steel doors with their inventory icons are done and liked (`tools/door/v4/`, `steel_v2/`, `items_v1/`). The door model mirrors both faces, so door textures are painted flipped.
- Ores (done and liked): coal, iron (rust), copper, tin (silvery), gold from Strata overlays (`tools/ores/v1/`, recolors in `tools/ores/v2/`), mese and diamond generated (`tools/ores/v4_embedded/gen.py`); all are `mtgwa_mineral_<ore>.png` overlays on `mtgwa_stone.png` in override.txt. Own 32x32 `default_stone.png` is the fallback base for other mods' ores.
- Also done: gravel, clay, ice, permafrost (plain, moss, stones), coniferous and rainforest litter, and the metal, coal, mese and diamond blocks (`tools/metal_blocks/`, `tools/crystal_blocks/`, `tools/coal_block/`), and the mese lamp (`tools/meselamp/`).
- Not started: bones, chest, furnace, bookshelf, clay brick, obsidian (block and brick), cactus, coral, cloud, the other full blocks still unticked below (farming, wool, moretrees etc.), plants, leaves, glass and liquids, the remaining nodeboxes, rails/signs/torches, the other doors, and items/entities/GUI apart from the two door icons.

## Notes

- Other mods (not counted below): `moreores:silver_block` is done (`tools/metal_blocks/v11/`), `moreores:mithril_block` is done (`tools/metal_blocks/v12/`), silver and mithril ores are done (`tools/ores/v5/`), `basic_materials:brass_block` is done (`tools/metal_blocks/v13/`).
- Scope: other mods covered are `moretrees` (all of it), those `moreores` ones and brass. Further mod support goes in separate extension texture packs.
- Metal block colours: steel is neutral grey (`tools/metal_blocks/v4/`). Cool blue (option A in `tools/metal_blocks/v3/colour_options.png`) is kept for silver; slightly warm (C) is a candidate for tin.
- Overrides are per node: nodes sharing a done texture still show the old one until added to override.txt.
- Still on the old textures: `default:dirt_with_grass_footsteps`.
- World-aligned art is 8x8 nodes (256x256, 32px per node).

Done: 86 of 547

## Full blocks (world-align candidates) (71/163)

### bones

- [ ] bones_bottom.png
- [ ] bones_front.png
- [ ] bones_rear.png
- [ ] bones_side.png
- [ ] bones_top.png

### default

- [x] default_acacia_tree.png
- [x] default_acacia_tree_top.png
- [x] default_acacia_wood.png
- [x] default_aspen_tree.png
- [x] default_aspen_tree_top.png
- [x] default_aspen_wood.png
- [ ] default_bookshelf.png
- [ ] default_brick.png
- [x] default_bronze_block.png
- [ ] default_cactus_side.png
- [ ] default_cactus_top.png
- [ ] default_chest_front.png
- [ ] default_chest_lock.png
- [ ] default_chest_side.png
- [ ] default_chest_top.png
- [x] default_clay.png
- [ ] default_cloud.png
- [x] default_coal_block.png
- [x] default_cobble.png
- [x] default_coniferous_litter.png
- [x] default_coniferous_litter_side.png
- [x] default_copper_block.png
- [ ] default_coral_brown.png
- [ ] default_coral_orange.png
- [ ] default_coral_skeleton.png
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
- [ ] default_footprint.png
- [ ] default_furnace_bottom.png
- [ ] default_furnace_front.png
- [ ] default_furnace_front_active.png
- [ ] default_furnace_side.png
- [ ] default_furnace_top.png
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
- [ ] default_obsidian.png
- [ ] default_obsidian_block.png
- [ ] default_obsidian_brick.png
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

- [ ] farming_desert_sand_soil.png
- [ ] farming_desert_sand_soil_wet.png
- [ ] farming_desert_sand_soil_wet_side.png
- [ ] farming_soil.png
- [ ] farming_soil_wet.png
- [ ] farming_soil_wet_side.png
- [ ] farming_straw.png

### moretrees

- [ ] moretrees_apple_tree_trunk.png
- [ ] moretrees_apple_tree_trunk_top.png
- [ ] moretrees_apple_tree_wood.png
- [ ] moretrees_beech_trunk.png
- [ ] moretrees_beech_trunk_top.png
- [ ] moretrees_beech_wood.png
- [ ] moretrees_birch_trunk.png
- [ ] moretrees_birch_trunk_top.png
- [ ] moretrees_birch_wood.png
- [ ] moretrees_cedar_trunk.png
- [ ] moretrees_cedar_trunk_top.png
- [ ] moretrees_cedar_wood.png
- [ ] moretrees_date_palm_trunk.png
- [ ] moretrees_date_palm_trunk_top.png
- [ ] moretrees_date_palm_wood.png
- [ ] moretrees_fir_trunk.png
- [ ] moretrees_fir_trunk_top.png
- [ ] moretrees_fir_wood.png
- [ ] moretrees_oak_trunk.png
- [ ] moretrees_oak_trunk_top.png
- [ ] moretrees_oak_wood.png
- [ ] moretrees_palm_trunk.png
- [ ] moretrees_palm_trunk_top.png
- [ ] moretrees_palm_wood.png
- [ ] moretrees_poplar_trunk.png
- [ ] moretrees_poplar_trunk_top.png
- [ ] moretrees_poplar_wood.png
- [ ] moretrees_rubber_tree_trunk.png
- [ ] moretrees_rubber_tree_trunk_empty.png
- [ ] moretrees_rubber_tree_trunk_top.png
- [ ] moretrees_rubber_tree_wood.png
- [ ] moretrees_sequoia_trunk.png
- [ ] moretrees_sequoia_trunk_top.png
- [ ] moretrees_sequoia_wood.png
- [ ] moretrees_spruce_trunk.png
- [ ] moretrees_spruce_trunk_top.png
- [ ] moretrees_spruce_wood.png
- [ ] moretrees_willow_trunk.png
- [ ] moretrees_willow_trunk_top.png
- [ ] moretrees_willow_wood.png

### tnt

- [ ] tnt_bottom.png
- [ ] tnt_side.png
- [ ] tnt_top_burning_animated.png

### vessels

- [ ] vessels_shelf.png

### wool

- [ ] wool_black.png
- [ ] wool_blue.png
- [ ] wool_brown.png
- [ ] wool_cyan.png
- [ ] wool_dark_green.png
- [ ] wool_dark_grey.png
- [ ] wool_green.png
- [ ] wool_grey.png
- [ ] wool_magenta.png
- [ ] wool_orange.png
- [ ] wool_pink.png
- [ ] wool_red.png
- [ ] wool_violet.png
- [ ] wool_white.png
- [ ] wool_yellow.png

## Plants, flowers, crops (redraw) (0/105)

### butterflies

- [ ] butterflies_butterfly_red_animated.png
- [ ] butterflies_butterfly_violet_animated.png
- [ ] butterflies_butterfly_white_animated.png

### default

- [ ] default_acacia_bush_sapling.png
- [ ] default_acacia_bush_stem.png
- [ ] default_acacia_sapling.png
- [ ] default_apple.png
- [ ] default_aspen_sapling.png
- [ ] default_blueberry_bush_sapling.png
- [ ] default_bush_sapling.png
- [ ] default_bush_stem.png
- [ ] default_coral_cyan.png
- [ ] default_coral_green.png
- [ ] default_coral_pink.png
- [ ] default_dry_grass_1.png
- [ ] default_dry_grass_2.png
- [ ] default_dry_grass_3.png
- [ ] default_dry_grass_4.png
- [ ] default_dry_grass_5.png
- [ ] default_dry_shrub.png
- [ ] default_emergent_jungle_sapling.png
- [ ] default_fern_1.png
- [ ] default_fern_2.png
- [ ] default_fern_3.png
- [ ] default_grass_1.png
- [ ] default_grass_2.png
- [ ] default_grass_3.png
- [ ] default_grass_4.png
- [ ] default_grass_5.png
- [ ] default_junglegrass.png
- [ ] default_junglesapling.png
- [ ] default_kelp.png
- [ ] default_large_cactus_seedling.png
- [ ] default_marram_grass_1.png
- [ ] default_marram_grass_2.png
- [ ] default_marram_grass_3.png
- [ ] default_papyrus.png
- [ ] default_pine_bush_sapling.png
- [ ] default_pine_bush_stem.png
- [ ] default_pine_sapling.png
- [ ] default_sapling.png

### farming

- [ ] farming_cotton_1.png
- [ ] farming_cotton_2.png
- [ ] farming_cotton_3.png
- [ ] farming_cotton_4.png
- [ ] farming_cotton_5.png
- [ ] farming_cotton_6.png
- [ ] farming_cotton_7.png
- [ ] farming_cotton_8.png
- [ ] farming_cotton_wild.png
- [ ] farming_wheat_1.png
- [ ] farming_wheat_2.png
- [ ] farming_wheat_3.png
- [ ] farming_wheat_4.png
- [ ] farming_wheat_5.png
- [ ] farming_wheat_6.png
- [ ] farming_wheat_7.png
- [ ] farming_wheat_8.png

### fire

- [ ] fire_basic_flame_animated.png

### fireflies

- [ ] fireflies_bottle_animated.png
- [ ] fireflies_firefly_animated.png

### flowers

- [ ] flowers_chrysanthemum_green.png
- [ ] flowers_dandelion_white.png
- [ ] flowers_dandelion_yellow.png
- [ ] flowers_geranium.png
- [ ] flowers_mushroom_brown.png
- [ ] flowers_mushroom_red.png
- [ ] flowers_rose.png
- [ ] flowers_tulip.png
- [ ] flowers_tulip_black.png
- [ ] flowers_viola.png

### moretrees

- [ ] moretrees_acorn.png
- [ ] moretrees_apple_tree_sapling.png
- [ ] moretrees_beech_sapling.png
- [ ] moretrees_birch_sapling.png
- [ ] moretrees_cedar_cone.png
- [ ] moretrees_cedar_sapling.png
- [ ] moretrees_coconut.png
- [ ] moretrees_coconut_0.png
- [ ] moretrees_coconut_1.png
- [ ] moretrees_coconut_2.png
- [ ] moretrees_date_palm_sapling.png
- [ ] moretrees_dates.png
- [ ] moretrees_dates_f0.png
- [ ] moretrees_dates_f1.png
- [ ] moretrees_dates_f2.png
- [ ] moretrees_dates_f3.png
- [ ] moretrees_dates_f4.png
- [ ] moretrees_dates_fn.png
- [ ] moretrees_dates_m0.png
- [ ] moretrees_dates_n.png
- [ ] moretrees_fir_cone.png
- [ ] moretrees_fir_sapling.png
- [ ] moretrees_oak_sapling.png
- [ ] moretrees_palm_sapling.png
- [ ] moretrees_poplar_sapling.png
- [ ] moretrees_poplar_small_sapling.png
- [ ] moretrees_rubber_tree_sapling.png
- [ ] moretrees_sequoia_sapling.png
- [ ] moretrees_spruce_cone.png
- [ ] moretrees_spruce_sapling.png
- [ ] moretrees_willow_sapling.png

### vessels

- [ ] vessels_drinking_glass.png
- [ ] vessels_glass_bottle.png
- [ ] vessels_steel_bottle.png

## Leaves (0/26)

### default

- [ ] default_acacia_leaves.png
- [ ] default_acacia_leaves_simple.png
- [ ] default_aspen_leaves.png
- [ ] default_blueberry_bush_leaves.png
- [ ] default_blueberry_overlay.png
- [ ] default_jungleleaves.png
- [ ] default_jungleleaves_simple.png
- [ ] default_leaves.png
- [ ] default_leaves_simple.png
- [ ] default_pine_needles.png

### moretrees

- [ ] moretrees_apple_tree_leaves.png
- [ ] moretrees_beech_leaves.png
- [ ] moretrees_birch_leaves.png
- [ ] moretrees_cedar_leaves.png
- [ ] moretrees_date_palm_leaves.png
- [ ] moretrees_fir_leaves.png
- [ ] moretrees_fir_leaves_bright.png
- [ ] moretrees_jungletree_leaves_red.png
- [ ] moretrees_jungletree_leaves_yellow.png
- [ ] moretrees_oak_leaves.png
- [ ] moretrees_palm_leaves.png
- [ ] moretrees_poplar_leaves.png
- [ ] moretrees_rubber_tree_leaves.png
- [ ] moretrees_sequoia_leaves.png
- [ ] moretrees_spruce_leaves.png
- [ ] moretrees_willow_leaves.png

## Glass and liquids (1/14)

### default

- [ ] default_glass.png
- [ ] default_glass_detail.png
- [ ] default_lava.png
- [ ] default_lava_flowing_animated.png
- [ ] default_lava_source_animated.png
- [x] default_meselamp.png
- [ ] default_obsidian_glass.png
- [ ] default_obsidian_glass_detail.png
- [ ] default_river_water.png
- [ ] default_river_water_flowing_animated.png
- [ ] default_river_water_source_animated.png
- [ ] default_water.png
- [ ] default_water_flowing_animated.png
- [ ] default_water_source_animated.png

## Nodeboxes (10/45)

### beds

- [ ] beds_bed_foot.png
- [ ] beds_bed_head.png
- [ ] beds_bed_side1.png
- [ ] beds_bed_side2.png
- [ ] beds_bed_side_bottom.png
- [ ] beds_bed_side_bottom_r.png
- [ ] beds_bed_side_top.png
- [ ] beds_bed_side_top_r.png
- [ ] beds_bed_top1.png
- [ ] beds_bed_top2.png
- [ ] beds_bed_top_bottom.png
- [ ] beds_bed_top_top.png
- [ ] beds_bed_under.png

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
- [ ] default_mese_post_light_side.png
- [ ] default_mese_post_light_side_dark.png
- [ ] default_sign_wall_steel.png
- [ ] default_sign_wall_wood.png

### doors

- [ ] doors_trapdoor.png
- [ ] doors_trapdoor_side.png
- [ ] doors_trapdoor_steel.png
- [ ] doors_trapdoor_steel_side.png

### flowers

- [ ] flowers_waterlily.png
- [ ] flowers_waterlily_bottom.png

### stairs

- [ ] stairs_glass_outer_stairside.png
- [ ] stairs_glass_split.png
- [ ] stairs_glass_stairside.png
- [ ] stairs_obsidian_glass_outer_stairside.png
- [ ] stairs_obsidian_glass_split.png
- [ ] stairs_obsidian_glass_stairside.png

### xpanes

- [ ] xpanes_bar.png
- [ ] xpanes_bar_top.png
- [ ] xpanes_edge.png
- [ ] xpanes_edge_obsidian.png
- [ ] xpanes_trapdoor_steel_bar.png
- [ ] xpanes_trapdoor_steel_bar_side.png

## Rails, signs, torches (0/24)

### carts

- [ ] carts_rail_crossing.png
- [ ] carts_rail_crossing_brk.png
- [ ] carts_rail_crossing_pwr.png
- [ ] carts_rail_curved.png
- [ ] carts_rail_curved_brk.png
- [ ] carts_rail_curved_pwr.png
- [ ] carts_rail_straight.png
- [ ] carts_rail_straight_brk.png
- [ ] carts_rail_straight_pwr.png
- [ ] carts_rail_t_junction.png
- [ ] carts_rail_t_junction_brk.png
- [ ] carts_rail_t_junction_pwr.png

### default

- [ ] default_ladder_steel.png
- [ ] default_ladder_wood.png

### farming

- [ ] farming_cotton_seed.png
- [ ] farming_wheat_seed.png

### tnt

- [ ] tnt_gunpowder_burning_crossing_animated.png
- [ ] tnt_gunpowder_burning_curved_animated.png
- [ ] tnt_gunpowder_burning_straight_animated.png
- [ ] tnt_gunpowder_burning_t_junction_animated.png
- [ ] tnt_gunpowder_crossing.png
- [ ] tnt_gunpowder_curved.png
- [ ] tnt_gunpowder_straight.png
- [ ] tnt_gunpowder_t_junction.png

## Mesh and other node models (2/7)

### default

- [ ] default_chest_inside.png
- [ ] default_torch_on_floor_animated.png

### doors

- [ ] doors_door_glass.png
- [ ] doors_door_obsidian_glass.png
- [x] doors_door_steel.png
- [x] doors_door_wood.png

### xpanes

- [ ] xpanes_door_steel_bar.png

## Items, entities, GUI and overlays (2/163)

### beds

- [ ] beds_bed.png
- [ ] beds_bed_fancy.png

### binoculars

- [ ] binoculars_binoculars.png

### boats

- [ ] boats_inventory.png
- [ ] boats_wield.png

### bucket

- [ ] bucket.png
- [ ] bucket_lava.png
- [ ] bucket_river_water.png
- [ ] bucket_water.png

### butterflies

- [ ] butterflies_butterfly_red.png
- [ ] butterflies_butterfly_violet.png
- [ ] butterflies_butterfly_white.png

### carts

- [ ] carts_cart.png
- [ ] carts_cart_front.png
- [ ] carts_cart_side.png
- [ ] carts_cart_top.png

### creative

- [ ] creative_clear_icon.png
- [ ] creative_next_icon.png
- [ ] creative_prev_icon.png
- [ ] creative_search_icon.png
- [ ] creative_trash_icon.png

### default

- [ ] bubble.png
- [ ] crack_anylength.png
- [ ] default_blueberries.png
- [ ] default_book.png
- [ ] default_book_written.png
- [ ] default_bookshelf_slot.png
- [ ] default_bronze_ingot.png
- [ ] default_clay_brick.png
- [ ] default_clay_lump.png
- [ ] default_coal_lump.png
- [ ] default_copper_ingot.png
- [ ] default_copper_lump.png
- [ ] default_diamond.png
- [ ] default_fence_overlay.png
- [ ] default_fence_rail_overlay.png
- [ ] default_flint.png
- [ ] default_furnace_fire_bg.png
- [ ] default_furnace_fire_fg.png
- [ ] default_gold_ingot.png
- [ ] default_gold_lump.png
- [ ] default_invisible_node_overlay.png
- [ ] default_iron_lump.png
- [ ] default_item_smoke.png
- [ ] default_mese_crystal.png
- [ ] default_mese_crystal_fragment.png
- [ ] default_obsidian_shard.png
- [ ] default_paper.png
- [ ] default_sign_steel.png
- [ ] default_sign_wood.png
- [ ] default_snowball.png
- [ ] default_steel_ingot.png
- [ ] default_stick.png
- [ ] default_tin_ingot.png
- [ ] default_tin_lump.png
- [ ] default_tool_bronzeaxe.png
- [ ] default_tool_bronzepick.png
- [ ] default_tool_bronzeshovel.png
- [ ] default_tool_bronzesword.png
- [ ] default_tool_diamondaxe.png
- [ ] default_tool_diamondpick.png
- [ ] default_tool_diamondshovel.png
- [ ] default_tool_diamondsword.png
- [ ] default_tool_meseaxe.png
- [ ] default_tool_mesepick.png
- [ ] default_tool_meseshovel.png
- [ ] default_tool_mesesword.png
- [ ] default_tool_steelaxe.png
- [ ] default_tool_steelpick.png
- [ ] default_tool_steelshovel.png
- [ ] default_tool_steelsword.png
- [ ] default_tool_stoneaxe.png
- [ ] default_tool_stonepick.png
- [ ] default_tool_stoneshovel.png
- [ ] default_tool_stonesword.png
- [ ] default_tool_woodaxe.png
- [ ] default_tool_woodpick.png
- [ ] default_tool_woodshovel.png
- [ ] default_tool_woodsword.png
- [ ] default_torch_animated.png
- [ ] default_torch_on_ceiling_animated.png
- [ ] default_torch_on_floor.png
- [ ] gui_formbg.png
- [ ] gui_furnace_arrow_bg.png
- [ ] gui_furnace_arrow_fg.png
- [ ] gui_hb_bg.png
- [ ] gui_hotbar.png
- [ ] gui_hotbar_selected.png
- [ ] heart.png
- [ ] wieldhand.png

### doors

- [ ] doors_hidden_segment.png
- [ ] doors_item_glass.png
- [ ] doors_item_obsidian_glass.png
- [x] doors_item_steel.png
- [x] doors_item_wood.png

### dye

- [ ] dye_black.png
- [ ] dye_blue.png
- [ ] dye_brown.png
- [ ] dye_cyan.png
- [ ] dye_dark_green.png
- [ ] dye_dark_grey.png
- [ ] dye_green.png
- [ ] dye_grey.png
- [ ] dye_magenta.png
- [ ] dye_orange.png
- [ ] dye_pink.png
- [ ] dye_red.png
- [ ] dye_violet.png
- [ ] dye_white.png
- [ ] dye_yellow.png

### farming

- [ ] farming_bread.png
- [ ] farming_cotton.png
- [ ] farming_flour.png
- [ ] farming_string.png
- [ ] farming_tool_bronzehoe.png
- [ ] farming_tool_diamondhoe.png
- [ ] farming_tool_mesehoe.png
- [ ] farming_tool_steelhoe.png
- [ ] farming_tool_stonehoe.png
- [ ] farming_tool_woodhoe.png
- [ ] farming_wheat.png

### fire

- [ ] fire_basic_flame.png
- [ ] fire_flint_steel.png

### fireflies

- [ ] fireflies_bottle.png
- [ ] fireflies_bugnet.png
- [ ] fireflies_firefly.png

### keys

- [ ] keys_key.png
- [ ] keys_key_skeleton.png

### map

- [ ] map_mapping_kit.png

### moretrees

- [ ] moretrees_acorn_muffin.png
- [ ] moretrees_acorn_muffin_batter.png
- [ ] moretrees_cedar_nuts.png
- [ ] moretrees_coconut_milk.png
- [ ] moretrees_coconut_milk_inv.png
- [ ] moretrees_date.png
- [ ] moretrees_date_nut_bar.png
- [ ] moretrees_date_nut_batter.png
- [ ] moretrees_date_nut_cake.png
- [ ] moretrees_date_nut_snack.png
- [ ] moretrees_fir_nuts.png
- [ ] moretrees_raw_coconut.png
- [ ] moretrees_spruce_nuts.png

### mtg_craftguide

- [ ] craftguide_clear_icon.png
- [ ] craftguide_furnace.png
- [ ] craftguide_next_icon.png
- [ ] craftguide_prev_icon.png
- [ ] craftguide_search_icon.png
- [ ] craftguide_shapeless.png

### player_api

- [ ] player.png
- [ ] player_back.png

### screwdriver

- [ ] screwdriver.png

### sfinv

- [ ] sfinv_crafting_arrow.png

### tnt

- [ ] tnt_blast.png
- [ ] tnt_boom.png
- [ ] tnt_gunpowder_inventory.png
- [ ] tnt_smoke.png
- [ ] tnt_tnt_stick.png
- [ ] tnt_top.png
- [ ] tnt_top_burning.png

### vessels

- [ ] vessels_drinking_glass_inv.png
- [ ] vessels_glass_fragments.png
- [ ] vessels_shelf_slot.png

### xpanes

- [ ] xpanes_item_steel_bar.png

## Later

- [ ] Popular modpacks (not picked yet)

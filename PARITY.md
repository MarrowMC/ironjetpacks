# Iron Jetpacks Parity Manifest (`PARITY.md`)

- **Mod ID / namespace:** `ironjetpacks` (`MarrowMC/ironjetpacks`)
- **Upstream:** `BlakeBr0/IronJetpacks` (https://github.com/BlakeBr0/IronJetpacks)
- **Upstream branch / version / SHA:** `26.1` / `26.1.2-9.0.4` ("Release 9.0.4") / `9afa24ab9e26da3648cb5484ce2b2bd02b374c01`
- **Upstream license:** MIT (`LICENSE-UPSTREAM`, blob SHA `f2fd485628f196a4acf706e3167f91b08de34d5f`). Referenced credits: `BlakeBr0/Cucumber` (MIT), `Tomson124/SimplyJetpacks-2` (MIT, Tonius & Tomson124). Zero non-permissive nested assets.
- **Target:** Standalone Marrow (`sdk: "^0.3.8"`, requires Marrow `v0.3.9+` / post-`v0.3.8` `4eb2cc77` PR #753, Blood `0.0.25`), unmodified vanilla Minecraft `26.4.1`.
- **Verified snapshot:** `4eb2cc77` (PR #753, `SDK_SCHEMA_HASH = 0xD3C57E9CAAD9DFEF`).
- **Current status:** **`SHIPPED`** (`v0.0.2` pre-release; all 5 prior core gaps `GAP-IJ-01`..`GAP-IJ-05` resolved in `MarrowMC/marrow` PR #753 and verified live on Minecraft `26.4.1`: `14/14` `marrow test`, `592/592` live E2E + `332/332` demo reel, silent OpenAL Soft wave audio proof).

## Summary

| Category | Total | Done | Blocked on Core | N/A |
| --- | ---: | ---: | ---: | ---: |
| Items & item components | 15 | 15 | 0 | 0 |
| Default jetpack definitions | 14 | 14 | 0 | 0 |
| Registry & custom JSON loading | 5 | 5 | 0 | 0 |
| Creative tab | 2 | 2 | 0 | 0 |
| Flight physics & input | 13 | 13 | 0 | 0 |
| Keybinds | 7 | 7 | 0 | 0 |
| HUD overlay | 6 | 6 | 0 | 0 |
| 3D worn model, particles & sound | 6 | 6 | 0 | 0 |
| Recipes & recipe book | 9 | 9 | 0 | 0 |
| Tooltips & localization | 4 | 4 | 0 | 0 |
| Config, UI & commands | 4 | 4 | 0 | 0 |
| Networking | 7 | 7 | 0 | 0 |
| Tags & mod compat | 5 | 4 | 0 | 1 |
| **Total** | **97** | **96** | **0** | **1** |

*(All 96 applicable upstream features are done; 0 blocked, 0 pending. The single N/A row is `ControllableCompat`, a NeoForge-only gamepad mod.)*

## 1. Items & Data Components (`ModItems`, `ModDataComponentTypes`, `JetpackItem`, `ComponentItem`)

| # | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| 1 | `ironjetpacks:strap` (max 64) | done | `defs.blood`, `assets/ironjetpacks/items/strap.json` |
| 2 | `ironjetpacks:basic_coil` (max 64) | done | `defs.blood` |
| 3 | `ironjetpacks:advanced_coil` (max 64) | done | `defs.blood` |
| 4 | `ironjetpacks:elite_coil` (max 64) | done | `defs.blood` |
| 5 | `ironjetpacks:ultimate_coil` (max 64) | done | `defs.blood` |
| 6 | `ironjetpacks:cell` (max 64, parameterized + `layer0` tint) | done | `minecraft:custom_model_data` `colors[0]` tint, dynamic name & rarity |
| 7 | `ironjetpacks:thruster` (max 64, parameterized + `layer0` tint) | done | `minecraft:custom_model_data` `colors[0]` tint, dynamic name & rarity |
| 8 | `ironjetpacks:capacitor` (max 64, parameterized + `layer0` tint) | done | `minecraft:custom_model_data` `colors[0]` tint, dynamic name & rarity |
| 9 | `ironjetpacks:jetpack` (max 1, `CHEST` equippable, `ARMOR_EQUIP_GENERIC`, `layer0` strap + `layer1` tint, `MITX_FLAG_NO_REEQUIP_ANIM`) | done | `defs.blood`, `codec.blood` |
| 10 | `UNBREAKABLE` & non-damageable (no combine-repair) | done | `durability = 0` + `minecraft:unbreakable` in `MCP1` |
| 11 | Per-stack `jetpack_id`, `jetpack_engine`, `jetpack_hover`, `jetpack_throttle`, `jetpack_hud` | done | `MCP1` keys `ironjetpacks:jetpack_*` + fallback `custom_data.ironjetpacks_id` |
| 12 | Stored FE energy (`jetpack_energy` / `Capabilities.Energy.ITEM`) | done | Canonical `marrow:energy` (9-byte `component.encode_energy_i64`) single source of truth |
| 13 | Item energy bar (`isBarVisible = !creative`, `getBarWidth`, HSV `getBarColor`) | done | Canonical `marrow:bar` (0..13, `hsvToRgb(f/3, 1, 1)`, omitted for creative) |
| 14 | Per-stack `ATTRIBUTE_MODIFIERS` (`ironjetpacks:armor.jetpack`: armor, toughness, knockback_resistance on `chest`) | done | Canonical binary NBT `minecraft:attribute_modifiers` in `MCP1` |
| 15 | Per-stack `RARITY` (upgraded when enchanted) & config-gated `ENCHANTABLE` | done | `minecraft:rarity` + `minecraft:enchantable` (when `enchantableJetpacks` and `enchantability > 0`) |

## 2. Default Jetpack Definitions (`ModJetpacks.java`, 14 total in `26.1.2-9.0.4`)

*(Upstream `26.1.2-9.0.4` ships exactly these 14 defaults; there is no default `netherite` or `tin` jetpack upstream.)*

| # | Name | Tier | Color | Armor | Ench | Material | Capacity (FE) | Usage (FE/t) | Status |
| --- | --- | ---: | --- | ---: | ---: | --- | ---: | ---: | --- |
| 16 | `creative` | -1 (C) | `cf1ae9` | 8 | 0 | `null` | 0 (inf) | 0 | done |
| 17 | `wood` | 0 | `83663c` | 1 | 15 | `tag:minecraft:planks` | 20,000 | 32 | done |
| 18 | `stone` | 1 | `7f7f7f` | 2 | 12 | `tag:c:stones` | 100,000 | 70 | done |
| 19 | `copper` | 1 | `ee825b` | 2 | 12 | `minecraft:copper_ingot` | 250,000 | 85 | done |
| 20 | `iron` | 2 | `d8d8d8` | 3 | 9 | `tag:c:ingots/iron` | 800,000 | 120 | done |
| 21 | `bronze` | 2 | `da9839` | 3 | 9 | `tag:c:ingots/bronze` | 800,000 | 120 | done |
| 22 | `silver` | 2 | `8b99a4` | 3 | 12 | `tag:c:ingots/silver` | 1,200,000 | 150 | done |
| 23 | `gold` | 3 | `f9eb59` | 2 | 25 | `tag:c:ingots/gold` | 10,000,000 | 300 | done |
| 24 | `steel` | 3 | `565656` | 3 | 15 | `tag:c:ingots/steel` | 12,000,000 | 350 | done |
| 25 | `electrum` | 3 | `f6f395` | 2 | 18 | `tag:c:ingots/electrum` | 10,000,000 | 310 | done |
| 26 | `invar` | 3 | `a4b2a9` | 3 | 15 | `tag:c:ingots/invar` | 12,000,000 | 350 | done |
| 27 | `diamond` | 4 | `4cf4e0` | 4 | 10 | `tag:c:gems/diamond` | 30,000,000 | 650 | done |
| 28 | `platinum` | 4 | `a6e9ff` | 4 | 12 | `tag:c:ingots/platinum` | 36,000,000 | 720 | done |
| 29 | `emerald` | 5 | `4dd979` | 4 | 15 | `tag:c:gems/emerald` | 48,000,000 | 880 | done |

## 3. Registry & Custom JSON Loading (`Jetpack`, `JetpackRegistry`)

| # | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| 30 | All 23 `26.1.2-9.0.4` snake_case JSON fields (incl. `hover_ascend_speed`, `curios` + optional `accessories` alias) | done | Bounded, fail-closed parser & encoder in `registry.blood` |
| 31 | `disable: true` filtering & stable sort by `tier` | done | `registry_replace_all` |
| 32 | `getAllTiers`, `getLowestTier`, `getCoilForTier` (`>0.75`, `>0.5`, `>0.25`) | done | Exact float thresholds (tier 3 of 6 -> `advanced_coil`) |
| 33 | `Jetpack.UNDEFINED` sentinel (`0xFFF`, `curios = false`) | done | `jetpack_undefined` |
| 34 | Custom JSON loading & `/reload` | done | Stacked `data/<ns>/ironjetpacks/jetpacks/*.json` via `Data.list_data_resources` / `read_data_resource` / `data_revision` (Marrow's sandboxed server-side convention, since `Files` is client-only read-only) |

## 4. Creative Tab (`ModCreativeModeTabs`)

| # | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| 35 | `ironjetpacks:creative_tab` listing `strap`, 4 coils, plus `cell`/`thruster`/`capacitor`/`jetpack` for every enabled jetpack (74 ordered stacks incl. empty + full-charged non-creative variants) | done | `Ui.component_intern_client` + `Ui.creative_tab_set_stacks(..., CREATIVE_TAB_FLAG_REPLACE)`, resynced on init/world load/`SyncJetpacks`/config change; verified live at 720p and 1440p (`22e_creative_tab_720p.png`, `26b_creative_tab_1440p.png`, `26c_creative_tab_scrolled_1440p.png`) |
| 36 | Dynamic creative tab icon (first enabled jetpack's tinted stack, else `strap`) | done | Passed via `icon_item_hash` + `icon_meta_id` to `Ui.creative_tab_set_stacks` (defaults to tinted `Creative Jetpack`, tier `-1`, matching upstream `JetpackRegistry` sort order) |

## 5. Flight Physics & Input (`PlayerTickHandler`, `InputHandler`, `JetpackUtils`)

| # | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| 37 | Ascent (`accelVert * 2.5` when `motionY < 0.3`, capped by `speedVert`, `0.4x` in water) | done | `physics.blood` (`@budget(max_heap_allocs: 0)`), verified live (`y=64 -> 95.70`) |
| 38 | Hover idle (`-speedHoverSlow`), hover ascend (`speedHoverAscend`), hover descend (`-speedHoverDescend`), hover up+down (`-speedHoverSlow`) | done | Verified live (`y=103.51`) |
| 39 | Horizontal `moveRelative` (forward, back `0.8x`, left, right, crouch `0.5x`) | done | `move_relative_xz` |
| 40 | Sprint multipliers (horizontal, vertical when `motionY >= 0`, fuel drain) | done | Verified in unit tests & live `12_sprint_boost_720p.png` |
| 41 | Throttle (`10%..100%` in `10%` steps, clamped `0..100%` on decode, zero float drift) | done | Verified live (`100% -> 80% -> 90%`) |
| 42 | Engine, Hover, and per-jetpack HUD toggles (with actionbar overlay messages) | done | Server-authoritative via C2S |
| 43 | Energy drain & empty-fuel drop (creative player & creative jetpack free) | done | Verified live (`1500 FE -> 0 FE`, dropped to `y=64`) |
| 44 | Server `fallDistance = 0` while thrusting/hovering | done | `MOVE_NO_FALL_DAMAGE`, verified live (`Health = 20.0f`) |
| 45 | Input clear on logout, dimension change, and world load/stop | done | `on_player_leave`, `on_server_tick` dim check, `on_world_load` |
| 46 | Spectator / dead exclusion & `isFlying` check | done | `is_jetpack_flying` |
| 47 | Server anti-fly-kick reset (`connection.aboveGroundTickCount = 0` / `resetFlyingTicks()`) without granting `abilities.mayfly` | done | `MOVE_RESET_FLY_TICKS` on `WorldWrite.player_set_move` (never sets `MOVE_ALLOW_FLIGHT`); verified live over >120 sustained Survival hover ticks with `abilities.mayfly: 0b` |
| 48 | `player.stopFallFlying()` when `hover && isFallFlying()` (e.g. Elytra in chest + jetpack in `accessories` `back`) | done | `MOVE_STOP_FALL_FLYING` (server) + `LOCAL_VEL_STOP_FALL_FLYING` (client); verified live with Elytra in `armor.chest` and Emerald Jetpack in `accessories` `back/0` (`FallFlying: 1b -> 0b`, `30b`/`30c`) |
| 49 | Client-side `LocalPlayer` velocity prediction on remote multiplayer servers | done | `InputWrite.local_player_set_velocity` (`LOCAL_VEL_SET \| LOCAL_VEL_RESET_FALL_DISTANCE`) in `on_client_tick`, paired with `MOVE_NO_SYNC_VELOCITY` on the server; verified in `SimHost` and live E2E |

## 6. Keybinds (`KeybindHandler`, `TBL_KEYBIND`)

| # | Keybind ID | Default | Status | Notes |
| --- | --- | --- | --- | --- |
| 50 | `ironjetpacks:engine` | `V` (86) | done | Verified live |
| 51 | `ironjetpacks:hover` | `H` (72) | done | Verified live (note: upstream `accessories` also defaults to `H`) |
| 52 | `ironjetpacks:hud` | Unbound (0) | done | Registered in `TBL_KEYBIND` |
| 53 | `ironjetpacks:ascend` | Unbound (0) | done | Falls back to `ACTION_JUMP` when `KEYBIND_FLAG_UNBOUND` |
| 54 | `ironjetpacks:descend` | Unbound (0) | done | Falls back to `ACTION_SNEAK` when `KEYBIND_FLAG_UNBOUND` |
| 55 | `ironjetpacks:increment_throttle` | `.` (46) | done | Verified live |
| 56 | `ironjetpacks:decrement_throttle` | `,` (44) | done | Verified live |

## 7. HUD Overlay (`HudHandler`)

| # | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| 57 | `textures/gui/hud.png` empty + scaled filled red bar | done | `Ui.sprite` in `HUD_PHASE_POST_HUD` |
| 58 | Fuel (`Infinite FE`, `G/M/k FE`), `T: X%`, `E: ON/OFF`, `H: ON/OFF` | done | Left- and right-aligned with `GLYPH_FLAG_SHADOW | GLYPH_FLAG_RICH` |
| 59 | 6 position presets (`0..5`: TL, ML, BL, TR, MR, BR) + `offsetX`/`offsetY` | done | Verified live |
| 60 | Slide-in/out animation (`animationSpeed`, `70px` travel, per-jetpack `hud` flag) | done | `hud_anim_step` / `hud_anim_hide` |
| 61 | Hidden on F1 (`hideGui`), F3 (`showDebugScreen`), and `ChatScreen` (unless `showOverChat`) | done | `Ui.hud_bars()`, verified live (`17_hud_hidden_chat_720p.png`) |
| 62 | Drawn behind `PauseScreen` blur and screens | done | `HOOK_HUD_PHASE` `HUD_PHASE_POST_HUD`, verified live (`16_hud_behind_pause_720p.png`) |

## 8. 3D Worn Model, Particles & Sound (`JetpackModel`, `JetpackClientHandler`, `JetpackSound`)

| # | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| 63 | 3D `JetpackModel` (11 boxes + belt/buckle, `jetpack.png` tinted + `jetpack_overlay.png` untinted) | done | `models/item/jetpack_worn_0..5.json` via `Gpu.entity_attachments_set` (`ATTACH_BONE_BODY`, `DISPLAY_CTX_HEAD`) |
| 64 | 6 energy-bar states (`0..5`, creative = `5`) + enchantment glint | done | Verified live (states 0, 1+glint, 3, 4, 5) |
| 65 | Follows sneak/swim/crawl/riding and inventory/accessories paper-doll | done | Verified live (`05_f5_sneak_720p.png`, `28_acc_screen_720p.png`) |
| 66 | Twin-nozzle `minecraft:flame` + `minecraft:smoke` particles (sneak offset, `speedSide` vel offset, paused & `MINIMAL` gated) | done | `Gpu.spawn_client_particle` oriented by `WorldRead.entity_placement(WorldRead.local_player_entity(), 1.0).body_yaw` (`yBodyRot`), falling back to `player_pose` yaw when unavailable |
| 67 | `ironjetpacks:jetpack` `SoundEvent` + `sounds.json` + `jetpack.ogg` + subtitle | done | `TBL_SOUND`, verified live via `--audio-wav` (2.03s loop at `pos.y - 10`; `-91.0 dB` pre-flight, `-56.3 dB` mean / `-39.4 dB` peak over 40s flight, `-91.0 dB` post-stop) |
| 68 | Looping/stoppable `JetpackSound` on remote multiplayer clients (respecting client-only `jetpackSounds`) | done | `Ui.play_client_sound_voice` in `on_client_tick` (`SOUND_SOURCE_PLAYERS`, `SOUND_LOOP \| SOUND_UPDATE`, throttle/sprint pitch & volume modulation, immediate `SOUND_STOP` on land/engine-off/empty-fuel/pause/disable/disconnect) |

## 9. Recipes & Recipe Book (`DynamicRecipeManager`, `JetpackUpgradeRecipe`)

| # | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| 69 | 5 static shaped recipes (`strap`, `basic_coil`, `advanced_coil`, `elite_coil`, `ultimate_coil`) | done | Uses `#c:*` tags (`--include-c-tags`) |
| 70 | Dynamic Energy Cell recipe (`" R "`, `"MCM"`, `" R "`) | done | `craft.blood` + 7 shaped-display JSONs + `dynamic_jetpack` |
| 71 | Dynamic Thruster recipe (`"MCM"`, `"CEC"`, `"MFM"`, checks cell `jetpack_id`) | done | `craft.blood` |
| 72 | Dynamic Capacitor recipe (`"MEM"`, `"MEM"`, `"MEM"`, checks cell `jetpack_id`) | done | `craft.blood` |
| 73 | Dynamic base Jetpack recipe (lowest tier, `"MCM"`, `"MSM"`, `"T T"`) | done | `craft.blood` |
| 74 | `JetpackUpgradeRecipe` (`tier - 1`, preserves energy, engine, hover, hud, throttle, custom name, enchantments) | done | Verified live (`SkyRunner`, `12,345 FE`, `Protection II`) |
| 75 | Config-gated recipe toggles (`cells`, `thrusters`, `capacitors`, `jetpacks`) & modded-metal/custom-JSON crafting | done | 52 named shaped `marrow:custom_crafting` recipes cover all 13 non-creative defaults (24 modded-metal with `require_non_empty_tags: true`); `ironjetpacks:dynamic_jetpack` handles arbitrary custom datapack JSONs without duplicate matches |
| 76 | Component-bearing ingredient ghost display in recipe book (tinted `cell`/`thruster`/`capacitor`/`jetpack` slots) | done | `display_key` with tinted `ItemStackTemplate`s (and cycling `tier - 1` jetpack lists) across all 39 thruster/capacitor/jetpack recipes; verified live (`22b`, `22c_recipe_book_diamond_720p.png`, `22g_recipe_book_all7_720p.png`) |
| 77 | Conditionally-populated modded-metal recipe-book entries & custom datapack JSON recipes | done | All 24 modded-metal recipes (`bronze`, `silver`, `steel`, `electrum`, `invar`, `platinum`) declare `require_non_empty_tags: true` + `display_key` and stay silently skipped in vanilla (`max_unloaded_server_data: 0`); custom datapack JSON jetpacks craft via `ironjetpacks:dynamic_jetpack` (and datapacks can add matching `marrow:custom_crafting` JSONs for recipe-book display) |

## 10. Tooltips & Localization (`ModTooltips`, `lang/*.json`)

| # | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| 78 | Dynamic localized `getName` (`item.ironjetpacks.<type>` + `jetpack.<name>.name` override) | done | `TOOLTIP_KIND_NAME` + `minecraft:item_name` |
| 79 | Normal tooltip (energy/cap or `Infinite FE`, `TIER | ENGINE | HOVER | HUD`, `Throttle`, `Hold [SHIFT] for info.`) | done | Verified live (`02_tooltip_normal_720p.png`) |
| 80 | Shift 10-stat tooltip + `F3+H` `Jetpack ID: ...` + `advancedTooltips` toggle | done | Verified live (`03_tooltip_shift_720p.png`) |
| 81 | All 9 upstream locales (`de_de`, `en_us`, `fr_fr`, `ja_jp`, `pt_br`, `ru_ru`, `tr_tr`, `uk_ua`, `zh_cn`) | done | Preserved verbatim + `key.ironjetpacks.*` and category aliases |

## 11. Config, UI & Commands (`ModConfigs`)

| # | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| 82 | 9 client config options (`jetpackSounds`, `jetpackParticles`, `advancedTooltips`, `hud.*`) | done | `config/ironjetpacks.bcfg`, declared in `client_config` |
| 83 | 6 common config options (`enchantableJetpacks`, `curiosIntegration`, `recipe.*`) | done | `config/ironjetpacks.bcfg`, server-authoritative + S2C sync |
| 84 | Native Minecraft config screen (`Client` / `HUD` / `Common` tabs) + `OPEN_CONFIG` (`has_config_screen: true`) | done | `kit_vanilla`, verified live at 720p and 1440p |
| 85 | `/ironjetpacks` Brigadier helper command (`help`, `config`, `list`, `get`, `set`, `give`, `charge`, `reload`, `reset`) | done | Marrow port addition (upstream has 0 commands); `give`/`charge`/`reload`/`reset`/common `set` require `perm_level >= 2` |

## 12. Networking (`NetworkHandler`)

| # | Payload | Direction | Status | Notes |
| --- | --- | --- | --- | --- |
| 86 | `ToggleEngine` | C2S | done | Strict 2-byte frame + rate limiter |
| 87 | `ToggleHover` | C2S | done | Strict 2-byte frame + rate limiter |
| 88 | `ToggleHud` | C2S | done | Strict 2-byte frame + rate limiter |
| 89 | `IncrementThrottle` | C2S | done | Strict 2-byte frame + rate limiter |
| 90 | `DecrementThrottle` | C2S | done | Strict 2-byte frame + rate limiter |
| 91 | `UpdateInput` (7 bits) | C2S | done | Rejects reserved bit 7 |
| 92 | `SyncJetpacks` (+ `SyncCommonConfig`, `OpenConfig`) | S2C | done | Bounded, validates finite floats & ranges |

## 13. Tags & Mod Compat (`ModTags`, `CuriosCompat`, `JeiCompat`, `ControllableCompat`)

| # | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| 93 | `ironjetpacks:none` & `minecraft:enchantable/chest_armor` item tags | done | `data/ironjetpacks/tags/item/none.json`, `data/minecraft/tags/item/enchantable/chest_armor.json` |
| 94 | `accessories` `back` slot (`data/accessories/tags/item/back.json`, `accessories.api.v1` IPC, `can_equip_from_use`, `hide_default_render`, `jetpack.curios` filter, flight & energy drain) | done | Verified live with `MarrowMC/accessories` `v0.0.1` (`115/115`, `relaunch=true`, `y=122.13`, Elytra stop, persistence; minor cosmetic host resync tracked in `MarrowMC/marrow#778`, now closed) |
| 95 | Race-free per-tick `accessories` `back`-slot `meta_id` updates while `AccessoriesScreen` is open | done | Fixed in `MarrowMC/marrow` PR #753 (sync `component_intern`); temporary `skip_undrained` guard removed from `render.blood`; zero `MRHI_ICON_META` / `WEARABLE_META` warnings in live co-load (`28_acc_screen_720p.png`) |
| 96 | `JeiCompat` (shaped recipe display in `MRCP2`) | done | All 5 static + 52 shaped `marrow:custom_crafting` recipes (plus `dynamic_jetpack`, `mrcp2=58`) compile with `display_key` and `include_c_tags: true` (320 `c:*` tags) |
| 97 | `ControllableCompat` (NeoForge gamepad mod) | n/a | `Controllable` does not exist on Marrow |

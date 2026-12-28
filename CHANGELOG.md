# Changelog

All notable changes to `MarrowMC/ironjetpacks` are documented in this file.

## 2026-12-28 v0.0.2

### Highlights

- Exhaust comes out of the jetpack on your back, also when you only turn your head. ([#6](https://github.com/MarrowMC/ironjetpacks/pull/6))
- Requires Marrow `v0.3.17` or newer.

**Full Changelog**: https://github.com/MarrowMC/ironjetpacks/compare/v0.0.1...v0.0.2

## 2026-12-25 v0.0.1

### Highlights

Initial unofficial, clean-room Marrow port of [BlakeBr0/IronJetpacks](https://github.com/BlakeBr0/IronJetpacks) `26.1.2-9.0.4` (`9afa24ab`, MIT) for standalone Marrow on unmodified Minecraft Java Edition `26.4.1`. Ships full functional parity (`96/97` rows done, `1` N/A `ControllableCompat`, `0` blocked), including all 14 default jetpacks, a 74-stack tinted Creative tab, survival-safe flight with client prediction, client-side looping thruster audio, tinted recipe-book previews, and optional `MarrowMC/accessories` `v0.0.1` `back`-slot support.

Requires Marrow `v0.3.9+` (post-`v0.3.8` `4eb2cc77`, [MarrowMC/marrow#753](https://github.com/MarrowMC/marrow/pull/753), `SDK_SCHEMA_HASH = 0xD3C57E9CAAD9DFEF`).

### Items, Registry & Creative Tab

#### Improvements

- Added `strap`, all 4 coils (`basic`, `advanced`, `elite`, `ultimate`), and parameterized `cell`, `thruster`, `capacitor`, and `jetpack` items across all 14 upstream default tiers (`creative`, `wood`, `stone`, `copper`, `iron`, `bronze`, `silver`, `gold`, `steel`, `electrum`, `invar`, `diamond`, `platinum`, `emerald`).
- Stored item FE in canonical 9-byte `marrow:energy` with HSV `marrow:bar` display (omitted on `creative` so no durability bar renders) and canonical binary NBT components (`custom_model_data`, `rarity`, `item_name`, `unbreakable`, `attribute_modifiers`, `enchantable`).
- Added stacked datapack JSON loading under `data/<namespace>/ironjetpacks/jetpacks/*.json` using the 23-field upstream `snake_case` schema, with `/reload` support and server-to-client sync.
- Populated `ironjetpacks:creative_tab` with 74 ordered, tinted stacks (empty and fully charged variants for all 13 non-creative jetpacks) and a dynamic tinted tab icon using `Ui.creative_tab_set_stacks`.

### Flight, Audio & Visuals

#### Improvements

- Implemented server-authoritative jetpack flight (ascent, water slowdown, hover idle/ascend/descend, horizontal thrust, sprint multipliers, `10%..100%` throttle, engine/hover/HUD toggles, FE drain, empty-fuel drop, and fall-distance reset) with `MOVE_RESET_FLY_TICKS` (no `abilities.mayfly`) and `MOVE_STOP_FALL_FLYING` for Elytra-plus-jetpack hovering.
- Added 0-RTT client-side `LocalPlayer` velocity prediction via `InputWrite.local_player_set_velocity` paired with `MOVE_NO_SYNC_VELOCITY`.
- Added client-domain looping `ironjetpacks:jetpack` thruster audio via `Ui.play_client_sound_voice` with throttle and sprint pitch/volume modulation and immediate stop on landing, engine-off, empty fuel, pause, disable, or disconnect.
- Added the bone-attached 3D tinted `JetpackModel` (6 energy-bar states `0..5`, front leather belt and buckle, sneak tilt, enchantment glint) and twin-nozzle `flame` and `smoke` particles.
- Added the `HOOK_HUD_PHASE` energy gauge and status HUD (6 anchor presets, X/Y offsets, slide animation, rendered behind `PauseScreen` blur, hidden on F1/F3 and optionally `ChatScreen`).

### Crafting, UI & Compatibility

#### Improvements

- Added 5 static recipes, 52 shaped `marrow:custom_crafting` recipes with tinted `display_key` ingredient previews (including cycling `tier - 1` jetpacks and `require_non_empty_tags: true` on the 24 modded-metal recipes), and `ironjetpacks:dynamic_jetpack` for custom datapack JSON jetpacks.
- Preserved stored FE, toggles, throttle, custom name, and enchantments across `tier - 1` jetpack upgrade crafting, and enabled `include_c_tags: true` in `marrow.blood` (320 `c:*` tags).
- Added normal, Shift 10-stat, and `F3+H` tooltips, all 7 upstream keybinds, all 9 upstream locales, a native 3-tab Minecraft config screen (`Client`, `HUD`, `Common`, wired to `OPEN_CONFIG`), and the `/ironjetpacks` helper command.
- Added optional `MarrowMC/accessories` `v0.0.1` `back`-slot integration via `accessories.api.v1` with `hide_default_render` and race-free synchronous `component_intern` updates.

#### Bug fixes

- Removed the temporary `skip_undrained` worn-attachment guard superseded by synchronous `WorldWrite.component_intern` in [MarrowMC/marrow#753](https://github.com/MarrowMC/marrow/pull/753).

### Credits

Original mod by **BlakeBr0** (`BlakeBr0/IronJetpacks`, MIT), with upstream credits to **Tonius**, **Tomson124**, and all Iron Jetpacks contributors and translators.

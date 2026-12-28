# Iron Jetpacks (Unofficial Marrow Port)

![Iron Jetpacks in flight on Minecraft 26.4.1](docs/cover.webp)

An **unofficial, clean-room Marrow port** of [BlakeBr0/IronJetpacks](https://github.com/BlakeBr0/IronJetpacks) (`26.1.2-9.0.4`, commit `9afa24ab9e26da3648cb5484ce2b2bd02b374c01`, MIT) written in Blood for standalone Marrow on unmodified Minecraft Java Edition `26.4.1`.

> **Disclaimer:** This project is not made by, endorsed by, or affiliated with BlakeBr0 or upstream contributors.
>
> **Status:** `v0.0.1` pre-release (`96/97` parity rows done, `1` N/A `ControllableCompat`, `0` blocked; see [`PARITY.md`](PARITY.md)). Requires Marrow `v0.3.9+` (post-`v0.3.8` `4eb2cc77`, PR #753, `SDK_SCHEMA_HASH = 0xD3C57E9CAAD9DFEF`).

## Features

- **9 items, 14 default jetpacks:** `strap`, 4 coils (`basic`, `advanced`, `elite`, `ultimate`), and parameterized `cell`, `thruster`, `capacitor`, and `jetpack` items covering `creative`, `wood`, `stone`, `copper`, `iron`, `bronze`, `silver`, `gold`, `steel`, `electrum`, `invar`, `diamond`, `platinum`, and `emerald`.
- **Full 74-stack Creative tab:** `ironjetpacks:creative_tab` displays `strap`, all 4 coils, and every enabled jetpack's tinted `cell`, `thruster`, `capacitor`, empty `jetpack`, and (for non-creative tiers) fully charged `jetpack`, with a dynamic tinted tab icon (first enabled jetpack, falling back to `strap`). Updates automatically on `/reload`, server sync, and config changes.
- **Data-driven custom jetpacks:** Add, override, or disable (`"disable": true`) jetpacks from any mod or world datapack under `data/<namespace>/ironjetpacks/jetpacks/<name>.json` using the upstream `26.1.2-9.0.4` `snake_case` schema (reloads on `/reload` and syncs server-to-client).
- **Survival-safe flight with client prediction:** Ascent (with water slowdown), hover (idle, ascend, descend, up+down), horizontal thrust, sprint multipliers, `10%..100%` throttle, engine/hover/HUD toggles, canonical 9-byte `marrow:energy` (FE) drain, empty-fuel drop, fall-distance reset, server anti-fly-kick reset (`MOVE_RESET_FLY_TICKS`, never grants `abilities.mayfly`), automatic Elytra glide stop on hover (`MOVE_STOP_FALL_FLYING`), and 0-RTT client `LocalPlayer` velocity prediction (`InputWrite.local_player_set_velocity`).
- **3D tinted worn model, particles & looping audio:** Bone-attached 3D `JetpackModel` with 6 energy-bar states (`0..5`), leather belt/buckle, enchantment glint, twin-nozzle `flame` and `smoke` particles (respecting pause and `MINIMAL` particles), and a client-domain looping `ironjetpacks:jetpack` thruster voice (`Ui.play_client_sound_voice`) with throttle/sprint pitch and volume modulation and immediate stop on landing, engine-off, empty fuel, pause, or disconnect.
- **HUD overlay:** Drawn in `HOOK_HUD_PHASE` (behind `PauseScreen` blur, hidden on F1, F3, and `ChatScreen` unless `hud.showOverChat` is enabled), 6 anchor presets (`0..5`), X/Y offsets, and slide-in/out animation.
- **Tinted upgrade crafting & recipe book:** 52 shaped `marrow:custom_crafting` recipes with tinted `display_key` ingredient previews (including cycling `tier - 1` jetpacks) and `require_non_empty_tags: true` on the 24 modded-metal recipes (`bronze`, `silver`, `steel`, `electrum`, `invar`, `platinum`), plus `ironjetpacks:dynamic_jetpack` for arbitrary custom datapack JSON jetpacks. `tier - 1` upgrades preserve stored FE, toggles, throttle, custom name, and enchantments. Declares `include_c_tags: true` so `marrow fuse` bundles the `c:*` common tags automatically.
- **Optional `accessories` support:** Equips into the `back` slot alongside a vanilla chestplate or Elytra via `accessories.api.v1` (`MarrowMC/accessories` `v0.0.1`), with `hide_default_render` so the 3D tinted model renders cleanly with no duplicate sprite.
- **Native config screen & 9 locales:** Open via `/ironjetpacks config` or Mod Menu (`OPEN_CONFIG`). Includes all 9 upstream locales (`de_de`, `en_us`, `fr_fr`, `ja_jp`, `pt_br`, `ru_ru`, `tr_tr`, `uk_ua`, `zh_cn`).

## Keybinds

| Action | Default |
| --- | --- |
| Toggle Engine | `V` |
| Toggle Hover Mode | `H` |
| Toggle HUD | Unbound |
| Ascend | Unbound (uses Jump) |
| Descend | Unbound (uses Sneak) |
| Increase Throttle | `.` |
| Decrease Throttle | `,` |

*(Note: when co-loaded with `accessories`, both upstream mods default to `H`; rebind either in Options > Controls > Key Binds.)*

## Commands (Marrow Port Helpers)

- `/ironjetpacks config` - Open the native config screen.
- `/ironjetpacks list` - List loaded jetpack definitions and tiers.
- `/ironjetpacks get` - Print active configuration values.
- `/ironjetpacks set <key> <value>` - Update a client config key (or a common key with permission level 2).
- `/ironjetpacks give <name> [jetpack|cell|thruster|capacitor] [energy]` - Give a parameterized item (permission level 2).
- `/ironjetpacks charge [amount]` - Set stored FE on the equipped or held jetpack; defaults to full (permission level 2).
- `/ironjetpacks reload` - Reload common config and stacked jetpack JSONs (permission level 2).
- `/ironjetpacks reset` - Reset configuration to defaults (permission level 2).

## Known Notes

- **Right-click equip with `accessories` (`MarrowMC/marrow#778`, closed):** On older Marrow builds, right-clicking a jetpack to equip it into `accessories` `back/0` while wearing a vanilla chestplate kept the chestplate and full armor rating on the server, while briefly hiding the local chestplate layer until the chest slot updated or the world reloaded. The host fix is tracked as closed in `MarrowMC/marrow#778`.
- **Custom datapack jetpacks:** Instead of upstream's `config/ironjetpacks/jetpacks/*.json`, Marrow loads stacked custom jetpack JSONs from `data/<ns>/ironjetpacks/jetpacks/*.json` (reloaded via `/reload` or `/ironjetpacks reload`). They are craftable immediately through `ironjetpacks:dynamic_jetpack`; add a matching `marrow:custom_crafting` JSON with `display_key` under `data/<ns>/recipe/*.json` (see `data/ironjetpacks/recipe/iron_jetpack.json`) in the same datapack if you also want a vanilla recipe-book entry.

## License & Credits

MIT License. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md`.
Original mod by **BlakeBr0**, with upstream credits to **Tonius**, **Tomson124**, and Iron Jetpacks contributors and translators.

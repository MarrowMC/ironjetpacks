# Iron Jetpacks (Unofficial Marrow Port)

![Iron Jetpacks in flight on Minecraft 26.4.1](docs/cover.webp)

An **unofficial, clean-room Marrow port** of [BlakeBr0/IronJetpacks](https://github.com/BlakeBr0/IronJetpacks) (`26.1.2-9.0.4`, commit `9afa24ab9e26da3648cb5484ce2b2bd02b374c01`, MIT) written in Blood for standalone Marrow on unmodified Minecraft Java Edition `26.4.1`.

> **Disclaimer:** This project is not made by, endorsed by, or affiliated with BlakeBr0 or upstream contributors.
>
> **Status:** `BLOCKED_ON_CORE` (untagged working slice; `v0.0.1` is held pending 5 small Marrow core additions tracked in `PARITY.md`: `GAP-IJ-01`..`GAP-IJ-05`).

## Features

- **9 items, 14 default jetpacks:** `strap`, 4 coils (`basic`, `advanced`, `elite`, `ultimate`), and parameterized `cell`, `thruster`, `capacitor`, and `jetpack` items covering `creative`, `wood`, `stone`, `copper`, `iron`, `bronze`, `silver`, `gold`, `steel`, `electrum`, `invar`, `diamond`, `platinum`, and `emerald`.
- **Data-driven custom jetpacks:** Add, override, or disable (`"disable": true`) jetpacks from any mod or world datapack under `data/<namespace>/ironjetpacks/jetpacks/<name>.json` using the upstream `26.1.2-9.0.4` snake_case schema (reloads on `/reload` and syncs server-to-client).
- **Server-authoritative flight:** Ascent (with water slowdown), hover (idle, ascend, descend, up+down), horizontal thrust, sprint multipliers, `10%..100%` throttle, engine/hover/HUD toggles, canonical `marrow:energy` (FE) drain, empty-fuel drop, and fall-distance reset.
- **3D tinted worn model & VFX:** Bone-attached 3D `JetpackModel` with 6 energy-bar states (`0..5`), leather belt/buckle, enchantment glint, twin-nozzle `flame` and `smoke` particles (respecting pause and `MINIMAL` particles), and looping `ironjetpacks:jetpack` thruster sound (integrated singleplayer; remote-client loop pending `GAP-IJ-03`).
- **HUD overlay:** Drawn in `HOOK_HUD_PHASE` (behind `PauseScreen` blur, hidden on F1, F3, and `ChatScreen` unless `hud.showOverChat` is enabled), 6 anchor presets (`0..5`), X/Y offsets, and slide-in/out animation.
- **Upgrade crafting:** `marrow:custom_crafting` recipes for cells, thrusters, capacitors, base jetpacks, and `tier - 1` upgrades preserving stored FE, toggles, throttle, custom name, and enchantments.
- **Optional `accessories` support:** Equips into the `back` slot alongside a vanilla chestplate via `accessories.api.v1` (`MarrowMC/accessories` `v0.0.1`), with `hide_default_render` so the 3D tinted model renders cleanly with no duplicate sprite.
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

## License & Credits

MIT License. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md`.
Original mod by **BlakeBr0**, with upstream credits to **Tonius**, **Tomson124**, and Iron Jetpacks contributors and translators.

# Third-Party Notices

This repository is an **unofficial Marrow port** of **Iron Jetpacks** written in clean-room Blood for standalone Marrow on unmodified Minecraft Java Edition 26.4.1. It is not made by, endorsed by, or affiliated with BlakeBr0 or upstream contributors.

## Upstream: Iron Jetpacks

- **Repository:** https://github.com/BlakeBr0/IronJetpacks
- **Branch / Release:** `26.1` (`26.1.2-9.0.4`, "Release 9.0.4")
- **Pinned commit SHA:** `9afa24ab9e26da3648cb5484ce2b2bd02b374c01`
- **License:** MIT (preserved verbatim in `LICENSE-UPSTREAM`, blob SHA `f2fd485628f196a4acf706e3167f91b08de34d5f`)
- **Copyright:** Copyright (c) 2018 BlakeBr0
- **Upstream credits:** BlakeBr0, Tonius, Tomson124, and Iron Jetpacks contributors/translators.
- **Imported assets:** Item, HUD, and humanoid equipment textures (`assets/ironjetpacks/textures/**`), `assets/ironjetpacks/sounds/jetpack.ogg` and `sounds.json`, `assets/ironjetpacks/equipment/jetpack.json`, all 9 locale files (`de_de`, `en_us`, `fr_fr`, `ja_jp`, `pt_br`, `ru_ru`, `tr_tr`, `uk_ua`, `zh_cn`), and the 5 static coil/strap shaped recipe JSONs.
- **Derived assets:** `assets/ironjetpacks/icon.png` (4x nearest-neighbor composite of upstream `jetpack_strap.png` and iron-tinted `jetpack.png`), `textures/item/worn_jetpack*.png` (copies of upstream `textures/entity/equipment/humanoid/jetpack*.png` for item-atlas stitching), and `models/item/jetpack_worn_0..5.json` (JSON element equivalents of upstream `JetpackModel` cube coordinates and UVs).
- **Exclusions:** None (no non-permissive nested assets found). Upstream Java code, Gradle wrapper, and NeoForge/Cucumber/Curios/Controllable/JEI bindings were not copied; all `.blood` code is clean-room.

## Referenced Upstream Credits

- **Cucumber** (https://github.com/BlakeBr0/Cucumber): MIT License, Copyright (c) BlakeBr0. Referenced as an upstream dependency only; no files copied.
- **Simply Jetpacks 2** (https://github.com/Tomson124/SimplyJetpacks-2): MIT License, Copyright (c) 2014 Cyberdyne Coders Coalition (Tonius, Tomson124). Credited by upstream Iron Jetpacks for the input-sync design; no files copied.

# SOG Experience Modpack Metadata

This repository maintains the Packwiz index metadata and manifests for the SOG Experience Minecraft modpack.

## Specifications
- **Minecraft**: `1.21.1`
- **Mod Loader**: `NeoForge 21.1.250`
- **Format**: Packwiz 1.1.0
- **Cobblemon stack**: Cobblemon `1.8.4`, Mega Showdown `1.4`, Kotlin for Forge `5.13.0`, AllTheMons x Mega Showdown `v5.0` (its Frigibax-line spawns, which Mega Showdown 1.3.2+ also adds, are disabled by `cobbleadditions`).
- **Shaders**: Players manage Complementary Reimagined + Euphoria Patcher themselves (shader versions stay pinned at `r5.9.3` / `1.10.5`). The pack only ships `config/euphoria_patcher/settings.toml` to disable Euphoria's update checker and in-game shader message. Updating Euphoria would require a matching Complementary version and players re-importing their settings, so it is intentionally not done.

---

## 🔒 Internal Documentation & Context
For workspace developers and server maintainers, detailed roadmaps, setup guides, and export procedures are kept in the local `context/` directory (intentionally untracked by Git via `.gitignore` to prevent leaking server details or installation flows publicly):
- `context/development_plan.md` — Phased roadmap, technical workflow, and architecture milestones.
- `context/export_and_setup_guide.md` — Admin instance export procedure and client synchronization guide.
- `context/mod_list_from_prism.md` — Source mod list reference and upstream repository URLs.
- `context/sync_and_deploy_mod_guide.md` — Step-by-step synchronization, validation, and deployment protocol for the local mods `cobbleadditions.jar` (client and server) and `sogbetterview.jar` (client only).

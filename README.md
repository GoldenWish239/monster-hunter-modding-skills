# Monster Hunter Modding Skills

[简体中文](README.zh-CN.md) · [Install](docs/install.md) · [Quick start](docs/quickstart.md) · [FAQ](docs/faq.md) · [Capabilities and evidence](docs/capabilities.md)

A set of Markdown skills for AI agents working on PC cosmetic mods for **Monster Hunter Rise / Sunbreak** and **Monster Hunter Wilds**. Give the agent an authorized model, a target or a failing build. It can use these guides to inspect dependencies, choose tools, write project-specific checks and explain what still needs to be tested in game.

**Development preview.** Topics include player and NPC outfits, companions, mounts, weapon fitting, skinning, materials, physics, expressions, visual effects, authorized audio, REFramework Lua and offline package review. The repository contains instructions only. It supplies no game data, models, unpackers, runtime plugins or finished mods.

**Try it without game files.** Run a [read-only exercise](docs/quickstart.md) to see if your agent can diagnose a swapped skin palette or a missing counter sample. You can ask in English or Chinese. The detailed guides are maintained in English.

**Why does a coat still clip after the leg test passes?** Try the [layered clothing guide](skills/mhrise-modding/references/layered-clothing.md). It shows how to distinguish lining, trim, reverse faces and rendering artifacts before editing the model.

## Choose a starting point

| Skill | Use it for |
|---|---|
| [mh-modding-core](skills/mh-modding-core/SKILL.md) | Tools, geometry, skin transfer, actor scope, audio checks, event replays, coordinates, regression isolation and Fluffy audits |
| [mhrise-modding](skills/mhrise-modding/SKILL.md) | Rise weapons, buddies, Wwise events, skinning, textures, Chain, LuaBoneSystem, effects and load failures |
| [mhwilds-modding](skills/mhwilds-modding/SKILL.md) | Wilds weapons, NPCs, Palico, Seikret, streaming, dye, Chain2, ShapeKeySystem, counters, trails and sound cues |

Install the complete folders you need. A game skill can work alone. Add the core skill for deeper geometry checks, project handoff and packaging. The agent should read only the references relevant to the operation.

## First task

1. [Copy the skill folders](docs/install.md) into a test project. Open that project in your agent.
2. Provide a model you may edit, the desired game and appearance, and any available reference or error evidence. No game installation is needed for a Blender-only diagnosis.
3. Describe what must remain unchanged. Ask for a new output directory and a check that can fail.

> My Wilds accessory looks fine at rest, but both straps move when I rotate one joint. I have an approved reference rig and a denser replacement. Find the cause, fix only the replacement, save a new scene and reopen it. Show which vertices moved on each side.

> Compare these Rise material packages offline. Check all material slots, map paths, channel formats and overlapping destinations. Tell me which candidate to keep and what the files cannot prove. Do not install anything.

> After switching outfits in Wilds, manual blinks still work but automatic blinks stop. Use my key lists and scene log to trace the active preset and actor binding. Keep my settings intact and list any missing evidence.

> My Wilds counter should leave one ring at the release point and one spark per contact. Use the attached traces to build a Lua replay. Check failed attempts, repeated callbacks, interruptions and a turn after release. Do not install anything.

> Two Wilds NPC outfits should use a different face. Check which other costumes and story variants share the mesh. Propose a route that leaves them alone and verify both near and distant views.

> I recorded a short effect for a Rise hunting horn. Trace the regular and long performance events, keep ordinary hits unchanged and estimate how much of my clip survives a roll cancel. Work offline.

Ask for the changed paths, reproducible checks, a rollback and a list of untested scenes. A successful offline test covers only what it measured. See the [evidence table](docs/capabilities.md) for current limits.

## Rights and scope

Use a game you own. Prefer local use within the creator’s terms. Check permission before sharing privately. If you publish a mod, you are responsible for clearing rights to its contents. Keep private inputs and extracted files out of shared packages. This project does not cover bypassing game protections or multiplayer cheating.

Independent community project. Game names identify compatibility only. No affiliation with or endorsement by Capcom. Original documentation is licensed under [CC BY 4.0](LICENSE.md). Credit **Monster Hunter Modding Skills** when sharing the guides. The license does not cover third-party assets or tools.

[Rights and attribution](docs/rights.md) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)

# Welcome to the Epic Fight - Extended Datapacks Wiki! ⚔️

**Extended Datapacks** is a extension for **Epic Fight Mod**. It empowers datapack, resourcepack & registry (Data-Driven) for creators to implement combat mechanics, custom visual effects, and logic systems via JSON configurations.

**Information valid only for version v2.2 o or higher!**

---

## 📌 Requirements

To use this mod, ensure you have the following dependencies installed:

| Dependency | Versions Compatibility | Notes |
| :--- | :--- | :--- |
| **Epic Fight Mod** | Required (All versions) |  |
| **Lazy Utilities** | Required **(Pre v2.0)** | Legacy library. |
| **SL Library / SLM** | Required **(Post v2.0)** | New libraries (Epic Fight & Shaders modules). |
| **Weapons Of Miracle** | Optional | Unlocks Passive Skills & Innate Skills Utilities for WoM. |
| **Combat Evolution** | Optional | Unlocks Json Execution Animation Registry. |

---

## 🧭 Project Roadmap

Take a look at what is currently implemented and what is coming next!

- [x] **Rework for Systems & Shader II v2.2** ✔️
  - [x] Centralized Item Configuration & QoL Systems Rework ✔️
    - [x] Reworked & QoL Models Per Style System ✔️
    - [x] Reworked & QoL Advanced Swing Trails ✔️
    - [x] Reworked & QoL Shader Packets ✔️
    - [x] Reworked & QoL Overlays ✔️
    - [x] Reworked & QoL Item Configuration ✔️
    - [x] Reworked & QoL TPC - WoM ✔️ (Only 1.20.1)
  - [x] Sealed Records for Sheaders ✔️
  - [x] New Filters: CRT, Glow, Bi-Color Overlay, Colored Impact Frame & Sharpen ✔️
  - [x] Steacks Conditional Innate Skills ✔️ (v2.2.1)

- [x] **Backporting to Forge 1.20.1** ✔️

Fixes Updates: v2.2.2
- [x] **Delegating STC functions -> Corroutines** ✔️

Fixes Updates: v2.2.3
- [x] **Shaders execution system set aside for SLM: Shader 1.5+** ✔️


- [x] **Advanced Animation JSON Registry v2.3** 🛠️
  - [x] Animation Accessor System ✔️
    - [x] Static Animations ✔️
    - [x] Movement Animations ✔️
    - [x] Attack Animations ✔️
    - [x] Combo Attack Animations ✔️
    - [x] Dash Attack Animations ✔️
    - [x] Air Attack Animations ✔️

  - [x] Animation Property System ✔️
    - [x] Static Animation Properties ✔️
      - [x] No Physics ✔️
      - [x] Fixed Head Rotation ✔️
      - [ ] Play Speed Modifier ❌
      - [ ] Elapse Time Modifier ❌
    - [x] Action Animation Properties ✔️
      - [x] Inherits Static Properties ✔️
      - [x] Stop Movement ✔️
      - [x] Remove Delta Movement ✔️
      - [x] Move Vertically ✔️ 
      - [x] Move During Link ✔️
      - [x] Movement Speed-Based Distance ✔️
      - [x] Cancellable Movement ✔️
      - [x] Death Animation ✔️
      - [x] Reset Combo Counter ✔️
      - [x] Sync Camera ✔️
    - [x] Attack Animation Properties ✔️
      - [x] Inherits Action Properties ✔️
      - [x] Fixed Move Distance ✔️ 
      - [x] Attack Speed Factor ✔️
      - [x] Base Attack Speed ✔️
      - [x] Extra Colliders ✔️
      - [x] Attack Reach ✔️

  - [x] Phase Property System ✔️
    - [x] Damage ✔️
    - [x] Armor Negation ✔️
    - [x] Impact ✔️
    - [x] Stun Type ✔️
    - [x] Impact Sound ✔️ 
    - [x] Hit Particle ✔️

  - [x] JSON Serialization ✔️
    - [x] Unified Accessor & Property Dispatch ✔️
    - [x] Type-Based Codec Resolution ✔️
    - [x] Per-Animation Configuration ✔️
    - [x] Per-Phase Configuration ✔️

  - [x] Armature Support ✔️
    - [x] Lightweight Enum-Based Armature Resolution ✔️
    - [x] Biped ✔️
    - [x] Creeper ✔️
    - [x] Enderman ✔️
    - [x] Skeleton ✔️
    - [x] Spider ✔️
    - [x] Iron Golem ✔️
    - [x] Ravager ✔️
    - [x] Vex ✔️
    - [x] Piglin ✔️
    - [x] Hoglin ✔️
    - [x] Ender Dragon ✔️
    - [x] Wither ✔️

  - [x] Animation Registry Integration ✔️
    - [x] In-JAR JSON Loading ✔️
    - [x] Datapack JSON Loading ✔️
    - [x] Config Folder JSON Loading ✔️
    - [x] Epic Fight Animation Builder Integration ✔️

  - [ ] Animation Events ❌

> It was a productive day... I almost managed to implement everything in a single day!
Unfortunately, this also introduced a new layer of complexity... but don't worry, it wasn't exactly easy for me either, hehe...
Maybe the color of this new difficulty should be purple. "Insane" seems fitting... although, of course, it all depends on what you're trying to achieve.

## 🔭 Next Updates
Update | Priority
-- | --
**Innate Skills II - Payloads v2.4**  | 🔶 Mid
**? v2.5**  | 🔶 Low

## 💡 **Future Ideas** 

Update | Probability
-- | --
Time Innate Skills & Conditional Holdable Innate Skills | 🔶 Mid
Camera Packet on Animations (1.20.1) | 🔻 Low 
Skill Books (Dodge / Guard / General) | 🔻 Low


**The main version is NeoForge; once version 1.21.1 is complete, the features are backported to Forge 1.20.1!**

---

## 📖 Wiki Navigation

Table of contents, grouped by functions and usefulness of each topic per tab, in addition to a standard indication of difficulty.

## 🧰 Core 
_Where journey begins_

Contains the systems you'll use most often: styles, skill data, item properties, weapon categories, and the core data-driven mechanics that define how content behaves.

Topic | Difficulty
-- | --
[00. For Data-Driven Folders](https://github.com/Sleys-g/ExtendedDatapacks/wiki/00.-For-Data%E2%80%90Driven-Folders) | 🟡 Medium
[01. Skill Datakeys & Styles](https://github.com/Sleys-g/ExtendedDatapacks/wiki/01.-Skill-Datakeys-&-Styles) | 🟡 Medium
[02. Passive Skills](https://github.com/Sleys-g/ExtendedDatapacks/wiki/02.-Passive-Skills) | 🟢 Easy
[09. Weapon Categories](https://github.com/Sleys-g/ExtendedDatapacks/wiki/09.-Weapon-Categories) | 🟢 Easy
[12. Item Properties](https://github.com/Sleys-g/ExtendedDatapacks/wiki/12.-Item-Properties) | 🟢 Easy

## 👁️ Visuals 
_Open ye your eyes and see!_

Everything related to visual presentation: weapon models, swing trails, shader effects, overlays, and camera behavior. These systems focus on appearance without directly changing gameplay mechanics.

Topic | Difficulty
-- | --
[03. Zoom Types](https://github.com/Sleys-g/ExtendedDatapacks/wiki/03.-Zoom-Types) | 🟢 Easy
[06. Weapon Models per Style](https://github.com/Sleys-g/ExtendedDatapacks/wiki/06.-Weapon-Models-per-Style) | 🟡 Medium
[05. Advanced Swing Trails](https://github.com/Sleys-g/ExtendedDatapacks/wiki/05.-Advanced-Swing-Trails) | 🟡 Medium
[08-1. Shader Effects I](https://github.com/Sleys-g/ExtendedDatapacks/wiki/08%E2%80%901.-Shader-Effects-I) | 🔴 Hard
[08-2. Shader Effects II](https://github.com/Sleys-g/ExtendedDatapacks/wiki/08%E2%80%902.-Shader-Effects-II) | 🔴 Hard
[10. Overlays Effects](https://github.com/Sleys-g/ExtendedDatapacks/wiki/10.-Overlay-Effects) | 🔴 Hard

## ⚔️ Combat
_Whatsoever thy hand findeth to do, do it with thy might_

Gameplay-oriented mechanics that affect how weapons in combat, such as charged attacks and other offensive systems (stamina cost per hit, attack speed, etc).

Topic | Difficulty
-- | --
[04. Charged Attacks](https://github.com/Sleys-g/ExtendedDatapacks/wiki/04.-Charged-Attacks) | 🟡 Medium

## 🗝️ Skill Builder
It allows you to modify the current skills system, allowing you to add categories to them, whether passive or guards.

Topic | Difficulty
-- | --
[07-1. Add Icon to Skill Category](https://github.com/Sleys-g/ExtendedDatapacks/wiki/07%E2%80%901.-Add-Icon-to-Skill-Category) | 🟢 Easy
[07-2. Add Category to Passive Skills](https://github.com/Sleys-g/ExtendedDatapacks/wiki/07%E2%80%902-Add-Category-to-Passive-Skills) | 🟢 Easy
[07-3. Add Category to Guard Skills](https://github.com/Sleys-g/ExtendedDatapacks/wiki/07%E2%80%903.-Add-Category-to-Guard-Skills) | 🔴 Hard

## 🛠️ Innate Builder
Create, clone, and customize innate skills from existing animations. From simple activation skills to advanced conditional and holdable abilities!

Topic | Difficulty
-- | --
[11-1. Simple Innate Skills](https://github.com/Sleys-g/ExtendedDatapacks/wiki/11%E2%80%901.-Simple-Innate-Skills) | 🟡 Medium
[11-2. Holdable Innate Skills](https://github.com/Sleys-g/ExtendedDatapacks/wiki/11%E2%80%902.-Holdable-Innate-Skills) | 🔴 Hard
[11-3. Conditional Innate Skills](https://github.com/Sleys-g/ExtendedDatapacks/wiki/11%E2%80%903.-Conditional-Innate-Skills) | 🔴 Hard
[11-4. Stacks Conditional Innate Skills](https://github.com/Sleys-g/ExtendedDatapacks/wiki/11%E2%80%904.-Stacks-Conditional-Innate-Skills) | 🔴 Hard

## ⚙️ Third-Party
_A hand for those things that lie far from us..._

Compatibility guides and integrations for external mods. These pages explain how to connect and extend third-party.

Topic | Difficulty
-- | --
[[TPC] Combat Evolution](https://github.com/Sleys-g/ExtendedDatapacks/wiki/%5BTPC%5D-Combat-Evolution) | 🟡 Medium
[[TPC] Weapons of Miracle](https://github.com/Sleys-g/ExtendedDatapacks/wiki/%5BTPC%5D-Weapons-of-Miracle) | 🟢 Easy

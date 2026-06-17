# Welcome to the Extended Datapacks (EDP) Wiki! ⚔️

**Extended Datapacks** is a powerful extension framework for **Epic Fight Mod**. It empowers datapack, resourcepack & registry (Data-Driven) for creators to implement advanced combat mechanics, custom visual effects, and intricate logic systems via JSON configurations.

---

## 📌 Requirements

To use this mod, ensure you have the following dependencies installed:

| Dependency | Versions Compatibility | Notes |
| :--- | :--- | :--- |
| **Epic Fight Mod** | Required (All versions) | * |
| **Lazy Utilities** | Required **(Pre v2.0)** | Legacy helper library. |
| **SL Library / SLM** | Required **(Post v2.0)** | Modern integration split (Epic Fight & Shaders modules). |
| **Weapons Of Miracle** | Optional | Unlocks Passive Skills & Innate Skills Utilities. |
| **Combat Evolution** | Optional | Unlocks Json Execution Animation Registry. |

---

## 🧭 Project Roadmap

Take a look at what is currently implemented and what is coming next!

- [x] **Innate Skills v2.1** (Simple, Conditional, and Holdable via JSON)
- [x] **Combat Evolution Executions** (1.20.1 Integration)
- [ ] **Rework for Item & Shader Config v2.2** ⚙️ *In Progress*
  - [x] Centralized Item Configuration 🛠️
  - [ ] Sealed Records for Shader config (Easier integration!) ❌
  - [ ] New Filters: CRT, Glow, Bi-Color Overlay, Colored Impact Frame & Sharpen ❌

- [ ] **Future Ideas** 💡
  - [ ] Time Innate Skills & Conditional Holdable Innate Skills
  - [ ] Camera Packet on Animations (1.20.1)
  - [ ] Skill Books (Dodge / Guard / General)

---

## 📖 Wiki Navigation

Select a topic to start building:
* 🔹 **[Skill Datakeys](Core:-Skill-Datakeys)**: Learn JSON conditional logic and comparators.
* 🔹 **[Combat Mechanics](Core:-Combat-Mechanics)**: Implement Passives, Charged Attacks, and Camera Zoom fixes.
* 🔹 **[Visuals & Custom Models](Visuals:-Trails,-Models-&-Overlays)**: Configure Trails, Models, and Overlays per Combat Style.
* 🔹 **[ShaderFX System](Advanced:-ShaderFX)**: Run post-processing effects natively from datapacks.
* 🔹 **[Skill Builder Extensions](Advanced:-Skill-Builder-Extensions)**: Register Custom Weapon Categories and Guard animations.
* 🔹 **[Innate Skills & Addons](Advanced:-Innate-Skills-&-Third-Party)**: Create custom data-driven abilities and execution moves.

💡 *Pro-Tip:* When naming your custom JSON files, we highly recommend following this standard format: `yourname_function_complement.json`.
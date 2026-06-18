Inject custom weapon categories into existing Epic Fight Passive Skills.

---
## 📁 File Locations & Loading Methods

Depending on whether you want users to be able to modify categories locally or bundle them inside your mod/resource pack, choose one of the following paths:

## ⚙️ Option A: Local Config Folder
Use this path if you want the setup to be easily accessible/editable by servers or pack devs.
* **Path:** `.minecraft/config/epicfight_edp/skill_builder/passive_skills/*.json`

## 📦 Option B: In-Jar (Bundled Data-Driven)
Use this path to ship categories natively pre-configured inside your mod jar file or data-driven setup.
* **Path:** `./data_driven/<mod_id>/skill_builder/passive_skills/*.json`

---

## 📄 JSON Structure & Schema
```json
{
  "skill_builder": [
    {
      "skill_id": "epicfight:emergency_escape",
      "category": "tachi"
    },
    {
      "skill_id": "epicfight:emergency_escape",
      "category": "greatsword"
    }
  ]
}
```

## 📋 Parameters & Field Definitions

| Field | Type | Description |
| :--- | :--- | :--- |
| `skill_builder` | Array | Root array storing all passive skill entry objects. |
| `skill_id` | String | The Epic Fight Skill registry ID. *(Must support weapon available categories)*. |
| `category` | String | The target weapon category to append to the skill. |

> ⚠️ **CRITICAL RULES:**
> * **No Override Support:** This system does **NOT** allow overrides. You cannot redefine an entry once set.
> * **Compatibility:** The target skill must internally contain a field for storing weapon categories. If the skill does not support `Weapon Available Category`, this system will do nothing.
> * Multiple Passive Skills can safely declare and target the same category.

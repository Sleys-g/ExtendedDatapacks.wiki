Inject custom weapon categories into existing Epic Fight Passive Skills.

---

### 📁 Path
* Config Folder: `.minecraft/config/epicfight_edp/skill_builder/passive_skills/*.json`
* In-Jar Folder: `./data_driven/<mod_id>/skill_builder/passive_skills/*.json`

---

### 📄 JSON Structure & Schema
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

### 📋 Parameters & Field Definitions

| Field | Type | Description |
| :--- | :--- | :--- |
| `skill_builder` | Array | Root array storing all passive skill entry objects. |
| `skill_id` | String | The Epic Fight Skill registry ID. *(Must support weapon available categories)*. |
| `category` | String | The target weapon category to append to the skill. |

> ⚠️ **CRITICAL RULES:**
> * **No Override Support:** This system does **NOT** allow overrides. You cannot redefine an entry once set.
> * **Compatibility:** The target skill must internally contain a field for storing weapon categories. If the skill does not support `Weapon Available Category`, this system will do nothing.
> * Multiple Passive Skills can safely declare and target the same category.

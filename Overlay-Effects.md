The **Overlay Effects** allows you to add an overlay based on the player's current combat state, whether based on their style, ability, or animation.

> 💡 **What's New in v2.2:** The old overlay system was, to say the least, unintuitive and not very useful. In the past, you could only trigger an overlay based on the current animation style. However, now skills and animations are allowed!

## 📁 File Location & Naming
Place your configuration files inside your resource pack or mod assets at:  
`assets/<any_modid>/overlay_packet/*.json`

## 📄 File Structure & Schema
Field | Description | Valid Options
-- | -- | --
category | Target weapon category (Required). | e.g., epicfight:sword
trigger_item| Targeted item id. Defaults to all if missing. | "all" or "modid:item_id"
activation_type | The root gameplay trigger context. | "Skill", "Style", "Animation"
effect | The effect in question with its respective data. | Overlay Entry

---

## 🔄 Matrix (Valid Pairings)
* Skill ➡️ When a skill is active, primarily of the time type for Weapon Innate (Like Longsword).
* Style ➡️ As long as the configured style is the same as the one that holds the item.
* Animation ➡️ At the moment an animation is executed.

---

## 🔗 Config Matrix (Valid Pairings)
* overlay_times ➡️ They determine the temporary configuration of the effect; for OneShot effects, a hold_time must be declared; for Skill or Style effects, it is not necessary.
* overlay_path➡️ relevant settings, such as animation size (if applicable), alpha, and path

---

## 📄 JSON Structure & Schema | Animated Overlay
In this example, we combine the special attacks of a weapon that implements the Solar Passive, and each special attack executes an overlay at the same time.

```json
{
  "overlay_packet": [
    {
      "category": "greatsword",
      "trigger_item": "simplyswords:brimstone_claymore",
      "activation_type": "animation",
      "effect": {
        "animation": "cataclysmic_arsenal:biped/skill/solar_auto_1_polvora",
        "elapse": 0.4,
        "overlay_times": {
          "time_in": 9,
          "time_hold": 5,
          "time_out": 8
        },
        "overlay_path": {
          "size": 150,
          "fps": 20,
          "alpha": 100,
          "path": "cataclysmic_arsenal:overlays/firelay/morningstar_*.png"
        }
      }
    },
    {
      "category": "greatsword",
      "trigger_item": "simplyswords:brimstone_claymore",
      "activation_type": "animation",
      "effect": {
        "animation": "cataclysmic_arsenal:biped/skill/solar_auto_2_polvora",
        "elapse": 0.4,
        "overlay_times": {
          "time_in": 9,
          "time_hold": 5,
          "time_out": 10
        },
        "overlay_path": {
          "size": 150,
          "fps": 20,
          "alpha": 100,
          "path": "cataclysmic_arsenal:overlays/firelay/morningstar_*.png"
        }
      }
    },
    {
      "category": "greatsword",
      "trigger_item": "simplyswords:brimstone_claymore",
      "activation_type": "animation",
      "effect": {
        "animation": "cataclysmic_arsenal:biped/skill/solar_auto_3_polvora",
        "elapse": 0.4,
        "overlay_times": {
          "time_in": 9,
          "time_hold": 5,
          "time_out": 8
        },
        "overlay_path": {
          "size": 150,
          "fps": 20,
          "alpha": 100,
          "path": "cataclysmic_arsenal:overlays/firelay/morningstar_*.png"
        }
      }
    },
    {
      "category": "greatsword",
      "trigger_item": "simplyswords:brimstone_claymore",
      "activation_type": "animation",
      "effect": {
        "animation": "cataclysmic_arsenal:biped/skill/solar_auto_4_polvora",
        "elapse": 0.4,
        "overlay_times": {
          "time_in": 9,
          "time_hold": 5,
          "time_out": 8
        },
        "overlay_path": {
          "size": 150,
          "fps": 20,
          "alpha": 100,
          "path": "cataclysmic_arsenal:overlays/firelay/morningstar_*.png"
        }
      }
    },
    {
      "category": "greatsword",
      "trigger_item": "simplyswords:brimstone_claymore",
      "activation_type": "animation",
      "effect": {
        "animation": "cataclysmic_arsenal:biped/combat/solar_obscuridad_auto_3_a",
        "elapse": 0.2,
        "overlay_times": {
          "time_in": 10,
          "time_hold": 17,
          "time_out": 10
        },
        "overlay_path": {
          "size": 150,
          "fps": 20,
          "alpha": 100,
          "path": "cataclysmic_arsenal:overlays/firelay/inner_morningstar_*.png"
        }
      }
    },
    {
      "category": "greatsword",
      "trigger_item": "simplyswords:brimstone_claymore",
      "activation_type": "animation",
      "effect": {
        "animation": "cataclysmic_arsenal:biped/skill/solar_brasero",
        "elapse": 0.4,
        "overlay_times": {
          "time_in": 10,
          "time_hold": 17,
          "time_out": 10
        },
        "overlay_path": {
          "size": 150,
          "fps": 20,
          "alpha": 100,
          "path": "cataclysmic_arsenal:overlays/firelay/inner_morningstar_*.png"
        }
      }
    },
    {
      "category": "greatsword",
      "trigger_item": "simplyswords:brimstone_claymore",
      "activation_type": "animation",
      "effect": {
        "animation": "cataclysmic_arsenal:biped/skill/solar_brasero_crematorio",
        "elapse": 0.3,
        "overlay_times": {
          "time_in": 10,
          "time_hold": 9,
          "time_out": 100
        },
        "overlay_path": {
          "size": 150,
          "fps": 20,
          "alpha": 100,
          "path": "cataclysmic_arsenal:overlays/firelay/inner_morningstar_*.png"
        }
      }
    },
    {
      "category": "greatsword",
      "trigger_item": "simplyswords:brimstone_claymore",
      "activation_type": "animation",
      "effect": {
        "animation": "cataclysmic_arsenal:biped/skill/solar_brasero_infierno",
        "elapse": 0.3,
        "overlay_times": {
          "time_in": 10,
          "time_hold": 9,
          "time_out": 100
        },
        "overlay_path": {
          "size": 150,
          "fps": 20,
          "alpha": 100,
          "path": "cataclysmic_arsenal:overlays/firelay/inner_morningstar_*.png"
        }
      }
    }
  ]
}

```


## 🎥 In-Game Showcase


https://github.com/user-attachments/assets/216da82c-a8ca-46fe-87f4-4711a373ce66


---

## 📄 JSON Structure & Schema | Static Overlay
Additionally, it is possible to use non-animated overlays, as it is not mandatory; here is an example: instead of running an array of files, we only run a single texture file.


```json
{
  "overlay_packet": [
    {
      "category": "uchigatana",
      "trigger_item": "epicfight:uchigatana",
      "activation_type": "animation",
      "effect": {
        "animation": "epicfight:biped/skill/battojutsu_dash",
        "elapse": 0.5,
        "overlay_times": {
          "time_in": 9,
          "time_hold": 5,
          "time_out": 8
        },
        "overlay_path": {
          "alpha": 100,
          "path": "epicfight:overlays/firelay/morningstar_50.png"
        }
      }
    }
  ]
}
```

## 🎥 In-Game Showcase



https://github.com/user-attachments/assets/02874026-390f-414c-9fb0-99d6b429072e

---

## ⚠️ Important
Avoid these mistakes when working with overlays!

* The size MUST match the number of images available for animation. 
* The FPS CANNOT EXCEED the level's evaluation threshold! (CAP: 20 FPS).
* The system counts from 1 -> Size, not from 0, and the asterisk (*) must correspond to the number in your image set. Additionally, the notation is straightforward: 0 -> 1 -> 10 -> 11 -> 100, etc.
* IT IS NOT COMPATIBLE WITH 000 -> 001 -> 010 -> 11 -> 100!...

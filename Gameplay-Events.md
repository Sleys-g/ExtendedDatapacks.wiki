Gameplay Events are the category of animation event, they cover combat and utility effects: laser-style damage, chaining into other animations, granting invulnerability, and running commands.
 
Like every animation event, each entry is wrapped in the same generic shape (`type`, `side`, `start`/`process`, `params`) — see [[Animation Events]] for that wrapper. This page only covers what goes inside `params` for each event `type`.
 
---
 
## Play Animation — `play_animation`
 
Chains into another animation.
 
Field | Type | Description
-- | -- | --
`animation` | Resource Location | The animation to play next.
`transition_time` | Float | Blend time into the new animation.
 
---
 
## Command Payload — `command_payload`
 
Runs a command using the entity as its execution context.
 
Field | Type | Description
-- | -- | --
`command` | String | The command to execute, with the entity as context.
 
---
 
## Invulnerability — `invulnerability`
 
Grants the caster temporary invulnerability.
 
Field | Type | Description
-- | -- | --
`invulnerability_ticks` | Integer | How long the invulnerability lasts, in ticks.
 
---
 
## Laser Target Damage — `laser_target_damage`
 
Fires a laser from the caster's center to its current target, dealing damage.
 
Field | Type | Description
-- | -- | --
`damage` | Number | Damage dealt by the laser.
 
```json
"on_process_events": [
  {
    "process": "on_begin",
    "type": "laser_target_damage",
    "side": "both",
    "params": {
      "damage": 20
    }
  }
]
```
 
---

## 🎥 In-Game Showcase

https://github.com/user-attachments/assets/d483b1cc-97de-4fe8-ab4a-2871d4088646

---
 
## Laser Vertical Target Damage — `laser_vertical_target_damage`
 
Vertical parallel of `laser_target_damage`, same params (`damage`). Instead of a horizontal beam to the target, a laser rises from the ground to the sky when a target exists.
 
---
 
## Laser Joint Target Damage — `laser_joint_target_damage`
 
Fires a laser from a specified joint on the caster to its target, dealing damage.
 
Field | Type | Description
-- | -- | --
`damage` | Number | Damage dealt by the laser.
`joint` | String | The armature joint the laser originates from.
`pose_time` | Float | Pose timing used to position the joint when the laser fires.
 
```json
"on_process_events": [
  {
    "process": "on_begin",
    "type": "laser_joint_target_damage",
    "side": "both",
    "params": {
      "damage": 20,
      "joint": "Tool_R",
      "pose_time": 0
    }
  }
]
```

---

## 🎥 In-Game Showcase

https://github.com/user-attachments/assets/5e68932d-f3a7-4407-bc1c-c71ecc660363

---
 
## Laser Joint Vertical Damage — `laser_joint_vertical_damage`
 
Vertical parallel of `laser_joint_target_damage`, same params (`damage`, `joint`, `pose_time`). Instead of a horizontal beam from the joint, a laser rises from the ground to the sky.
 
---
 
## Laser Vertical Damage — `laser_vertical_damage`
 
Vertical parallel of `laser_target_damage`, same params (`damage`). Rises from the ground to the sky rather than beaming horizontally.
 
---
 
## Laser Line World Damage — `laser_line_world_damage`
 
Draws a straight laser line from the caster out to a set range, dealing damage along it, doesn't require a target.
 
Field | Type | Description
-- | -- | --
`damage` | Number | Damage dealt by the laser.
`range` | Number | How far the line extends from the caster.
 
```json
"on_process_events": [
  {
    "process": "on_begin",
    "type": "laser_line_world_damage",
    "side": "both",
    "params": {
      "damage": 20,
      "range": 20
    }
  }
]
```
 
---

## 🎥 In-Game Showcase

https://github.com/user-attachments/assets/ee0159ed-f7e6-4e74-8477-b00862547640

---
 
## Laser Floor World Damage — `laser_floor_world_damage`
 
Spawns several lasers at random positions around the world, rising from the ground to the sky, each dealing damage, doesn't require a target.
 
Field | Type | Description
-- | -- | --
`damage` | Number | Damage dealt by each laser.
`radius` | Number | Radius around the caster the lasers can spawn within.
`count` | Integer | How many lasers spawn.
 
```json
"on_process_events": [
  {
    "process": "on_begin",
    "type": "laser_floor_world_damage",
    "side": "both",
    "params": {
      "damage": 20,
      "radius": 20,
      "count": 30
    }
  }
]
```

---

## 🎥 In-Game Showcase 

https://github.com/user-attachments/assets/10bceb4e-dd59-4cc1-871f-5d5688498595

---
 
## ⚠️ Notes
- The `laser_*` family splits along two axes: **horizontal vs. vertical** and **anchored vs. world**.
- Every vertical variant (`laser_vertical_target_damage`, `laser_joint_vertical_damage`, `laser_vertical_damage`) reuses the exact same `params` as its horizontal counterpart, only the "shape" of the laser changes.
- `laser_line_world_damage` and `laser_floor_world_damage` are the two world-anchored variants — neither depends on the caster having a target.
Gameplay Events allow animations to interact with the world, entities, and combat mechanics.

Unlike Basic Events, these events have direct gameplay consequences such as moving entities, spawning projectiles, summoning creatures, or invoking lightning attacks.

---

## Available Events
Event | Description | Side
-- | -- | --
translate | Moves the animated entity by a relative offset. | Client
teleport | Instantly teleports the animated entity. | Server
thunder | Performs a lightning-based attack using the animation's attack data. | Server
shoot_projectile (Beta) | Fires a projectile from a model joint. | Server
summon_owned_entity (Beta) | Spawns owned entities targeting nearby enemies. | Server

---

## Translate
Moves the animated entity by a relative offset.

Unlike `teleport`, this performs a normal movement using Minecraft's movement system (MoverType.SELF), allowing collisions and other movement logic to be respected.

### Example
```json
{
  "type": "epicfight_edp:translate",
  "side": "client",
  "start": 0.15,
  "params": {
    "position": [0.0, 0.0, 0.75]
  }
}
```

### Notes
- Executes only on the Client.
- Uses normal entity movement.
- Relative to the entity's current position.

---

## Teleport 

Instantly changes the entity's position.

Several teleport modes are available depending on how the destination should be computed.

### Parameters
Field | Type | Description
-- | -- | --
offset | Vec3 | Position offset.
mode | TeleportMode | Teleport behavior.

### Teleport Modes
Mode | Description
-- | --
LOCAL | Offset is interpreted in the entity's local space.
WORLD | Offset is applied directly in world coordinates.
TARGET | Teleports relative to the current attack target.
TARGET_FRONT | Places the entity in front of the target.
TARGET_BEHIND | Places the entity behind the target.
GROUND | Moves horizontally, then snaps to the terrain height.

### Example
```json
{
  "type": "epicfight_edp:teleport",
  "side": "server",
  "start": 0.35,
  "params": {
    "mode": "TARGET_BEHIND",
    "offset": [0.0, 0.0, 1.5]
  }
}
```

### Notes
- Executes only on the Server.
- Target-based modes require a valid attack target.
- GROUND automatically finds the terrain using the motion-blocking heightmap.

---

## Thunder 
Executes a lightning-based attack using the animation's attack phase.
The event extracts attack properties directly from the associated AttackAnimation, including damage modifiers and maximum strikes.
Nearby hostile entities are struck by visual lightning while receiving Epic Fight damage.

### Parameters
This event has no parameters.

### Example
```json
{
  "type": "epicfight_edp:thunder",
  "side": "server",
  "start": 0.6
}
```

## Notes
- Executes only on the Server.
- Must be used inside an AttackAnimation.
- Damage is computed using the animation's attack phase.
- Applies Epic Fight damage rather than vanilla lightning damage.
- Lightning bolts are visual-only.

---

## Shoot projectile (Beta)
Spawns a projectile from a joint of the animation's armature.

This event allows datapacks to fire any registered projectile entity while fully controlling its direction, speed, gravity, and damage.

### Parameters
Field | Type | Description
-- | -- | --
entity_type | ResourceLocation | Projectile entity type.
joint | String | Joint used as spawn position.
pose_time | float | Animation pose sampled for the joint transform.
offset | Vec3 | Additional spawn offset.
direction | ProjectileDirection | Direction mode.
speed | double | Projectile speed.
inaccuracy | float | Vanilla projectile spread.
damage | float | Base arrow damage.
gravity | boolean | Enables gravity.
piercing | boolean | Enables arrow piercing.

### Direction Modes
Mode | Description
-- | --
LOOK | Uses the caster's look direction.
TARGET | Shoots directly toward the current target.
HOMING | Predicts target movement before firing.
FORWARD_FLAT | Horizontal forward direction.

### Example
```json
{
  "type": "epicfight_edp:shoot_projectile",
  "side": "server",
  "start": 0.45,
  "params": {
    "entity_type": "minecraft:arrow",
    "joint": "Tool_R",
    "pose_time": 0.45,
    "direction": "TARGET",
    "speed": 2.5,
    "inaccuracy": 0.0,
    "damage": 8.0
  }
}
```

### Notes
- Executes only on the Server.
- The entity must extend Projectile.
- Spawn position is calculated from the animation skeleton.
- Currently marked as Beta.

---

## Summon owned entity (Beta)
Spawns an owned entity targeting nearby enemies.
Only entities implementing OwnableEntity are accepted.
The event automatically attempts to assign ownership using supported owner setter methods.

### Parameters
Field | Type | Description
-- | -- | --
entity_type | ResourceLocation | Entity to summon.
target_mode | TargetMode | Target selection strategy.
area | float | Search radius.

### Target Modes
Mode | Description
-- | --
TARGET | Current attack target only + hostile.
TARGET_GROUP | Entities target type + hostile.
ALL_HOSTILE | All hostile entities in range.
ALL | Every valid entity in range.

### Example
```json
{
  "type": "epicfight_edp:summon_owned_entity",
  "side": "server",
  "start": 0.5,
  "params": {
    "entity_type": "wom:ender_hand",
    "target_mode": "TARGET_GROUP",
    "area": 10.0
  }
}
```

### Notes
- Executes only on the Server.
- Only entities implementing OwnableEntity are supported.
- If the gambit (Owner Gambit) fails, the owner cannot be determined and entities may be generated incorrectly.
- Ownership is assigned automatically when possible.
- Spawned mobs automatically target the selected entity.
- Currently marked as Beta.
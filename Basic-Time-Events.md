Basic Events provide generic animation utilities that are commonly used across many animations.

Unlike particle or gameplay events, these events focus on controlling animation flow or executing general-purpose actions.

---

## Available Events
Event | Description | Side
-- | -- | --
play_animation | Starts another Epic Fight animation. | Server
command_payload | Executes a server command. | Server
invulnerability | Grants temporary invulnerability using the built-in effect. | Server

---

## Play Animation
Starts another animation when the event is triggered.

Field | Type | Description
-- | -- | --
animation | ResourceLocation | Animation to play.
transition_time | float | Blend time used when switching to the new animation.

### Example
```json
{
  "type": "epicfight_edp:play_animation",
  "side": "server",
  "start": 0.6,
  "params": {
    "animation": "example_mod:combat/finisher",
    "transition_time": 0.15
  }
}
```

---

## Command Payload
Executes a Minecraft command.

Commands are executed from the animated entity using permission level 4, allowing events to trigger arbitrary server-side behavior.

Field | Type | Description
-- | -- | --
command | String | Command to execute.

### Example
```json
{
  "type": "epicfight_edp:command_payload",
  "side": "server",
  "start": 0.0,
  "params": {
    "command": "particle minecraft:flame ~ ~1 ~ 0.3 0.3 0.3 0.02 20"
  }
}
```

---

## Invulnerability
Applies the built-in Invulnerability effect for a fixed number of ticks.

Field | Type | Description
-- | -- | --
invulnerability_ticks | integer | Duration of the effect in ticks.

### Example
```json
{
  "type": "epicfight_edp:invulnerability",
  "side": "server",
  "start": 0.0,
  "params": {
    "invulnerability_ticks": 20
  }
}
```

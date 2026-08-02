Basic Events provide generic animation utilities that are commonly used across many animations.

Unlike particle or gameplay events, these events focus on controlling animation flow or executing general-purpose actions.

Available Events

---

## Available Events
Event | Description
-- | --
play_animation | Starts another Epic Fight animation.
command_payload | Executes a server command.
invulnerability | Grants temporary invulnerability using the built-in effect.

---

## PLAY_ANIMATION
Starts another animation when the event is triggered.

Field | Type | Description
-- | -- | --
animation | ResourceLocation | Animation to play.
transition_time | float | Blend time used when switching to the new animation.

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

## COMMAND_PAYLOAD
Executes a Minecraft command.

Commands are executed from the animated entity using permission level 4, allowing events to trigger arbitrary server-side behavior.

Field | Type | Description
-- | -- | --
command | String | Command to execute.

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

## INVULNERABILITY
Applies the built-in Invulnerability effect for a fixed number of ticks.

Field | Type | Description
-- | -- | --
invulnerability_ticks | integer | Duration of the effect in ticks.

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

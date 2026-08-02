The Playback Speed system is fully extensible.

Third-party mods may register custom playback speed modifiers, allowing animations to compute their playback speed using arbitrary logic.

Every playback modifier consists of three parts:

- A parameter record.
- A playback modifier type.
- A registry entry.

---

## 🧩 Architecture

```
IPlaySpeedModifierType
            │
            ▼
     paramsCodec()
            │
            ▼
IPlaySpeedModifierParams
            │
            ▼
 modify(...)
            │
            ▼
 Animation Playback Speed
```

> The registry serializes modifier types using [DFU](https://github.com/Mojang/DataFixerUpper) (Codec), while modifier parameters are decoded through the MapCodec supplied by each registered type.

---

## 📦 Step 1 — Create the Parameter Record

Parameter objects contain both:

- The serialized configuration.
- The playback speed logic.

Every parameter record must implement:

```java
IPlaySpeedExternalModifierParams
```

which extends the non-sealed extension point of

```java
IPlaySpeedModifierParams
```

### Example

```java
public record ConstantAnimationSpeed(Float constant) implements IPlaySpeedExternalModifierParams {

    public static final MapCodec<ConstantAnimationSpeed> CODEC =
        RecordCodecBuilder.mapCodec(instance ->
            instance.group(
                Codec.FLOAT.fieldOf("constant")
                    .forGetter(ConstantAnimationSpeed::constant)
            ).apply(instance, ConstantAnimationSpeed::new)
        );

    @Override
    public <T extends DynamicAnimation> float modify(
            T self,
            LivingEntityPatch<?> patch,
            float speed,
            float prevElapsedTime,
            float elapsedTime) {

        return constant;
    }
}
```

The modify() method is invoked every tick while the animation is playing.

---

## 📦 Step 2 — Create the Modifier Type

Playback modifier types expose the codec responsible for decoding their parameter object.

They implement:

```java
IPlaySpeedModifierType
```

### Example

```java
public enum ExamplePlaybackTypes implements IPlaySpeedModifierType {

    CONSTANT(ConstantAnimationSpeed.CODEC);

    private final MapCodec<? extends IPlaySpeedModifierParams> codec;

    ExamplePlaybackTypes(
            MapCodec<? extends IPlaySpeedModifierParams> codec) {
        this.codec = codec;
    }

    @Override
    public MapCodec<? extends IPlaySpeedModifierParams> paramsCodec() {
        return codec;
    }
}
```

---

## 📦 Step 3 — Register the Type
Register your enum during mod initialization.

```java
PlaySpeedModifierTypeRegistry.register(
        MOD_ID,
        ExamplePlaybackTypes.class
);
```

Every enum constant becomes a playback modifier.

The generated identifier follows the format:

```
<modid>:<enum_name>
```

For example:
```
example_mod:constant
```

---

## 📄 Datapack Usage

Once registered, the modifier can immediately be used inside animation JSON.

```json
{
  "play_speed_modifier": {
    "type": "example_mod:constant",
    "params": {
      "constant": 1.5
    }
  }
}
```

The params `object` is automatically decoded using the `MapCodec` returned by the registered playback type.

---

## ⚙️ Registration Lifecycle

Playback modifiers must be registered before this (Extended Datapacks) load.

Attempting to register new playback modifiers after the registry has been consumed will throw an exception.

```
RegistryObjectException
```

This restriction exists because animation codecs have already resolved every available playback type by that point.

---

## 🔄 Serialization

The registry internally uses DFU.

```
Codec<IPlaySpeedModifierType>
```

Each playback type supplies its own

```
MapCodec<? extends IPlaySpeedModifierParams>
```

allowing every modifier to define its own JSON structure independently.

---

## ⚠️ NOTES

- Custom events should implement IPlaySpeedExternalModifierParams instead of IPlaySpeedModifierParams.
- Registration must occur before Extended Datapacks initializes its animation registries.
- Your mod must be loaded before Extended Datapacks if it contributes additional animation events.


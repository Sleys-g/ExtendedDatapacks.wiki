The Animation Time Event system is fully extensible.

Third-party mods may register custom animation events, allowing animations to execute arbitrary logic at specific moments during playback.

Every animation event consists of three parts:

- An event parameter record.
- An event type.
- A registry entry.

---

## 🧩 Architecture

```
IAnimationEventType
          │
          ▼
    paramsCodec()
          │
          ▼
IAnimationEventParams
          │
          ▼
 execute(...)
          │
          ▼
 Animation Timeline
```

> The registry serializes modifier types using [DFU](https://github.com/Mojang/DataFixerUpper) (Codec), while modifier parameters are decoded through the MapCodec supplied by each registered type.

---

## 📦 Step 1 — Create the Event Record

Every event is represented by a parameter record.

The record contains both:

- The serialized configuration.
- The execution logic.

Third-party events must implement

```
IAnimationExternalEventParams
```

which is the non-sealed extension point of
```
IAnimationEventParams
```

### Example

```java
public record ExampleEvent(Float radius, String joint) implements IAnimationExternalEventParams {

    public static final MapCodec<ExampleEvent> CODEC =
        RecordCodecBuilder.mapCodec(instance ->
            instance.group(
                Codec.FLOAT.fieldOf("radius")
                    .forGetter(ExampleEvent::radius),

                Codec.STRING.fieldOf("joint")
                    .forGetter(ExampleEvent::joint)
            ).apply(instance, ExampleEvent::new)
        );

    @Override
    public <T extends StaticAnimation> void execute(
            AssetAccessor<T> accessor,
            LivingEntityPatch<?> patch) {

        // Custom event logic
    }
}
```

The execute() method is invoked automatically whenever the animation reaches the configured event time.

---

## 📦 Step 2 — Create the Event Type

Every event type exposes the codec responsible for decoding its parameter object.

Implement
```
IAnimationEventType
```

### Example

```java
public enum ExampleAnimationEvents
        implements IAnimationEventType {

    EXAMPLE(ExampleEvent.CODEC);

    private final MapCodec<? extends IAnimationEventParams> codec;

    ExampleAnimationEvents(
            MapCodec<? extends IAnimationEventParams> codec) {
        this.codec = codec;
    }

    @Override
    public MapCodec<? extends IAnimationEventParams> paramsCodec() {
        return codec;
    }
}
```

Each enum constant represents one animation event.

---

## 📦 Step 3 — Register the Event Type

Register your enum during mod initialization.
```java
AnimationEventTypeRegistry.register(
        MOD_ID,
        ExampleAnimationEvents.class
);
```

Every enum constant becomes an available animation event.

The generated identifier follows the format
```
<modid>:<enum_name>
```

Example:
```
example_mod:example
```

---

## 📄 Datapack Usage
Once registered, the event can immediately be used inside animation JSON.

```json
{
  "in_time_events": [
    {
      "type": "example_mod:example",
      "side": "server",
      "start": 0.75,
      "params": {
        "radius": 4.0,
        "joint": "Tool_R"
      }
    }
  ]
}
```

The `params` object is automatically decoded using the `MapCodec` supplied by the registered event type.

---

## ⚙️ Registration Lifecycle

Animation events must be registered before Extended Datapacks begins loading animation accessors.

Attempting to register additional events after the registry has been consumed will throw

```
RegistryObjectException
```

This restriction exists because every available animation event is resolved while animation codecs are being initialized.

## 🔄 Serialization

The registry uses DFU.
```
Codec<IAnimationEventType>
```

Every registered event provides its own
```
MapCodec<? extends IAnimationEventParams>
```
allowing each event to define its own JSON structure independently.

---

## ⚠️ Notes
- Custom events should implement IAnimationExternalEventParams instead of IAnimationEventParams.
- Registration must occur before Extended Datapacks initializes its animation registries.
- Your mod must be loaded before Extended Datapacks if it contributes additional animation events.
- Every event implementation is responsible for validating its own execution context (client/server side, entity state, world access, etc.) inside its execute() method.
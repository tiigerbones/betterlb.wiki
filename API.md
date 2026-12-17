# Mob Icon API

Better Locator Bar reads mob portraits from client resources. For a hand-drawn icon, ship a PNG and a JSON file with your mod. For a larger set of mobs or portraits built from entity textures, use the [Java data generator](#java-data-generator) to write the same JSON.

This guide uses a fictional mob registered as `woodlands:mossling`. Replace `woodlands` with your mod ID and `mossling` with your entity’s registry path. For a resource pack that replaces existing portraits, see [Custom icons](Custom-Icons).

## Add a custom mob icon

Place both files in your mod’s resources.

```text
src/main/resources/assets/woodlands/
├── betterlb/
│   └── mob_icons.json
└── textures/gui/mob_icons/
    └── mossling.png
```

Draw a square PNG with a transparent background. Check that the face is recognizable at 8 × 8 pixels, the default display size.

In `assets/woodlands/betterlb/mob_icons.json`, add an entry to the `heads` array for each mob.

```json
{
  "heads": [
    {
      "id": "woodlands:mossling",
      "icon": "woodlands:textures/gui/mob_icons/mossling.png"
    }
  ]
}
```

- **id** is the registered entity ID, including the namespace for a modded mob.
- **icon** is a resource location. Include `textures/` and the `.png` extension. The namespace selects the folder under `assets/`.
- **name** is an optional translation key for the icon picker. This example defaults to `entity.woodlands.mossling`.

Package the files with your mod. This approach needs no Java registration or dependency on Better Locator Bar. The client running Better Locator Bar discovers the file when it loads resources.

## Java data generator

Use this approach if your project already generates client resources. Make the matching Better Locator Bar API available to your data generator at compile time and when running datagen. Keep this provider in your datagen code if the integration is optional.

```java
import com.enchantedwisp.betterlb.api.icon.MobIconProvider;
import net.minecraft.data.PackOutput;

public final class WoodlandMobIcons extends MobIconProvider {
    public WoodlandMobIcons(PackOutput output) {
        super(output, "woodlands");
    }

    @Override
    protected void addIcons() {
        entry("mossling")
            .icon("woodlands:textures/gui/mob_icons/mossling.png");
    }
}
```

The namespace passed to `super` determines the output folder. Here, `entry("mossling")` and `entry("woodlands:mossling")` refer to the same mob. You can also pass a registered `EntityType<?>` to `entry`.

### Register the provider

Choose the snippet for your loader and Minecraft version. These examples follow Better Locator Bar 0.1.0’s own client data generators.

**Fabric** — Inside `onInitializeDataGenerator`, use the pack returned by `generator.createPack()`.

```java
pack.addProvider((FabricDataGenerator.Pack.Factory<WoodlandMobIcons>) WoodlandMobIcons::new);
```

**NeoForge** — Inside the `GatherDataEvent.Client` handler, use the call for your target version.

```java
// 26.4
event.addProvider(WoodlandMobIcons::new);
```

```java
// 26.3 and 1.21.11
event.createProvider(WoodlandMobIcons::new);
```

**Forge 1.20.1** — Inside the `GatherDataEvent` handler, register the provider for client resources.

```java
var generator = event.getGenerator();
generator.addProvider(event.includeClient(),
    new WoodlandMobIcons(generator.getPackOutput()));
```

Run your project’s client datagen task. Check the generated resources for `assets/woodlands/betterlb/mob_icons.json` and include that output in your JAR alongside the PNG. Keep one copy of this JSON path in the finished JAR. The provider writes the definition only, so supply the artwork yourself.

## Build a portrait from an entity texture

If the head is a cube, you can reuse its texture. Replace the entry inside `addIcons()` with the following example for an 8 × 8 × 8 head on a 64 × 32 texture.

```java
entry("mossling")
    .textures("woodlands:textures/entity/mossling.png")
    .size(64, 32)
    .cube(0, 0, -4, -8, -4, 8, 8, 8);
```

Copy the dimensions from your model’s texture declaration. The first two arguments to `cube` are the texture offsets from `texOffs(u, v)`. The next six are the position and dimensions from `addBox(x, y, z, width, height, depth)`.

Use `offset(x, y, z)` before a cube for its absolute part offset, including parent offsets. Add another cube for a muzzle or use `layer(u, v, width, height, x, y)` to place a flat texture region. A supplied `icon` PNG takes priority over the generated view.

See [ExampleMobIcons.java](https://github.com/tiigerbones/betterlb/blob/master/src/client/java/com/enchantedwisp/betterlb/client/datagen/ExampleMobIcons.java) for multiple cubes, babies, and variants. The [API source](https://github.com/tiigerbones/betterlb/tree/master/src/main/java/com/enchantedwisp/betterlb/api/icon) lists the available methods.

## Check the result

1. Load the mod and Better Locator Bar on the client. Open the waypoint icon picker and look under **Mobs** for the new portrait.
2. In [Client → Entities](Configuration#players-and-mobs), enable the mob’s group and its head display. Check the filter and range.
3. Face the mob in game. If it still appears as a dot, compare the registry ID and PNG path with the files inside the JAR. Check `logs/latest.log` for errors while loading portraits.
4. If a different image appears, check enabled resource packs. Better Locator Bar loads `assets/betterlb/waypoint_heads.json` after mod definitions, so a pack can override individual entries.

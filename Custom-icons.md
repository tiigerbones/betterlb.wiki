# Custom icons

You can add waypoint symbols and replace mob portraits with a resource pack. Start with a working resource pack for your Minecraft version. The paths below are relative to the folder containing `pack.mcmeta`.

Adding support for your own mod? See the [Mob Icon API](API) for a complete example using a custom entity ID.

## Add a waypoint icon

1. Save a square PNG with a transparent background at `assets/myicons/textures/gui/waypoint_icons/mine_entrance.png`.
2. Enable the pack in **Options → Resource Packs**.
3. Open the [Waypoint Manager](Waypoints), edit a local waypoint, and open **Icon → Icons**.
4. Choose the new symbol and save the waypoint.

## Replace the creeper portrait example

Save your artwork at `assets/myicons/textures/gui/mob_icons/creeper.png`. Create `assets/betterlb/waypoint_heads.json` with this content.

```json
{
  "heads": [
    {
      "id": "creeper",
      "icon": "myicons:textures/gui/mob_icons/creeper.png"
    }
  ]
}
```

Reload the pack. Under **Client → Entities**, enable **Show Hostile Mobs** and **Hostile Mob Heads**. Check that the [mob filter](Configuration#players-and-mobs) allows creepers.

The example uses `myicons` as the pack namespace. If you change it, update both the folder and the texture reference. For more advanced portraits, see the [built-in head definitions](https://github.com/tiigerbones/betterlb/blob/master/src/main/resources/assets/betterlb/waypoint_heads.json).

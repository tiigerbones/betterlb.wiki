# Configuration

[General](#general) · [Bar](#bar) · [Players and mobs](#players-and-mobs) · [Waypoints](#waypoints) · [Server settings](#server-settings)

Open **Mods → Better Locator Bar** and choose the configuration button. On Fabric, install **Mod Menu** for this screen. **Apply** saves changes across all pages. **Reset** restores the unlocked settings on the current page.

Client settings affect your display. To edit them by hand, close the game and open `config/betterlb-client.json5`. The tables below use the defaults for Better Locator Bar 0.1.0.

## General

Under **Client → General**, switch **Enabled** off to hide the bar. It starts enabled. You can also [assign shortcuts](Getting-Started#assign-shortcuts) to toggle the bar or cycle positions.

| Bar Position | Where it appears |
| --- | --- |
| Top | At the top of the screen, the default position. |
| Bottom | Above the survival HUD, leaving the XP bar in place. |
| Vanilla | In the XP slot. The locator bar hides when empty and always uses Compact style. |

For **Top** and **Bottom**, choose **Compass** (default) for a direction scale or **Compact** for a thin strip of markers. Switch out of **Vanilla** to unlock **Bar Style**.

## Bar

Under **Client → Bar**, change how much of the world the bar covers and how it displays markers.

| Option | Default | What it changes |
| --- | --- | --- |
| Bar Width | 182 px | Set the width from 80 to 400 pixels. |
| Field of View | 120° | Choose 40°–360°. A smaller angle spreads markers apart. A larger angle shows more directions. |
| Background Opacity | 0.5 | Set the background from transparent (0) to fully visible (1). |
| Show Directions | On | Display compass points such as N and NE. |
| Show Heading | Off | Show your direction and angle when no marker is in focus. |
| Show Labels | On | Show the name and distance of the marker closest to where you’re looking. |
| Show Elevation Arrows | On | Point up or down for targets at least four blocks above or below you. |
| Head Size | Medium | Set player and mob portraits to Small (6 px), Medium (8 px), or Large (12 px). |
| Waypoint Icon Size | Medium | Choose a separate size for waypoint icons, including Xaero’s markers. |
| Dots Shrink With Distance | On | Make distant dots smaller. |
| Heads Fade With Distance | On | Fade distant mob heads so nearby mobs stand out. |

## Players and mobs

Open **Better Locator Bar → Entities** to choose which groups appear. Each group has its own range and display options.

| Group | Visible by default | Starting range | Default marker |
| --- | --- | --- | --- |
| Other players | Yes | No extra client limit | Face |
| Your tamed animals | Yes | 64 blocks | Mob head |
| Hostile mobs | No | 24 blocks | Dot |
| Passive mobs | No | 24 blocks | Mob head |

Players can be tracked up to a configured limit of 1,024 blocks, or you can set **Player Range** to `0` to remove the client limit. Distance still depends on [server rules and available tracking data](#server-settings). Mob ranges go from 0 to 256 blocks and only cover entities loaded on your client.

### Show only creepers

1. Under **Hostile Mobs**, turn on **Show Hostile Mobs**.
2. Set **Filter Mode** to **Whitelist** and open the mob list.
3. Search for **Creeper** and select it. Clear any other selections.
4. Turn on **Hostile Mob Heads** if you want a face instead of a dot. Choose **Apply**.

To hide creepers while keeping other hostile mobs visible, switch to **Blacklist**. The selected list stays the same. An empty whitelist hides the entire group.

Passive mobs have a separate filter. Your own pets use **Tamed Animals** even when passive mobs are hidden.

### Recognize individual targets

Enable **Player Heads** and **Player Helmets** to see helmets on nearby players. **Colored Outlines** adds a border to help distinguish markers.

Enable **Tamed Animal Heads** and **Pet Collars** to see dyed collars on cats and wolves. Equipment options vary by version. On 1.20.1, **Horse Armor** covers horses. Mobs without a usable portrait appear as dots.

Helmets, collars, armor, and colored outlines start off. Each mob filter starts in **Blacklist** mode with an empty list.

## Waypoints

Open **Client → Waypoints** while in a world to access the [Waypoint Manager](Waypoints).

| Option | Default | What it changes |
| --- | --- | --- |
| Enable Waypoints | On | Show waypoints and eligible held-map targets on the bar. |
| Prefer Own Waypoints | On | Use Better Locator Bar’s local waypoints. Turn off to display Xaero’s active set when available. |
| Waypoint Range | 0 | Zero means unlimited. Set a limit from 1 to 10,000 blocks. |
| Create Death Waypoint | On | Mark your latest death with a skull and keep earlier death locations. |
| Remove Death Waypoint on Arrival | On | Clear the enabled latest death marker within three blocks in the same dimension. |

With Xaero’s Minimap installed, turn off **Prefer Own Waypoints** and select **Apply**. The bar uses Xaero’s active waypoint set. The manager is read-only in this mode, so make changes in Xaero’s Minimap.

Local death tracking and automatic cleanup pause while Xaero’s set is active. Turn **Prefer Own Waypoints** back on to return to your own markers. Without Xaero’s Minimap, local waypoints stay active.

## Server settings

Install Better Locator Bar on the server to share tracking rules with clients running the mod. Players need the client mod to see the custom bar.

In singleplayer, open **Better Locator Bar Settings → Server**. On a dedicated server, start once with the matching mod and loader dependencies installed, stop the server, edit `config/betterlb-server.json5`, and start it again. Players connected to a remote server can’t change its rules through their settings screen.

| Setting | Default | Effect |
| --- | --- | --- |
| `requireCompass` | `false` | Require a compass or recovery compass in the player’s inventory to see the bar. |
| `allowPlayerTracking` | `true` | Allow other players to appear on the bar. Turn off to hide player markers while keeping other categories available. |
| `respectStealth` | `true` | Hide sneaking, invisible, and spectating players from tracking. |
| `maxPlayerRange` | `0` | Cap player tracking at 1–1,024 blocks. Zero removes the server cap. |

**Keep Compass on Death** (`keepCompassOnDeath`, off by default) has no gameplay effect in 0.1.0. The setting stores a preference only.

### Example for a survival server

To require a compass and limit player tracking to 128 blocks, change these entries in the existing file.

```json
{
  "requireCompass": true,
  "allowPlayerTracking": true,
  "respectStealth": true,
  "maxPlayerRange": 128
}
```

A player with **Player Range** set to 64 still sees players only within 64 blocks. A player using `0` or 256 gets the server limit of 128 blocks.

### Tracking beyond view distance

On **1.20.1**, tracking players beyond view distance requires Better Locator Bar on the server. On **1.21.11, 26.3, and 26.4**, the mod can use Minecraft’s locator data for distant players. A direction-only signal has no measurable distance, so a finite player range filters it out.

Removing a range limit doesn’t reveal players the server hasn’t sent information about. Nearby mobs and pets still depend on the entities loaded by the client.

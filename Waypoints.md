# Waypoints

Save places you want to find again, from a Nether portal to the entrance of a cave. Better Locator Bar keeps local waypoints separately for each world or server.

## Save a location

Use **Add Waypoint Here** for a quick marker at your feet. To enter coordinates from a friend, join the right dimension and follow these steps.

1. Open **Client → Waypoints → Waypoint Manager** or use the [manager shortcut](Home).
2. Select **Add**, give the waypoint a name, and enter whole numbers for **X**, **Y**, and **Z**. **Use My Position** fills in your current location.
3. Choose a color and an icon. Browse **Icons**, **Maps**, **Mobs**, or **Players**, or choose **Use Dot**.
4. Select **Save**. Turn toward the marker to see its name and distance.

Use the dimension filter and sort by **Name**, **Distance**, or **Date Added** to find a location later. Switch **Shown** to **Hidden** to keep a waypoint without displaying it. Use **Edit** to change its details or **Delete** to remove it.

The manager can list other dimensions, but the bar shows markers for your current dimension.

## Find your latest death

**Create Death Waypoint** adds a skull named **Latest Death**. If you die again, the previous location stays in the manager as **Old Death** unless you renamed it.

By default, returning within three blocks of the latest marker clears it. Older markers stay in the manager. See [Waypoint settings](Configuration#waypoints) to keep the latest marker or switch to Xaero’s Minimap.

## Follow a map

With waypoints enabled, hold a map in either hand. The bar can show map targets that have world coordinates and fall within your waypoint range. Moving player icons on the map don’t become saved waypoints.

## Back up your locations

Close Minecraft and copy `config/betterlb/waypoints/` from your instance. The local files are tied to the world folder name or server address. If either changes, check your backup before assuming your waypoints are gone.

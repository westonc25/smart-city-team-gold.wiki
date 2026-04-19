# Navigating the Map

**Author(s):** Derrick Stewart, Nick Kooshki

This page covers the tasks a user performs on the map: viewing their current location, searching for a destination, getting a route, and clearing or recentering the view. For the layout and controls referenced below, see the [Map Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Map-Screen) interface page.

---

## Overview

The Map tab is the default screen after login. It uses Mapbox for rendering and routing, and `expo-location` for the device GPS. The map always centers on the user's live location when first opened, and a persistent search bar sits at the top of the screen for finding destinations.

---

## Task 1 — View Your Current Location

**Interface:** [Map Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Map-Screen)

1. Tap the **Map** tab in the bottom navigation bar.
2. The first time the app is opened, it requests location permission.
    - Tap **Allow While Using App** to let the map show your live location.
    - If permission is denied, the map opens at a default city view and a notice is shown.
3. Once permission is granted, a blue location dot appears on the map at your current position.
4. If you pan away from your location, tap the **Recenter** button (bottom-right corner) to snap the map back to you.

---

## Task 2 — Search for a Place

**Interface:** [Map Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Map-Screen) — search bar

1. On the [Map Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Map-Screen), tap the **Search places…** field at the top.
2. Type a place name, business name, or address (for example, *Pizza*, *Starbucks*, *123 Main St*).
3. Results appear ranked by proximity to your current location.
4. Tap a result to drop a pin on the map at that location and center the view on it.
5. To clear the search, tap the **✕** icon inside the search bar.

> **Tip:** Searches work best with specific terms. Generic searches such as "food" may return broad results; narrow the query with a category or place name.

---

## Task 3 — Get Directions to a Destination

**Interface:** [Map Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Map-Screen) — destination overview

1. Search for or tap a location on the map as described in Task 2.
2. When the destination is selected, the map automatically requests a route from your current location.
3. A blue **polyline** is drawn on the map tracing the driving route from your position to the destination.
4. The map view zooms to fit both the start and end points on screen.
5. As you move, the route and your location marker update in real time.

---

## Task 4 — Clear a Route

**Interface:** [Map Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Map-Screen) — route controls

1. With a route active, locate the **Clear Route** button in the bottom-right controls.
2. Tap **Clear Route**.
3. The polyline is removed, the destination pin is cleared, and the map returns to normal browsing mode.
4. Tap **Recenter** to return the view to your current location.

---

## Task 5 — Handle Location and Network Issues

| Symptom | Likely Cause | What To Do |
| --- | --- | --- |
| Map opens at a default city, not your location | Location permission denied | Enable location permission in your device settings and reopen the app |
| Blue location dot does not move | GPS signal weak or unavailable | Move to an area with better signal or enable Wi-Fi location services |
| Search returns no results | Network issue or overly generic query | Check connectivity and refine the search term |
| Route fails to draw | No network or routing service unavailable | Retry the search; routing requires network access to Mapbox |
| Map tiles do not load | Offline or slow connection | Reconnect to the internet; the map needs network access for tile rendering |

---

## Related Pages

- [Map Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Map-Screen) — full reference for the Map interface and its controls
- [Browsing the Forum](https://github.com/westonc25/smart-city-team-gold/wiki/Browsing-the-Forum) — see community posts tied to locations
- [Submitting a Forum Post](https://github.com/westonc25/smart-city-team-gold/wiki/Submitting-a-Forum-Post) — create a post tagged to a place you found on the map
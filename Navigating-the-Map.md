# Navigating the Map

**Author(s):** Derrick Stewart, Nick Kooshki, Joshua Connelly

This page covers the tasks a user performs on the map: viewing their current location, searching for a destination, getting a route, and clearing or recentering the view. For the layout and controls referenced below, see the [Map Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Map-Screen) interface page.

---

## Overview

The Map tab is the default screen after logging in. It uses Mapbox for map rendering and routing, along with your device’s location services for real-time location tracking.

When the map opens:

* It centers on your current location (if permission has been granted).
* A search bar is always available at the top of the screen for finding destinations.

---

## Task 1 — View Your Current Location

**Interface:** [Map Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Map-Screen)

1. Tap the **Map** tab in the bottom navigation bar.
2. The first time the app is opened, it requests location permission.
    - Tap **Allow While Using App** to let the map show your live location.
    - If permission is denied, the map opens at a default city view and a notice is shown.
3. Once permission is granted, a blue location dot appears on the map at your current position.
4. If you pan away from your location, you can tap the **Recenter** button (bottom-right corner) to return to your position.

---

## Task 2 — Search for a Place

**Interface:** [Map Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Map-Screen) — Search Bar

1. Tap the **Search places…** field at the top.
2. Type a place name, business name, or address (for example, *Pizza*, *Starbucks*, *123 Main St*).
3. Results appear ranked by proximity to your current location.

When you select a result:
* A marker is placed on that location on the map.
* The map centers on that location.

To clear your search:
* Tap the ✕ inside the search bar.

> **Tip:** Searches work best with specific terms. Searches that are too generic, such as "food", may return broad results; it's best to narrow the query with a category or place name.

---

## Task 3 — Get Directions to a Destination

**Interface:** [Map Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Map-Screen) — Destination Overview

1. Search for or tap a location on the map as described in Task 2.
2. When the destination is selected, the map automatically requests a route from your current location.

Once the route appears:
* A blue line is drawn on the map from your location to your chosen destination.
* The map adjusts to fit both the starting point and endpoint on screen.
* The estimated travel time and distance are shown at the top of the screen.
* Your position, path, and time/distance to the destination updates in real-time as you move towards your location.

---

## Task 4 — Clear a Route

**Interface:** [Map Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Map-Screen) — route controls

1. Tap the Clear Route button in the bottom-right corner of the screen.
2. The route and destination marker will be removed.

To return to your location:
* Tap Recenter

---

## Task 5 — Handle Location and Network Issues

| Symptom | Likely Cause | What To Do |
| --- | --- | --- |
| Map opens at a default city, not your location | Location permission denied | Enable location permission in your device settings and reopen the app |
| Blue location dot does not move | GPS signal weak or unavailable | Move to an area with better signal or enable Wi-Fi location services |
| Search returns no results | Network issue or overly generic query | Check connectivity and refine the search term |
| Route does not appear | No network or routing service unavailable | Retry the search; routing requires network connection |
| Map tiles fail to load properly | Slow or no connection | Ensure you're connected to the internet |

---

## Related Pages

- [Map Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Map-Screen) — full reference for the Map interface and its controls
- [Browsing the Forum](https://github.com/westonc25/smart-city-team-gold/wiki/Browsing-the-Forum) — see community posts tied to locations
- [Submitting a Forum Post](https://github.com/westonc25/smart-city-team-gold/wiki/Submitting-a-Forum-Post) — create a post tagged to a place you found on the map
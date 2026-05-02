# Map Screen

**Author(s):** Tony Cairuz, Úlfr

## Description
The Map Screen is the primary interactive hub of the Smart City application. It allows users to visualize their current location, search for city destinations, and initiate turn-by-turn navigation. 

Users land here immediately after logging in or selecting the Map tab from the navigation bar.

## Annotated Screenshot
*(add the Screenshot here showing the Map with labels for the Search Bar, Notification Bell, and Recenter Button)*

## Layout Reference
1. **Search Header**: A floating container at the top of the screen holding the Search Bar and Notification Bell.
2. **Map Canvas**: The main Mapbox background showing street data, buildings, and geo-tagged forum markers.
3. **User Location Puck**: A blue indicator showing the user's real-time GPS position and heading.
4. **Search Results Dropdown**: A themed, scrollable list that appears below the search bar when typing.
5. **Route Overlay**: A colored polyline that appears on the map when a destination is active.
6. **Action Controls**: Floating buttons in the bottom-right corner for map interaction.

## Control Reference Table
| Control | Action | Task Page Reference |
| :--- | :--- | :--- |
| **Search Bar** | Input text to find specific city locations | [[Navigating the Map]] |
| **Notification Bell** | Opens the slide-in Notification Panel | N/A |
| **Search Result Item** | Sets the selected location as the active destination | [[Navigating the Map]] |
| **Recenter Button** | Snaps the map camera back to the user's GPS coordinates | N/A |
| **Clear Route Button** | Removes the active navigation path and destination pin | [[Navigating the Map]] |

## Navigation
*   **Inbound**: Arrives from [[Login Screen]] (on start) or via the Bottom Tab Bar from any other screen.
*   **Outbound**: 
    *   Tapping the Notification Bell opens the **Notification Panel** overlay.
    *   Selecting a search result triggers the **Navigation State**.
    *   Tapping the Tab Bar navigates to [[Forum Feed]] or [[Profile Page]].

## States
*   **Initial/Idle**: Map follows the user; no active route.
*   **Searching**: The `SearchResultsList` is visible; keyboard is active.
*   **Routing**: A destination pin is dropped, and the route polyline is drawn from the user to the target.
*   **Locating**: The Recenter button shows a loading spinner while the GPS acquires a lock.

## Related Pages
*   **Process**: [[Navigating the Map]]
*   **Interface**: [[Forum Feed]], [[Profile Page]]

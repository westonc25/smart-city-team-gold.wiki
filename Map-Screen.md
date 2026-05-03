# Map Screen

**Author(s):** Tony Cairuz, Úlfr

## Description
The Map Screen is the main interactive view of the app, allowing users to see their location, search for places, and get directions. Users arrive here after logging in or by selecting the Map tab. 

## Annotated Screenshot
<img width="831" height="941" alt="Screenshot 2026-05-02 205839" src="https://github.com/user-attachments/assets/b1847c5d-06f5-48c6-85a3-c764a43367f5" />

<img width="667" height="932" alt="Screenshot 2026-05-02 220032" src="https://github.com/user-attachments/assets/9d69cb83-aff3-4b7b-a950-61aade1ce7f3" />

## Layout Reference
1. **Search Header**: Contains the Search Bar and Notification Bell at the top of the screen.
2. **Map Canvas**: The main map displaying streets, buildings, and forum post markers.
3. **User Location Puck**: A blue indicator showing the user’s current position and direction.
4. **Search Results Dropdown**: A themed, scrollable list that appears below the search bar when typing.
5. **Route Overlay**: A colored polyline that appears on the map when a destination is active.
6. **Route Info Box** - Displays ETA and distance to destination.
7. **Instruction Box** - Displays next navigation instruction.
8. **Action Controls**: Floating buttons in the bottom-right corner for map interaction.
 

## Control Reference Table
| Control | Action | Task Page Reference |
| :--- | :--- | :--- |
| **Search Bar** | Enter text to search for locations | [[Navigating the Map](https://github.com/westonc25/smart-city-team-gold/wiki/Navigating-the-Map)] |
| **Notification Bell** | Opens the Notification Panel | N/A |
| **Search Result Item** | Sets the selected location as the active destination | [[Navigating the Map](https://github.com/westonc25/smart-city-team-gold/wiki/Navigating-the-Map)] |
| **Recenter Button** | Moves the map back to the user's location | N/A |
| **Clear Route Button** | Removes the active route and destination | [[Navigating the Map](https://github.com/westonc25/smart-city-team-gold/wiki/Navigating-the-Map)] |

## Navigation
*   **Inbound**: Arrives from [[Login Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Login-Screen)] (on start) or via the Bottom Tab Bar from any other screen.
*   **Outbound**: 
    *   Tapping the Notification Bell opens the **Notification Panel** overlay.
    *   Selecting a search result triggers the **Navigation State**.
    *   Tapping the Tab Bar navigates to [[Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed)] or [[Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page)].

## States
*   **Initial/Idle**: Map follows the user with no active route.
*   **Searching**: Search results are visible while typing.
*   **Routing**: A destination is selected and the route from user to destination is displayed.
*   **Locating**: The Recenter button shows a loading spinner while the GPS acquires a lock.

## Related Pages
*   **Process**: [[Navigating the Map](https://github.com/westonc25/smart-city-team-gold/wiki/Navigating-the-Map)]
*   **Interface**: [[Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed)], [[Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page)]

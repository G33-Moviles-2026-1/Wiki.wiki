# Sprint 2:

## Auth:

These features were implemented by Daniel Ortiz (flutter) & Mateo Rubio (kotlin)

- Login / logout.
- Auth, Auth-gated screens.

## Schedule: 
These features were implemented by Daniel Ortiz (flutter) & Mateo Rubio (kotlin)
- Upload Schedule Manually/ICS
- Edit and Remove Schedule 
- Find recommended classrooms by Schedule

## Rooms: 

These features were implemented by Juan Esteban Alvarez (flutter) & Gabriel Aristizabal (kotlin):

- Home search — filter by date, time, room utilities, building, floor

These features were implemented by Cesar Avellaneda (flutter) & Juan David Roa (kotlin):

- Results list.
- Home search — filter by nearby.
- Room detail — availability slots by date, utilities grid, date picker.


## Bookings: 

These features were implemented by Juan Esteban Alvarez (flutter) & Gabriel Aristizabal (kotlin).

- View my bookings
- Create booking — date picker, time slot selector, purpose selector
- Delete booking


# Sprint 3:

## Auth & Network:

These features were implemented by Daniel Ortiz (flutter) & Mateo Rubio (kotlin)

- Session cookie persistence
- Offline Network Guard

## Rooms:
Juan Esteban Alvarez (flutter) & Gabriel Aristizabal (kotlin).
- In-memory LRU cache for search results (RoomSearchMemoryCache)

## Bookings:

- These features were implemented by Cesar Avellaneda (flutter) & Juan David Roa (kotlin):
- Local Storage Active Bookings 
- Eventual connectivity for create + delete — queued offline, flushed on reconnect

## Favorites

- These features were implemented by Juan Esteban Alvarez (flutter) & Gabriel Aristizabal (kotlin).
- Toggle favorite from search results / room detail
- Favorite list view
- Eventual connectivity for add/remove favorites (mutation queue in Drift)
- Local Storage Favorites

## Navigation (Paths) 

These features were implemented by Cesar Avellaneda (flutter) & Juan David Roa (kotlin):

- Paths screen.
- GPS locate origin (nearest node from coordinates)
- Step-by-step directions as scrollable cards with estimated duration

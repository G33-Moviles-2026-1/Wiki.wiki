# Value Proposition:

## Based on our features, business questions, revenue model, and collected data the value proposition of our app is:

1. 

# Micro-Optimizations:
## [Flutter](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Optimizations-Flutter)
## [Kotlin](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Sprint-4kotlin)

# Before reading Eventual Connectivity Scenarios:
* Please check the [List of Connectivity Antipatterns](https://github.com/G33-Moviles-2026-1/Wiki/wiki/List-Connectivity-Antipatterns) numeration while reading the connectivity scenarios
* Please take into account the Caching Retrieving Strategy Options while reading the connectivity scenarios:
> 1. Cache, falling back to network
> 2. Network only
> 3. Network falling back to cache
> 4. Cached on network response
> 5. Cache then network
> 6. Generic fallback
* Please take into account the Storage Options while reading the connectivity scenarios:

> | 1. Android  | 2. Flutter |
> |-------|-----|
> | a. Shared Preferences | a. SQLite |
> | b. Room   | b. Cache Manager |
> | c. SQLite | c. Preferences |
> | d. Files | d. Other |
> | e. Other | NA | 
# [Implemented Features](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Implemented-Features-Sprint-4)
# [Eventual Connectivity Strategies](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Implemented-Features-Sprint-4)
# [Local Storage Strategies](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Local-Storage-Sprint-4)
# Multithreading Strategies
## [Flutter](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Multithreading-Sprint-4-Flutter)
## [Kotlin](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Multithreading-Sprint-4-Kotlin)
# [Caching Strategies](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Caching-Strategies-Sprint-4)

# Implemented Business Questions:

## Sprint 2: 

| Type of Question | Question  | Assignee Flutter | Assignee Kotlin |
|-------|-----|-------|-------|
| **Type** | What is the most common way users upload/import their schedule (ICS/PDF file, manual), and which method has the highest drop-off by step? | Roa | - | 
| **Type** | Which filters (place, time, utilities, close to me) are applied most often? | - | Gabriel  | 
| **Type 3** | Where in the app do students spend the most time browsing?| - | Mateo | 
| **Type 2** | Which rooms should the app recommend to a user during their free schedule gaps, based on their daily behavior, preferred buildings/floors, and upcoming classes? | Daniel | |


## Sprint 3: 

| Type of Question | Question | Assignee Flutter | Assignee Kotlin |
| :--- | :--- | :--- | :--- |
| **Type 2** | Given a location and a room, what is the path to get to that room? | Cesar | Roa |
| **Type 2** | What are the most suitable rooms for a specific user, based on its favorites rooms, bookings history and uploaded schedule? | Daniel | Mateo |
| **Type 1** | What are the most favorited rooms by the users given a specific date range? | — | Gabriel |
| **Type 4** | What are the most popular room specifications suggested by the use-based recomendation system given a specific date range? | Juanes | — |


## Sprint 4: 

| Type of Question | Question | Assignee Flutter | Assignee Kotlin |
| :--- | :--- | :--- | :--- |
| **Type 3** | How dense is the overall friendship network? Density is calculated as the ratio between existing accepted friendships and all possible friendships among users| - | Gabriel |
| **Type 2** | For a specific date, what rooms are available for the user and his friends based on their schedules spaces? | Daniel | Mateo |
| **Type 2** | Which of my friends have done a reservation lately | Cesar | Roa |


# Sprint 4 Implemented Views:

| View Name | Assignee Flutter | Assignee Kotlin |
| :--- | :--- | :--- |
| View my Friends | Juan Esteban | Gabriel |
| Add friends and change status | Juan Esteban | Gabriel |
| View recommended friends based on my friends' friends | Juan Esteban | Gabriel |
| View Friend's Schedule | Daniel | Mateo |
| View recommended classrooms based on my schedule and friends' one | Daniel | Mateo |



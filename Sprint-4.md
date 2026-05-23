# Value Proposition:

## Based on our features, business questions, revenue model, and collected data the value proposition of our app is:

## 1. Reducing wasted time and uncertainty:

One of the main student pain points identified is the amount of time spent searching for suitable study or rest spaces between classes. To address this issue, the application integrates multiple implemented features:
- Smart classroom recommendations based on the student’s uploaded schedule and free time blocks
- Advanced room search filters (date, time, utilities, building, floor, nearby rooms)
- Availability visualization through room detail screens and booking management
- Navigation and optimized path generation to reach selected rooms quickly

## 2. Delivering a personalized and reliable experience

The application differentiates itself through personalization and reliability, especially under unstable connectivity conditions. Implemented features such as:
- Favorites management
- Reinforcement-learning-based room recommendations
- Offline-first schedule access
- Local caching for rooms, bookings, and preferences
- Eventual connectivity synchronization

## 3. Enabling collaborative campus experiences

Sprint 4 introduced social functionalities that expand the application from an individual productivity tool into a collaborative campus platform. Features such as:
- Friend management
- Shared availability recommendations
- Viewing friends’ schedules
- Recommended classrooms based on shared free time
- Friend activity tracking

## 4. Data-driven value for institutional stakeholders

Beyond student benefits, the application also generates value for university stakeholders through aggregated and anonymized analytics. The collected data includes:
- Room search behavior
- Most used filters
- Booking frequency
- Popular room specifications
- Navigation patterns
- Social interaction density
- Recommendation usage trends

This information can support operational and infrastructure decisions, such as:
- Identifying underutilized campus spaces
- Detecting demand peaks
- Improving room allocation strategies
- Optimizing campus flow and signage

## Overall Value Proposition

AndeSpace transforms the process of finding campus spaces into a fast, personalized, and collaborative experience. By integrating real-time room availability, intelligent recommendations, offline-first architecture, navigation systems, and social coordination features, the platform helps students save time, reduce stress, and improve productivity.

# Micro-Optimizations:
## [Flutter](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Optimizations-Flutter)
## [Kotlin](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Sprint-4kotlin)
# [Implemented Features](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Implemented-Features-Sprint-4)
# [Eventual Connectivity Strategies](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Eventual-Connectivity-Sprint-4)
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



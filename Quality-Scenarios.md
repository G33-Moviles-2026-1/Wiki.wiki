# Quality Scenarios:

| **ID** | **Scenario Name** | **Quality Attributes** | **App Status & Context** | **Context Change** | **System Reaction** |
|--------|-------------------|-------------------------|---------------------------|---------------------|----------------------|
|1|API timeout during peak demand|Performance, Availability, Scalability|It is 12:50 PM between classes. The app is querying room availability from the university API. High concurrent usage|The API response exceeds the timeout threshold due to overload|The app stops waiting after a defined timeout, displays last cached availability, and logs the incident for monitoring. UI remains responsive|
|2|Offline search attempt|Eventual Connectivity, Usability, Resilience|---------------------------|---------------------|----------------------|
|3|Simultaneous room reservation attempt|Concurrency control, Data integrity, Consistency|Two students view the same room as available for the same time window|Both attempt to reserve the room within seconds of each other|The backend enforces transactional locking, confirms reservation for the first valid request, and immediately updates availability state for the second user with a clear notification.|
|4|User disputes incorrect occupancy status|Auditability, Accountability|A student claims a room was marked “available” but was actually occupied|The user submits a dispute report through the app|The system stores timestamped logs of schedule inference, user reports, and confidence levels, allowing traceability and review|
|5|-------------------|-------------------------|---------------------------|---------------------|----------------------|
|6|-------------------|-------------------------|---------------------------|---------------------|----------------------|
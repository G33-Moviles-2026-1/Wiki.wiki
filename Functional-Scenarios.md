# Functional Scenarios:

### Functional scenario 1: 

The user action consists of opening AndeSpace during a one-hour gap and pressing Search on the “Where do you want to go?” screen, where the time window is automatically set from the current time to one hour ahead and the “Close to me” option is enabled by default. The execution context is a student physically located on campus with GPS permissions granted and an active internet connection. The system response is that the app reads the user’s current location, sends a request to the backend for classrooms available during that specific interval, prioritizes nearby rooms, and displays a results list including room code, capacity, and exact availability window so the student can immediately evaluate options without physically checking classrooms.

### Functional scenario 2: 

The user action consists of tapping the filter icon from the results screen, selecting the Building filter, choosing “ML” and “Floor 5” from the dropdown menus, and pressing Apply Filters. The execution context is an already loaded results list for a previously selected time interval. The system response is that the app refreshes the results to show only classrooms matching the selected building and floor while keeping the original time window unchanged; if the user later selects “Clean selection” and reapplies, the system removes the building constraints and restores the broader campus-wide results accordingly.

### Functional scenario 3: 

The user action consists of opening Filters, selecting the Times option, setting a custom interval such as “Since 12:30” and “Until 13:30,” and pressing Apply. The execution context is a student planning around two classes and needing a precise availability window. The system response is that the app validates the selected interval, prevents submission if the time range is invalid, and then queries or re-filters backend availability data to ensure that all displayed rooms are fully free during the entire specified interval, not partially overlapping, before updating the results list.

### Functional scenario 4: 

The user action consists of selecting a specific room from the results list, such as “ML 517,” to view more detailed information before deciding to walk there. The execution context is a previously generated results list for a given time window. The system response is that the app opens a room detail view showing building, floor, capacity, and a breakdown of availability blocks across the week; after reviewing the details, when the user navigates back, the app returns them to the same scroll position in the results list to preserve continuity in their decision-making process.

### Functional scenario 5: 

The user action consists of navigating to My Schedule, selecting Load Schedule, importing an ICS file or manually adding a class by entering its start time, end time, and day(s), and confirming the action. The execution context is a logged-in user who wants personalized planning features and has access to their academic schedule file. The system response is that the app parses the imported data into structured class blocks displayed in the My Schedule view as a weekly timetable; manually added classes appear immediately, and if the user later selects Reload the schedule, the system updates the timetable while maintaining data consistency within the user’s profile.

### Functional scenario 6: 

The user action consists of pressing the “Give me Suggestions” button after having a valid schedule loaded in My Schedule. The execution context is a schedule that contains identifiable gaps between classes and an active backend connection to retrieve real-time availability data. The system response is that the app automatically detects those gaps, queries the backend for classrooms that are fully available during each detected interval, prioritizes rooms near the previous or next class location, and generates a proposed schedule draft with suggested rooms assigned to each gap; the user can then accept or decline the draft, and upon acceptance the My Schedule view updates to reflect the suggested study sessions.

# Functional Scenarios:

### Functional scenario 1: 

A student opens AndeSpace during a one-hour gap and lands on the “Where do you want to go?” screen. The time window is automatically set from now to 1 hour from now by default, “Close to me” enabled, and tap Search. The app reads the user’s current location (GPS) and requests available classrooms from the app backend for that specific interval, prioritizing rooms near the user. A results list appears showing each room code, capacity, and the exact available interval for that room; the student can immediately scroll and choose an option without physically checking doors.

### Functional scenario 2: 

While on the results screen, the student realizes they only want rooms in a specific building. They tap the filter icon to open the Filters screen and choose “Building.” The app shows the Buildings filter panel with a building dropdown and a floor dropdown; the student selects “ML” and “Floor 5,” then taps Apply Filters. The app refreshes the results so that only rooms matching that building and floor appear, keeping the time window unchanged. If the student later wants to undo this, they return to the same filter panel and use “Clean selection” to reset building/floor filters back to neutral, then re-apply to return to the full campus list.

### Functional scenario 3: 

The student needs a room specifically between two classes and wants to be precise about the interval. They open Filters, choose “Times,” and the Interval panel appears with “Since” and “Until” selectors. They set “Since 12:30” and “Until 13:30” and apply the filter; the app re-queries or re-filters the fetched availability so that every room shown is truly free across that entire interval, not just partially. If the app detects that the requested interval is invalid (for example, Until earlier than Since), it blocks the apply action and prompts the user to correct the time selection before proceeding.

### Functional scenario 4: 

The student sees a promising room (for example, “ML 517”) and wants more certainty before walking there. They tap the room entry to open the room detail view, where the app shows building, floor, capacity, and a clearer breakdown of availability windows for that room across the week. The student confirms that the available block fully covers their intended study time, then decides to go; the app returns them to the list with the same scroll position so they can compare with other rooms if needed.

### Functional scenario 5: 

A student wants the app to understand their weekly routine, so they go to My Schedule and choose to load schedule data. On the Load Schedule screen, they select one option such as importing an ICS file and complete the import flow; the app parses classes into a weekly timetable and shows them in the My Schedule view as colored blocks across days and times. If the student’s schedule is incomplete or they prefer manual control, they tap “Add Class Manually,” enter a start time, end time, and day(s) of the week, then tap Add; the class appears immediately in the schedule view, and the student can later use “Reload the schedule” to re-import or update this view.

### Functional scenario 6: 

After importing their weekly schedule into My Schedule, when clicking the "Give me Suggestions" button, the app automatically detects gaps between classes and uses those intervals to generate smart room suggestions without requiring manual time input; for example, if a student has a gap on Monday from 12:30 to 14:00 between two classes in the ML building, AndeSpace identifies that free window and queries classroom availability from the backend and displays the result to the user within a new schedule draft, prioritizing rooms that are fully available for the entire interval and located near the previous or next class. The user can then accept or decline the suggested schedule and the My Schedule view updates accordingly.

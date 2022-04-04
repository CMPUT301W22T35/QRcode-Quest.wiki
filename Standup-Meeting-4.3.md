## Standup Meeting Sunday April 3

### Attendance

- [x] jdumouch
- [x] ageolleg
- [x] tianming
- [x] egwhite

### What did we do

- jdumouch. Progress on intent tests for leaderboard, play qr list and comment fragments.
- ageolleg. Working on intent tests for map, and has some progress done for the UI/Storyboard.
- tianming. Tried to contact Yuchen but hasn't got a reply. Convert Capture activity into a fragment & add transition and dialogues.
- egwhite. Some progress on intent tests.

### What will we do today

- jdumouch. Work on intent tests and home fragment to player qr list button.
- ageolleg. Continue working on intent tests and UI/Storyboard.
- tianming. Contact Yuchen and look into mock database issue.
- egwhite. Start on UML update for deliverable. Continue on intent tests for user stories.

### Impediments in the way
 
- Since we did not use the emulator approach and wrote a mock database, we are having some issues. The database mock has code that is difficulty to read and debug and the Jayden is encountering unexpected behavior/failures from the mock database during intent tests.
- We had planned to add a button on login activity for entering capture fragment and scan qr code for login. However it would require the login activity to initialize main activity and then go to capture fragment, which may be difficult to implement.
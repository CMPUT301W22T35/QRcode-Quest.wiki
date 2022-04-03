## Standup Meeting Thuesday April 1

### Attendance

- [x] jdumouch
- [x] ageolleg
- [x] tianming
- [x] burgosot
- [x] egwhite

### What did we do

- jdumouch. Finishes intent tests for login activity (except qr code scanning login). Solves the issue of unable to inject different mock dependencies in one instrumented test class.
- ageolleg. All functionalities of the map are completed (including zooming and some other details), and map branch is ready to be merged into main branch.
- tianming. Review changes on capture branch and profile branch, fixing some small issues on capture and contact Yuchen about some other changes that need to be done.
- burgosot. A profile UI displays player account info (no generate qr code function yet).
- egwhite. Working on user stories' intent tests. looked at Jayden's tests for reference.

### What will we do today

- jdumouch. Continue working on intent tests.
- ageolleg. Writing instrumented Planning to update the storyboard/UI for deliverable.
- tianming. Open a pull request to merge feature-map branch into main branch.
- burgosot. Try to resovle the conflicts between profile ui written in capture branch and in profile branch. Planning to update the storyboard/UI for deliverable.
- egwhite. Continue to on intent tests to try to cover the list of all user stories.

### Impediments in the way

- Capture and main branches have google-services.json directed committed into by accident. Jayden has removed the file from main but still switch to either branch may cause issues to google-services.json file.
- We would like the capture branch to finish and merge to main so we can use it to populate some data to the database, but it's a complicated part of the app and not yet in a state to be merged into main. For example, the capture activity has not been converted to a fragment, making it difficult to be compatible with our navigation component.
- Capture is not done yet. Jayden and I are not sure how to make intent tests for scanning/bitmaps.
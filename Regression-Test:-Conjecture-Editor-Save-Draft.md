# Feature: Conjecture Editor Save Draft Button Functionality 
Author: Jackson Thoe

Date Added: 11/22/23

### Description
Within the the Conjecture Editor module of The Hidden Village, there exists a 'Save Draft' button that allows a user to save their work on the current conjecture they are working on. Once the Save Draft button it clicked, any and all data that was inputted by a user, including poses, and all text, will be pushed to the Firebase database and stored remotely to continue editing later.

### Step-by-Step Instruction to Replicate Successful use of the feature
**Arrange:**
1. Open and log on to The Hidden Village to get to the Home Screen.
2. Click on the button labeled "Conjecture Editor" to the to the conjecture editor screen.
3. Input any text or create any poses you would like to save in the database, this is up to the user.
4. Click the 'Save Draft' button in the bottom right corner of the conjecture editor.
5. Click "Close" under the pop up.
6. Open Firebase and log into the Realtime Database associated with your version of The Hidden Village.
7. Open the 'Draft' folder in the Realtime Database.

**Assert:**
1. Verify in the 'Draft' folder that any and all changes you made in the Conjecture Editor are present. This includes poses for each 'start', 'intermediate', and 'end' entries, and any text that was inputted which can be found under the 'input text' folder.
2. When the user clicks on save draft, assuming some values are entered, the pop up appears with the message: Draft Saved.

### Edge cases
1. No values are entered.
* If no values are entered and the 'Save Draft' button on clicked, then no pop up will appear and no new data will be stored in the 'Draft' folder in Firebase.
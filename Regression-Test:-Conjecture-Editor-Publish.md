# Feature: Conjecture Editor Publish Button Functionality 
Author: Jackson Thoe

Date Added: 11/22/23

### Description
Within the the Conjecture Editor module of The Hidden Village, there exists a 'Publish' button that allows a user to publish their work on the current conjecture they created. Once the Publish button it clicked, all data that was inputted by a user, including poses, and all text, will be pushed to the Firebase database and stored remotely to be used in game.

### Step-by-Step Instruction to Replicate Successful use of the feature
**Arrange:**
1. Open and log on to The Hidden Village to get to the Home Screen.
2. Click on the button labeled "Conjecture Editor" to the to the conjecture editor screen.
3. Input any text and create any poses you would like to save in the database, ALL AREAS MUST BE FILLED OUT.
4. Click the 'Publish' button in the bottom right corner of the conjecture editor.
5. Click "Close" under the pop up.
6. Open Firebase and log into the Realtime Database associated with your version of The Hidden Village.
7. Open the 'Final' folder in the Realtime Database.

**Assert:**
1. Verify in the 'Final' folder that any and all area under the conjecture you made in the Conjecture Editor are present. This includes poses for each 'start', 'intermediate', and 'end' entries, and any text which can be found under the 'Text Boxes' folder.
2. When the user clicks on publish, and all values are entered, the pop up appears with the message: Conjecture successfully published to database.

### Edge cases
1. Partial values are entered.
* If any area in the conjecture editor if left empty or unfilled and the publish button is clicked, then a pop up will appear with the message: One or more text values are empty. Cannot publish conjecture to database.
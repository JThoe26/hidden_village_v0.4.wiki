# Feature: Tolerance Button Functionality 
Author: Ethan Macksam

Date Added: 11/26/23

### Description
The tolerance button is a react-based button within the Pose Sequence Editor that for each pose box, allows the user to change the tolerance percentage to any number between 0-100%. The tolerance percentage will be used in-game to determine how accurate users will need to be to match the created poses.
### Step-by-Step Instruction to Replicate Successful use of the feature
**Arrange:**
1. Run The Hidden Village
2. Login in on the Sign In screen with the proper credentials
3. On the Home Screen, click on the red button labeled "Conjecture Editor".
4. In the Conjecture Editor, click on the blue button labeled "Pose Editor" to get to the Pose Sequence Editor.
5. Click on that box's button labeled "TOL%" and enter any number between 0-100.
6. Hit the enter key, or click "ok" to save the value.
6. Repeat step 5 with the other two boxes.

**Assert:**

1. Once the user enters their value, it will appear in the bottom right corner of that box.
2. If the user clicks the "Cancel" button inside the popup, the value will not be saved nor displayed.

### Edge cases 
1. Entering any non-numeric values or any number greater than 100:
* If a user tries to input any non-numeric text, or any number greater than 100, the value will not get saved and a display message will popup saying "Please enter a valid tolerance value between 0-100".
2. Not entering any value:
* If a user does not enter any input inside of the popup box and hits either the enter key, or clicks "ok", the value will default to 50.
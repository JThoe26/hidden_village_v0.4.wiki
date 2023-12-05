# Feature: Save Button Functionality 
Author: Ethan Macksam

Date Added: 11/26/23

### Description
The Save Button is a react-based button within the Pose Sequence Editor that when clicked, saves the user's current start, intermediate, and end poses, along with their respective tolerance percentages, and writes them to the Firebase database.
### Step-by-Step Instruction to Replicate Successful use of the feature
**Arrange:**

1. Run The Hidden Village
2. Login in on the Sign In screen with the proper credentials
3. On the Home Screen, click on the red button labeled "Conjecture Editor".
4. In the Conjecture Editor, click on the blue button labeled "Pose Editor" to get to the Pose Sequence Editor.
5. For any of the boxes you would like to capture a pose to, click that boxes' edit button.
6. Click on the Capture Button and a 10 second timer will appear.
7. Make the pose you wish to save to that box
8. Once the timer hits 0, the pose will be captured and saved to that box.
9. Click on that box's button labeled "TOL%" and enter any number between 0-100.
10. Repeat steps 5-9 for the other two boxes.
11. Click the Save Button and the pose and tolerance data will be saved to the Firebase database.

**Assert:**

1. When the user clicks any of the pose boxes' edit button, a green outline will form around the box indicating that's the box you want to save the pose to.
2. When the user clicks any of the pose boxes' TOL% button, a popup will appear asking you to enter a number between 0-100

### Edge cases 
1. "Saved Successfully" popup message:
* Once the user clicks the Save Button, a message will popup on screen saying "Saved Successfully".
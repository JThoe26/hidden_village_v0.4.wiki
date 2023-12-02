# Feature: Edit Button Functionality 
Author: Aidan Urbina

Date Added: 12/1/23

### Description
There is a "edit" button located inside of the pose authoring module. Users can use this button to change the state in which they chose to capture a pose. This has three options start pose, intermediate pose, and end pose. The current pose that is being edited will be surrounded by a green box. 

### Step-by-Step Instruction to Replicate Successful use of the feature
**Arrange:**
1. Open the hidden village on your device.
2. Once the game is loaded, the SignInScreen should appear automatically.
3. Type in the username and password and click "submit."
4. Once logged in the home screen should appear. On the home screen click on the button labeled "Conjecture Editor"
5. Once in the conjecture editor click on the button labeled "Pose Editor"
6. Inside of the pose editor there should be three "edit" buttons visible. 
7. If you click on one of the three "edit" buttons you should see a green box surround that pose. 
8. If this green box does appear the edit button works properly and the state was updated. 

**Act:**
1. The user clicks on the "edit" button. 
2. This updates the state to the related pose and surrounds this pose with a green box. 

**Assert:**
1. State values should be updated in relation to the edit button that is pressed.
2. A green box should surround the pose in which the edit button was pressed. 


### Edge cases 
1. Switching poses with the edit button during capture.
       - In this case the state will properly update and draw the pose with the up to date state value.
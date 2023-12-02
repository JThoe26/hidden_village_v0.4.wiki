# Feature: Reset Button Functionality 
Author: Aidan Urbina

Date Added: 11/29/23

### Description
There is a "reset" button located inside of the pose authoring module. Users can use this button to clear their current recorded poses on the screen. This will also delete all of the associated data from local storage. 

### Step-by-Step Instruction to Replicate Successful use of the feature
**Arrange:**
1. Open the hidden village on your device.
2. Once the game is loaded, the SignInScreen should appear automatically.
3. Type in the username and password and click "submit."
4. Once logged in the home screen should appear. On the home screen click on the button labeled "Conjecture Editor"
5. Once in the conjecture editor click on the button labeled "Pose Editor"
6. Inside of the pose editor the "reset" button should now be visible. 
7. If you don't have any poses stored locally you will need to select the "capture" button. This will start an on-screen timer that starts at 10 and will capture your pose when the timer expires. 
8. Once you have at least one pose recorded click on the "reset button.
9. If the reset was successful, an on-screen notification should appear. 

**Act:**
1. The user clicks on the "reset" button. 
2. This clears all on-screen pose drawings and resets all stored pose data in local storage. 

**Assert:**
1. pose jsons an tolerance values inside of local storage should be cleared. (this should not clear any other local storage values)
2. On screen drawings of pose data should be erased.
3. A notification should appear on screen that poses have been reset correctly. 
### Edge cases 
1. No pose data is stored
      - In this case the notification will still appear but no data will be cleared from local storage.
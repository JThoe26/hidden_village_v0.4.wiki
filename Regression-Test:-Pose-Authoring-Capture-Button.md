# Feature: Capture Button Functionality 
Author: Karter Prehn

Date Added: 12/1/23

### Description
Within the Pose Editing module, which is located in the Conjecture Editor module, users are able to capture their pose in front of the current web-camera for any of the three Pose Editing boxes; Start, Intermediate, and End.

### Step-by-Step Instruction to Replicate Successful use of the feature
**Arrange:**
1. Open and log on to The Hidden Village to get to the Home Screen.
2. Click on the button labeled "Conjecture Editor" to get to the conjecture editor screen.
3. Click on the button labeled "Pose Editor" to get to the Pose editor screen.
4. Click on the button that says "Capture". 
5. Make a pose before the timer ends, your character should be visible on screen.

**Assert:**
1. Click a pose authoring boxn ('edit' button within that box) that you want to capture a pose for (start, intermediate, end).
2. When user clicks on "Capture", a timer (originally 10 seconds) appears in the upper right of the screen within the Pose Editor.
3. Timer should count down from starting number to zero.
4. Checking local storage (shift + ctrl + i in Edge, then application) verify that the pose (start/intermediate/end.json) does not appear in local storage until the timer has ended AND the "Captured Pose" rectangle box appears on the screen.
5. Repeat steps 1-4 until all three pose boxes (Start, intermediate, end) are filled with a pose.
6. To replace a pose, follow steps 1-4. The new pose should replace the previous one.

### Edge cases 
1. Clicking "Capture" exponentially speeds up the countdown each click and restarts the timer. Loses effect on successful countdown completion.
2. Clicking "Capture" and then switching current boxes will cause the pose to be saved to the current box and not the one started with.
3. Clicking "Capture" and then clicking "Done" will exit the Pose Editor without a warning and the pose capture will fail.
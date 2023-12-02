# Feature: Done Button Functionality 
Author: Karter Prehn

Date Added: 12/1/23

### Description
Within the Pose Editing module, which is located in the Conjecture Editor module, users are able to exit Pose Editing and return to Conjecture Editing.

### Step-by-Step Instruction to Replicate Successful use of the feature
**Arrange:**
1. Open and log on to The Hidden Village to get to the Home Screen.
2. Click on the button labeled "Conjecture Editor" to get to the conjecture editor screen.
3. Click on the button labeled "Pose Editor" to get to the Pose editor screen.
4. Click on the button that says "Done".

**Assert:**
1. Clicking "Done" should immediately bring the screen to the Conjecture Editor.

### Edge cases 
1. Clicking "Done" does not create a warning if a user is capturing a pose; and immediately exits (as everything is saved in local storage, it is not lost when exiting Pose Editing unless explicitly reset).
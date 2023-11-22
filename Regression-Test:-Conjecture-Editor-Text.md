# Feature: Conjecture Editor Text Functionality 
Author: Jackson Thoe

Date Added: 11/22/23

### Description
Within the Conjecture Editor module of The Hidden Village, users are able to input their own text related to the conjectures they create. These text boxes include Name, Author, Pin, Keywords, and a multiple choice section for creating a question related to their conjecture.

### Step-by-Step Instruction to Replicate Successful use of the feature
**Arrange:**
1. Open and log on to The Hidden Village to get to the Home Screen.
2. Click on the button labeled "Conjecture Editor" to the to the conjecture editor screen.
3. Click on one of the 9 empty text boxes to input text.
4. Pop up will appear asking you to input text, type any text in pop up.
5. Click "Ok."
5. Repeat steps 3-5 for each text box, this includes all multiple choice boxes.

**Assert:**
1. When user clicks on any text box, pop up appears with message: Please Enter Your Value For Conjecture '...'
2. When the user click on the PIN text box, pop up appears with message: Please Enter Your PIN.
3. When he user click "Ok' to submit their created text, their text appears in the correct text box, properly formatted and wrapped.
4. When a user clicks on 'Cancel' in any pop up for any text box, the input is canceled and no text appears on screen.

### Edge cases
1. 'undefined' values appear in text boxes.
* When the conjecture editor is opened, all text boxes contain null values instead of being empty. This will result in the boxes being labeled 'undefined' and does not hinder the performance of the conjecture editor in any way.

2. Entering non-numeric values in PIN box
* Each user's PIN number for a conjecture must be numeric, if a user tries to enter a PIN value containing any non-numeric values, a pop up will appear with the message: PIN must be numeric.
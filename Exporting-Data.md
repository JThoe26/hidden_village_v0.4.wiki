# Exporting Data in The Hidden Village from firebase: A Step-by-Step Guide
### Step 1
Open https://firebase.google.com/ and select "Go to console" from the menu at the top right corner of the page. You will be prompted to log into your Google account.
![FB1](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/37127090-b5a3-4c96-9058-5176e2471bc1)

### Step 2
Once inside of the console select your firebase project.
![Screenshot 2023-10-11 161444](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/f2609bd1-2d36-45b1-94c9-521140a731b6)

### Step 3
Once inside of your project select the setting icon on the lefthand side of the screen 
![Screenshot 2023-10-11 161658](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/6f8a0afe-384a-4b78-be71-4ad5749c4223)

### Step 4
After selecting the setting icon select "project settings"
![Screenshot 2023-10-11 161808](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/f2a5863e-698e-4022-873a-e8b93c838bed)

### Step 5 
Inside of project settings select the "service accounts" tab. 
![Screenshot 2023-10-11 161932](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/0250c1d2-b6e5-4157-a677-4b2b3ec56730)

### Step 6
Inside of service accounts scroll down and select the "Generate new private key" button. 
![Screenshot 2023-10-11 162205](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/668cba64-0af4-4f17-b6fd-00fbbe8c2be3)

### Step 7
Once the pop up below appears, select the "generate key" button. 
![Screenshot 2023-10-11 162326](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/7e708bb9-4460-4af0-837d-b14a4c508409)

### Step 8
This will save a JSON file for the Firebase admin SDK on your computer. You must locate the location where it is stored. It will show up under the downloads tab in file explorer if you are using Windows. Once you've located the JSON file, right-click it and choose "copy as path" from the menu that appears. If you are on mac you can follow this tutorial to copy file path https://setapp.com/how-to/how-to-find-the-path-of-a-file-in-mac#:~:text=While%20holding%20down%20the%20Control,file%20path%20name%5D%20as%20Pathname.
![Screenshot (1)](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/3f7e07bf-d867-47b9-b702-dae60ebec105)


### Step 9
Once the path has been copied, launch the project in Visual Studio Code. Open the "export.js" file in the firebase folder which is inside of the src folder. Once you have the “export.js” file select the “path to Firebase Admin SDK” and paste the path location.
![Screenshot 2023-10-11 163755](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/2da8ee5d-8c53-4a50-a3ad-6e32d1fb6fd4)

### Step 10
If pasted correctly it should appear similar to the image below.
![Screenshot 2023-10-11 164128](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/098a8e24-360d-4bd9-80b9-8866dfd6c62e)


### Step 11
In this step, you must change the path by deleting the double quotes surrounding the path and replacing the back-slashes to forward-slashes. If done correctly, the path should resemble the one highlighted in red in the image below.  
<img width="373" alt="copy_path_WRONG" src="https://github.com/JThoe26/hidden_village_v0.4/assets/97918848/29201e7a-234f-42ed-9030-50905844ba74">❌  
<img width="364" alt="copy_path_CORRECT" src="https://github.com/JThoe26/hidden_village_v0.4/assets/97918848/7b0eeba9-f245-4776-955b-b594eb9a6050">✅  

![Screenshot 2023-10-11 164444](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/c36d35f2-20c7-4104-8a76-c39f9da14819)

### Step 12
Reopen Firebase on your web browser after entering the path correctly in the code. You will have to return to the project settings "service accounts" page. If you have forgotten how to do this,  go through steps 1 through 5 again. You must copy the databaseURL inside of service accounts (be careful to copy just the url and not the quotation marks when copying).
![Screenshot 2023-10-11 164841](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/8e89d125-3e1e-4d86-9c4f-da31557ab8e4)

### Step 13
After copying the databaseURL. In VScode, open the export.js file again. Once the file has been opened, you must highlight "URL" as shown in the image below and then paste the copied databaseURl in its place. The images below depict how this modification should appear. 
| Before                                                | After                                         |
| ----------------------------------------------------- | --------------------------------------------- |
| ![before](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/cccac3e4-dbbf-4c9e-9f6f-00b26209c4e5) | ![after](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/33912afe-d7ae-43b3-8181-75a1548c96d3) |

### Step 14
After these code modifications are completed, the data is almost ready for export. Installing the necessary dependencies is the final step. Open the terminal in the vscode project to accomplish this. You can do this by clicking the button that is circled in the image below.
![Screenshot 2023-10-11 165621](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/2d6dae1e-f904-4f87-bbf8-bddde383ec66)

### Step 15
After opening the terminal, you must copy the following commands and paste them there. They should look exactly like the image below if they are pasted correctly. If they do look the same you run them by pressing enter on your keyboard.  
```
npm install firebase-admin 
npm install csv-writer
```
![Screenshot 2023-10-11 165806](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/7c0478e5-75f3-48bb-bc9f-9824d3990b41)

### Step 16
After these dependencies have been installed, select "open in integrated terminal" by right-clicking on the firebase folder on the left side of the screen.
![Screenshot (6)](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/c440c868-2106-43f8-aa5e-1f94ea06a2b3)

### Step 17
If the terminal is opened correctly, the \src\firebase in the path should be there as underlined in the image below.
![Screenshot 2023-10-11 170609](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/532a8c48-26ea-49e4-9e3d-f77bfbbbbc00)

### Step 18
once the terminal is in the correct path run the command 
```
node export.js
```
![Screenshot 2023-10-11 171052](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/454afed2-0841-425e-98f1-91bbb0fa04e7)

### Step 19
You should see the message "Data exported to CSV and JSON" if everything went according to plan, and you can find the exported files in the downloads folder on your PC. 
![Screenshot 2023-10-11 175300](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/7cfff77e-ac35-41c0-8247-5a2a9b7cb852)

### Step 20
Data extraction is complete! If you want to export data again follow steps 16-19. 

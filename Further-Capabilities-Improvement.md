# Multi-Threading
One method of improving the overall performance of The Hidden Village was to implement multi-threading into the more complex functions in The Hidden Village that take up a lot of memory when ran. The main method attempted for multi-threading was using Web Workers. Ultimately, this was something that our team this semester was able to build in some functions, but was unable to compile and run in The Hidden Village.

Web Workers in JavaScript provide a way to execute scripts concurrently in the background, enabling parallel processing and preventing long-running tasks from blocking the main thread. Web Workers run in a separate thread and communicate with the main thread using a message-passing mechanism.

One example of a function used for multi-threading was the overall pose creation for any active user pose that's moves on-screen with the user's movements. In the current version of The Hidden Village, the Pose object is created by first determining what data is active within the given pose data, and then each feature that appears is drawn on screen using React's 'draw' functions. By utilizing multi-threading, our team attempted to use Web Workers to break up the different draw functions to run in parallel.

Below is a section of the new 'draw' function that attempts to send information to a Web Worker via massaging:

       // Send data to the Web Worker for processing
       worker.postMessage({
         poseData: props.poseData,
         width,
         height,
         similarityScores,
         armWidth,
       });
***

The main flaw with this attempt is the fact that only certain kinds of objects and information can be passed into a Web Worker as a message, and ultimately the poseData, which represents the data to be drawn on screen, cannot be passed as a message. In order to successfully implement multi-threading, the data being passed into the Web Worker must take another form, or a whole new method of multi-threading must be explored.

# JSPixie Migration
As it stands, The Hidden Village utilizes ReactPixie as the main package to render and create graphics. JSPixie is a similar graphics package that is used to render basic components with a lot more overall functionality and methods to use. For future development, our team recommends that The Hidden Village be migrated from using ReactPixie to PixieJS as its main package. There are a lot more methods in PixieJS that can be used for building basic shapes, and rendering more complex features.

# Reduce Landmark Tracking
When a user's movement is being displayed on screen, there are multiple calculations and landmarks being tracked in order to draw the pose on screen. Even if certain parts of a user's body is not being displayed on screen, all of the calculations and landmark tracking for that certain body part is still be executed on the backend of the pose object. For example, there are a ton of landmarks to track a user's facial feature, and a method used to calculate the distance in which the user's face is from the camera. Even if you hide your face from the camera, The Hidden Village will still be trying to track your facial landmarks, and on top of that, run the function to try and calculate your facial depth. Overall, all of these functions and landmark tracking happening in the background even if they are not actively appearing on screen, can take up a lot of memory to run.

As a way of reducing memory usage in the future, our team recommends that any developer working on The Hidden Village look into the possibility of reducing landmark tracking for certain body parts that use a lot of landmarks. Our team also recommends looking into a way to keep pose calculating functions from running while that body part is not being displayed on screen. Not only would this reduce memory usage, but also help render graphic faster, and provide smoother gameplay while running The Hidden Village.
# Multi-Threading
One method of improving the overall performance of The Hidden Village was to implement multi-threading into the more complex functions in The Hidden Village that take up a lot of memory when ran. The main method attempted for multi-threading was using Web Workers. Ultimately, this was something that our team this semester was able to build in some functions, but was unable to compile and run in The Hidden Village.

Web Workers in JavaScript provide a way to execute scripts concurrently in the background, enabling parallel processing and preventing long-running tasks from blocking the main thread. Web Workers run in a separate thread and communicate with the main thread using a message-passing mechanism.

One example of a function used for multi-threading was the overall pose creation for any active user pose that's moves on-screen with the user's movements. In the current version of The Hidden Village, the Pose object is created by first determining what data is active within the given pose data, and then each feature that appears is drawn on screen using React's 'draw' functions. By utilizing multi-threading, our team attempted to use Web Workers to break up the different draw functions to run in parallel.


***
const draw = useCallback(
     (g) => {
       if (!worker) {
         // Web Worker not supported, fall back to regular draw
         g.clear();
         return;
       }

       // Send data to the Web Worker for processing
       worker.postMessage({
         poseData: props.poseData,
         width,
         height,
         similarityScores,
         armWidth,
       });
***

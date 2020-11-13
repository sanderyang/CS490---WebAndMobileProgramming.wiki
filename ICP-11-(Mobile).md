# Summary:

For this assignment, I edited a partially completed app provided by the instructor. This assignment dealt specifically with how to use Android hardware such as the Google location, camera, mic, and the external file. There were 4 components that I needed to finish so that this app would be able to use these hardware's. After testing and recording my submission, I removed my Google API key.

The first task that I worked on was the Google Location. I created an API key and inserted that into the app's string file. I included the necessary permission for internet, coarse location, and fine location. Unfortunately, I was not able to get the google maps GPS location to work properly. 
![Android Manifest](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP11%20Screenshots/Permissions.jpg)

The second task that I worked on was the Camera. I needed to write code to capture the image (permission). If the user allows for the camera to be used, then the camera would be start.

![camera granted](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP11%20Screenshots/Camera.jpg)

The third task that I worked on was the Audio Recording. I needed to write code to set up the mRecorder to use the mic and set up the format of the recorded file. Once that was all set up, the mRecorder would start() recording.

![audio recorder](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP11%20Screenshots/Recorder.jpg)

The final task that I worked on was the Storage. I needed to write code to store the input text and also retrieve it. Using the FileOutputStream, the user input text would be written to the FILENAME. Once it was stored, it could be retrieved through the FileInputStream. 
![storage](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP11%20Screenshots/Storage.jpg)


This was the final product displayed in my emulator:

![Camera](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP11%20Screenshots/CameraPhoto.jpg)
![Recorder](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP11%20Screenshots/RecorderPhoto.jpg)
![Storage](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP11%20Screenshots/StoragePhoto.jpg)


### Links to code:
* AndroidManifest: [AndroidManifest.xml](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP11/app/src/main/AndroidManifest.xml)
* CameraActivity: [CameraActivity.java](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP11/app/src/main/java/com/example/application/CameraActivity.java)
* AudioRecorder: [AudioRecorder.java](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP11/app/src/main/java/com/example/application/AudioRecordingActivity.java)
* Storage: [Storage.java](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP11/app/src/main/java/com/example/application/StorageActivity.java)
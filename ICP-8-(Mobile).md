# Summary:

For this assignment, I created a simple login android app. This assignment assisted in giving me experience working with java code, activity switching, manipulating layouts, and many more in Android Studio.

The first part of the assignment was to add internet permissions in the Android manifest xml file. This simple app did not require internet, however, it is essential for future projects in Android Studio. After that, I went straight into designing the layouts for both activities (the login screen and the home screen). Going into the "res" folder, I then added various types of components (images, text boxes, edit text boxes, and buttons) into my layouts. Once I was satisfied with the layouts, I begin working on the activities (MainActivity.java and HomeActivity.java).

The logic of the **MainActivity **_(which is actually my login screen)_ is that a user would type their username and password. Once they clicked the **Login** button, their credentials would then be compared to a "valid" user _(Admin)_. If the username and password is correct, the activity would be switched over to the **HomeActivity**.
![MainActivity](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP8%20Screenshots/MainActivity.jpg)

If, however, the user did not enter in the correct username and password, an alert box would display saying "Invalid credentials." I created a function for the alert box:
![Alertbox](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP8%20Screenshots/HomeActivityJavaAlert.jpg)

In the instance where the user was able to login successfully, they would be redirected to the **HomeActivity** screen. A simple text box, image, and **Logout** button was added to this layout. If the user clicked on the Logout button, they would be redirected to the **MainActivity** and the **HomeActivity **would be finished.
![HomeActivity](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP8%20Screenshots/HomeActivityJava.jpg)

This was the final product displayed in my emulator:

![AdminLogin](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP8%20Screenshots/AppAdminLogin.jpg)
![AdminLoginSuccess](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP8%20Screenshots/AppAdminLoginSuccess.jpg)
![UserLoginFail](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP8%20Screenshots/AppLoginFail.jpg)


### Links to code:
* MainActivity(Login) Layout: [activity_main.xml](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_8/app/src/main/res/layout/activity_main.xml)
* HomeActivity Layout: [activity_home.xml](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_8/app/src/main/res/layout/activity_home.xml)
* MainActivity(Login) Java File: [MainActivity.java](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_8/app/src/main/java/com/example/basiclogin/MainActivity.java)
* HomeActivity Java File: [HomeActivity.java](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_8/app/src/main/java/com/example/basiclogin/HomeActivity.java)
* Manifest File: [AndroidManifest.xml](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_8/app/src/main/AndroidManifest.xml)
* res files: [Resource files](https://github.com/sanderyang/sy-CS4900002/tree/master/Source/ICP_8/app/src/main/res)
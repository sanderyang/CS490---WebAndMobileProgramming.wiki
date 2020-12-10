# Summary:

For this assignment, I edited an app provided by the instructor. I used the suggested app called Notification. I simply added the calendar right below the notification portion. We had to add a calendar to the existing app that displays the current/selected date and the ability to add an event to the mobile user's calendar. 

The first step in completing this assignment involved adding all the necessary elements in the xml layout. I added a TextView element to display the current and/or selected date. I also added a CalendarView element to display the calendar. And lastly, I added a floating button so that the user can click that to add a new event to their mobile device calendar. In this case, my mobile device was set up to use Google's calendar.

Following that, I added a few variables to set and keep track of the date selected (whether it was today's date or a future/past date). Then I added some logic to the "Add to Calendar +" button. When the user presses on that button, it will take the intent extras and open up the mobile calendar to that selected date to add an event. The user can make any changes needed for that event such as the title, change the dates, add a note, notification, etc. Some screenshots have been added below regarding the code.

![Button Logic](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP14%20Screenshots/ButtonLogic.png)

![Add to Calendar Logic](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP14%20Screenshots/Calendar.png)

Once the mobile app was completed and tested, I exported the application as an APK file. To do so, I followed the steps laid out in the lecture:
Build -> Generate Signed APK ->  Created Key path/password -> Finish.

![Create APK part 1](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP14%20Screenshots/CreateAPK.png)
![Create APK part 2](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP14%20Screenshots/CreateAPK2.png)


This was the final product displayed in my emulator:

![Todays Date App](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP14%20Screenshots/AppToday.png)
![Selected Date App](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP14%20Screenshots/AppSelected.png)
![Add to Google Calendar](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP14%20Screenshots/AppAddEvent.png)
![Event Added Successfully](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP14%20Screenshots/AppAddEventSuccess.png)


### Links to code:
* MainActivity: [MainActivity.java](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP_14/Mobile_Lesson7/Notification/app/src/main/java/com/example/notification/MainActivity.java)
* activity_main.xml [Activity_Main.xml](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP_14/Mobile_Lesson7/Notification/app/src/main/res/layout/activity_main.xml)
* APK File: [APK file](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP_14/Mobile_Lesson7/Notification/app/release/app-release.apk)
# Summary:

For this assignment, I edited 2 partially completed applications provided by the instructor. This assignment provided more detailed insight on how to use Firebase and SQLite. There were 2 parts to this assignment.

### SQLite:
This assignment had me add some functionality such as deleting employee and employer details and also updating employee details. 

For the delete employee and employer feature, I used the Edit Text fields that the android user would type in as the criteria to delete employee's and employer's. That information would be used to delete the data in the database using the delete method. Both delete functions for both java files are similar with just a few differences (the Edit Text fields and the SampleDB Tables).

![Deleting Employee and Employer](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP12%20Screenshots/SQLite_Delete2.jpg)

![Deleting Employee and Employer Part 2](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP12%20Screenshots/SQLite_Delete.jpg)

As for the update employee details, I struggled with this and was unable to get a working function for this feature. I did add the update button within the employee_list XML file and was planning on using a implicit call, but, again, was unsuccessful.


### Firebase:
This assignment had me add a log out and delete feature. For this assignment, I was not able to successfully use the provided Firebase Google API key, so I had to register my own project, add a new google JSON file, and update all the packages for all the files.

For the logout feature, I added a button in the home screen and added an implicit call in the XML layout. This function simply redirected the user back to the login activity screen.

![log out feature](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP12%20Screenshots/FB_Logout.jpg)

For the delete feature, I added a button in the home screen and, again, added an implicit call in the XML layout. This function called for the Firebase Authentication, and deleted the user's account using the .delete() method.

![delete feature](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP12%20Screenshots/FB_Delete.jpg)

### Links to code:
* SQLite: [EmployeeActivity.java](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP_12/SQLite/SQLite/app/src/main/java/com/vijaya/sqlite/EmployeeActivity.java)
* SQLite: [EmployerActivity.java](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP_12/SQLite/SQLite/app/src/main/java/com/vijaya/sqlite/EmployerActivity.java)
* Firebase: [HomeActivity.java](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP_12/Firebase/Firebase/app/src/main/java/com/sandy/firebase/HomeActivity.java)
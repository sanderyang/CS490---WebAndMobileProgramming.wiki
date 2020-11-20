# Summary:

For this assignment, I edited 2 partially completed application provided by the instructor. This assignment provided more detailed insight on how to use Firebase and SQLite. There were 2 parts to this assignment.

### SQLite:
This assignment had me add some functionality such as deleting employee and employer details and also updating employee details. 

For the delete employee and employer feature, I used the Edit Text fields that the android user would type in as the criteria to delete employee's and employer's. That information would be used to delete the data in the database using the delete method. Both delete functions for both java files are similar with just a few differences (the Edit Text fields and the SampleDB fields).
![Deleting Employee and Employer]()

As for the update employee details, I struggled with this and was unable to get a working function for this feature. I did add the update button within the employee_list XML file and was planning on using a implicit call, but, again, was unsuccessful.


### Firebase:
This assignment had me add a log out and delete feature. For this assignment, I was not able to successfully use the provided Firebase Google API key, so I had to register my own project, add a new google JSON file, and update all the packages for all the files.

For the logout feature, I added a button in the home screen and added an implicit call in the XML layout. This function simply redirected the user back to the login activity screen.
![log out feature]()

For the delete feature, I added a button in the home screen and, again, added an implicit call in the XML layout. This function called for the Firebase Authentication, and deleted the user's account using the .delete() method.
![delete feature]()

### Links to code:
* SQLite: [AndroidManifest.xml]()
* CameraActivity: [CameraActivity.java]()
* AudioRecorder: [AudioRecorder.java]()
* Firebase: [HomeActivity.java]()
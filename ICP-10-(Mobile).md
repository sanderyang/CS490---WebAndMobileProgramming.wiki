# Summary:

For this assignment, I edited a partially completed app provided by the instructor. We had 5 TODO instructions in the QueryUtils.java file, EarthquakeActivity.java file, and the AndroidManifest.xml file. This assignment gave us a better understanding of ListViews, HTTP requests in Android, and a bit more practice on intents.

The first instruction was to create a URL from the requestUrl string and make a GET request to it. Taking the requesturl parameter, I created a URL and established connection.

![requestURL HTTP GET](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP10%20Screenshots/TODO1.jpg)

Next, if the HTTP URL request connection returned successful (200), then I would take the input and append it to my jsonResponse string. I created another method called **getInputData** using the reference given on the powerpoint to parse through the data using String builder, BufferReader, and InputStream.
![Parsing through the data](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP10%20Screenshots/TODO2.jpg)

Following that, I went through the data and added the required data needed in my earthquake array: "place", "mag", "url", and "title:".
![Specific data from URL request](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP10%20Screenshots/TODO3.jpg)

For this assignment, I changed the total number of JSON objects from 10 to 5. I also completed the remaining code so that anytime a user clicked on the particular index of the listview, the user would be directed to the site using an intent.
![Intent to Chrome](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP10%20Screenshots/TODO4.jpg)

Lastly, the most important item to include is giving the application access to the internet.
![Internet permission](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP10%20Screenshots/InternetPerm.jpg)

This was the final product displayed in my emulator:

![Main Activity App](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP10%20Screenshots/App1.jpg)
![Chrome URL](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP10%20Screenshots/App2.jpg)


### Links to code:
* AndroidManifest: [AndroidManifest.xml](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP-10/app/src/main/AndroidManifest.xml)
* QueryUtils: [QueryUtils.java](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP-10/app/src/main/java/com/example/earthquake/QueryUtils.java)
* EarthquakeActivity: [EarthquakeActivity.java](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP-10/app/src/main/java/com/example/earthquake/EarthquakeActivity.java)
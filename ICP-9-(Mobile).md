# Summary:

For this assignment, I edited a partially completed app provided by the instructor. I changed the app to order pizza (instead of coffee) and toppings (instead of add-ons). I also added some additional functionality such as another activity and giving the customer an option to receive a confirmation email. This assignment provided me with information on how to use Linear Layouts, implicit intents, and explicit intents.

The most important thing that I needed to add was the app's permission to use the internet, so I added that tag in the Android Manifest xml file. Following that, I began adding buttons in the MainActivities XML file. Since it was already using a vertical Linear Layout, I just added an additional  child Linear Layout and incorporated the buttons. 
![Child Linear Layout](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP9%20Screenshots/AddedButtonsXML.jpg)

Next, I added some login in the MainActivity.java by changing a lot of minor details to reflect that this was a pizza ordering app instead of a coffee ordering app. The "ORDER" button logic needed to be added since the initial app did not have that, so I added some logic. I ended up using a dialog box to ask if the customer would like to email themselves a receipt. If so, the app would open up some type of email service (email, outlook, gmail) and the order details would be inserted in the email (sender email, subject line, email body). If the user chooses not to receive the email confirmation, the order would still be submitted. 
![Send Email Logic](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP9%20Screenshots/SendEmailLogic.jpg)

The user also had the ability to view their order summary by clicking on the "ORDER SUMMARY" button. This would open up a new activity using the explicit intent and pass data from the MainActivity to the OrderSummaryActivity.
![Order Summary Button Logic](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP9%20Screenshots/OrderSummaryLogic.jpg)

The final piece was creating a new activity called the OrderSummaryActivity and creating it's XML file. Using Linear Layouts, I created a simple XML file with a few TextViews and a button. In the .java file, I took that passed data (the order summary string from the MainActivity) and inserted that in the body of the screen (the middle TextView ). Lastly, I included logic for the button to close the current activity and head on back to the MainActivity.
![Order Summary Activity Logic](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP9%20Screenshots/OrderSummaryActivity.jpg)


This was the final product displayed in my emulator:

![Main Activity Order Pizza App](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP9%20Screenshots/PizzaApp1.jpg)
![Send Confirmation Email](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP9%20Screenshots/PizzaApp2.jpg)
![Order Summary App Activity](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP9%20Screenshots/PizzaApp3.jpg)


### Links to code:
* MainActivity XML: [MainActivity XML](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP_9/app/src/main/res/layout/activity_main.xml)
* MainActivity JAVA: [MainActivity JAVA](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP_9/app/src/main/java/com/example/pizzaapp/MainActivity.java)
* OrderSummary XML: [OrderSummary XML](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP_9/app/src/main/res/layout/activity_order_summary.xml)
* OrderSummary JAVA [OrderSummary JAVA](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP_9/app/src/main/java/com/example/pizzaapp/OrderSummary.java)
* Manifest File: [AndroidManifest.xml](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP_9/app/src/main/AndroidManifest.xml)
* res files: [Resource files](https://github.com/sanderyang/CS490---WebAndMobileProgramming/tree/master/Source/ICP_9/app/src/main/res)
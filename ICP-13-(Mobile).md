# Summary:

For this assignment, I edited a partially completed app provided by the instructor. We had to implement the text-to-speech and speech recognizer for this medicine mobile app. If the user had asked one of the 4 questions provided on the assignment, the mobile app would be able to respond to the 4 questions. This assignment gave us some experience in dealing with text-to-speech. It was also very interesting, especially if I ever wanted to continue working on my mobile application.

The first thing that needed to be done was to create a shared preferences to store the user's names and the text-to-speech element. 

![Initializing TTS](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP13%20Screenshots/InitializeTTS.jpg)

Once we created the TTS element, the first thing we needed to do was to get the mobile application to say "Hello". Along with that, we would set the text on the mobile app screen to display the TTS response. Many of the remaining logic was similar in that way: to get the TTS to listen to keywords, respond, and set the text of the mobile app screen to that of the TTS response.

Following that, we now designed the logic of the TTS:
1. If the user clicks the mic button and responds with a "hello", the mobile app would ask for the user's name. Once the user responds with "My name is _____." The mobile app would take the name and store it in the shared preferences so it can retrieve that at anytime.
2. If the user clicks the mic button and asks, "I am not feeling well. What should I do?". The TTS would be able to recognize the keyword "not feeling well" and respond with "I can understand. Please tell me your symptoms in short".
3. If the user clicks the mic button and says, "Thank you my Medical Assistant". The TTS would be able to recognize the keyword "thank you" and respond with "Thank you too (user's name from the shared preferences). Take care.".
4. If the user clicks the mic button and asks, "What time is it?". The TTS would be able to recognize the keyword "time" and respond with "The time is ______" by getting the current time using the SimpleDateFormat now.
5. If the user clicks the mic button and asks, "What medicines should I take?". The TTS would be able to recognize the keyword "medicine" and respond with "I think you have a fever. Please take this medicine."
6. I also implemented a catch all for questions that are not recognized and to respond with a list of allowed questions for the user to ask.

![Mobile App Text-To-Speech Logic](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP13%20Screenshots/TTSLogic.jpg)


This was the final product displayed in my emulator:

![What is your Name?](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP13%20Screenshots/WhatIsYourName.jpg)
![I am not feeling well.](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP13%20Screenshots/NotFeelingWell.jpg)
![What medicines should I take?](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP13%20Screenshots/Medicine.jpg)
![What time is it?](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP13%20Screenshots/Time.jpg)
![Thank you](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Documentation/ICP13%20Screenshots/ThankYou.jpg)


### Links to code:
* MainActivity: [MainActivity.java](https://github.com/sanderyang/CS490---WebAndMobileProgramming/blob/master/Source/ICP_13/SpeechToText/app/src/main/java/com/vijaya/speechtotext/MainActivity.java)
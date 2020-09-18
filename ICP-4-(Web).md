# Summary:

This assignment had 2 parts:
1. Write an object-oriented Javascript script to implement the correct usage of hovering over images on a HTML page.
2. Use a type of API request method to access Github's API's for a github user's details (name, ID, picture, and link).

***
## Part 1:
Before working on the assignment, the first item that needs to be done is to add JQuery so that it can be used. I added the script for the latest JQuery from https://code.jquery.com/ to my HTML file.
![](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP4%20Screenshots/JQuery.jpg)

The task is to change the image and the text in the _big box (id = image)_ based on the existing _images (id = preview)_ that the user hover's their mouse over. 
![](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP4%20Screenshots/HoverImage2.jpg)
![](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP4%20Screenshots/HoverImage1.jpg)

First, anytime the user hover's over a _preview_, that _preview_ gets passed into the function **upDate** as an object. We take that object and store it's attributes into variables. Then pass those variables into the _image_ box to be displayed. Secondly, anytime the user hover's over a NON-_preview_, nothing will be displayed in the _image_ box. For that we will use the **unDo** function. Using a similar syntax, we will set the _image_ attributes as empty values.
![](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP4%20Screenshots/JS.jpg)

***
## Part 2:

The task for this assignment is to implement a request for data from a server. For this assignment, I ended up using a HTTP request. With that request, I took the object from the server and parsed through it using JSON.  
![](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP4%20Screenshots/xHTTPRequest.jpg)

If the user's input information has been successfully found within the data, the details would be displayed below the search bar _(id = avatar and information)_. If however there is no user found, a display message will be shown below the search bar as "xyz : No such user.". The code snippets can be view in the image below. JQuery was used to set and change the _avatar_ and _information_ fields.

![](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP4%20Screenshots/showUserNoSuchUser.jpg)

Example of final working site:
![](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP4%20Screenshots/GitNoUser.jpg)
![](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP4%20Screenshots/GitFoundUser.jpg)

### Links to code:
* Part 1 HTML: [HTML file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_4/Assignment%201/hover.html)
* Part 1 CSS: [CSS file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_4/Assignment%201/hover.css)
* Part 1 JS: [JS file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_4/Assignment%201/hover.js)
* Part 2 HTML: [HTML file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_4/Assignment%202/index.html)
* Part 2 CSS: [CSS file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_4/Assignment%202/style.css)
* Part 2 JQuery: [JS file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_4/Assignment%202/jquery.js)
* Part 3 JS: [JS file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_4/Assignment%202/script.js)
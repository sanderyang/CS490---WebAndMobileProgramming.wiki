# Summary:

This assignment had 2 parts:
1. Write an object-oriented Javascript script to implement the correct usage of hovering over images on a HTML page.
2. Use JQuery to access Github's API's for a github user's details (name, ID, picture, and link).

***
## Part 1:
Before working on the assignment, the first item that needs to be done is to add JQuery so that it can be used. I added the script for the latest JQuery from https://code.jquery.com/ to my HTML file.

The task is to change the image and the text in the _big box (id = image)_ based on the existing _images (id = preview)_ that the user hover's their mouse over. 

First, anytime the user hover's over a _preview_, that _preview_ gets passed into the function **upDate** as an object. We take that object and store it's attributes into variables. Then pass those variables into the _image_ box to be displayed.

Secondly, anytime the user hover's over a NON-_preview_, nothing will be displayed in the _image_ box. For that we will use the **unDo** function. Using a similar syntax, we will set the _image_ attributes as empty values.


***
## Part 2:

The task for this assignment is to implement a RESTful API using _______.

The first step is to ________. Before anything can be displayed, the HTTP request code must be 200. Any other code will lead to an incorrect working site.

Next, if the user's information has been successfully found, it will be displayed below the search bar _(id = avatar and information)_. If however there is no user found, a display message will be shown below the search bar as "xyz : No such user.". The code snippets can be view in the image below. JQuery was used to set and change the _avatar_ and _information_ fields.

### Links to code:
* Part 1 HTML: [HTML file]()
* Part 1 CSS: [CSS file]()
* Part 1 JS: [HTML file]()
* Part 2 HTML: [CSS]()
* Part 2 CSS: [CSS]()
* Part 2 JS: [CSS]()
# Summary:

This assignment had 2 parts:
1. Apply the elements of Angular to create a to-do-list.
2. Apply the elements of Angular to create a countdown timer for a user input event.

***
## Part 1:

In order to begin this assignment, we needed to download Angular CLI an Node.js. 

Once the tools were installed, we began working on the methods located in the .ts file (the logic side). Starting with the to-do list, we needed to implement some logic to take input from the user with a text box. Using the SubmitNewItem() function, we pushed this item into an array. Anytime we clicked the delete button, the item would be removed from the array using the deleteItem() function.

![](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP5%20Screenshots/ts.jpg)

Once ready, we moved onto the .html file (the business side) and began implementing our elements. To style the elements, we used the .css file. A majority of the elements were updated using the angular elements {{}}. Along with that, we styled our .html file using CSS.
![](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP5%20Screenshots/html.jpg)
![](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP5%20Screenshots/css.jpg)

The final product turned out well. See below image.

***
## Part 2:

The next part of our assignment was to implement a timer to count down a given date. unfortunately, this was not a complete assignment. I was able to get the HTML and CSS parts of this all down. However, the logic side of implementing dates was not finished. I input a test date of 11/25/2020 11:00:00 and the angular elements did updated, but only when the page was refreshed.

I've attached code snippets of this assignment below:

![](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP5%20Screenshots/2html.jpg)
![](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP5%20Screenshots/2ts.jpg)

Example of final working site:

![Part1](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP5%20Screenshots/1final_n.jpg)
![Part2](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP5%20Screenshots/2final.jpg)

### Links to code:
* Part 1 .CSS file: [CSS file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_5/Assignment1/src/app/app.component.html)
* Part 1 .HTML file: [HTML file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_5/Assignment1/src/app/app.component.css)
* Part 1 .TS file: [TS file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_5/Assignment1/src/app/app.component.ts)
* Part 2 .CSS file: [CSS file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_5/Assignment%202/src/app/app.component.css)
* Part 2 .HTML file: [HTML file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_5/Assignment%202/src/app/app.component.html)
* Part 2 .TS file: [TS file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_5/Assignment%202/src/app/app.component.ts)
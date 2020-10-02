# Summary:

For this assignment, I had to implement a HTTP request for 2 API's.

To begin the project, I had to sign up for a free account through the 2 API's that I needed to get information from: Edamam and FourSquare. Once I gained access, I had to create an app to get my client ID and client Key. 

To begin the project, we had to understand how to GET information from the API's. After reading through all the different types of requests that were possible, I determined my API URL request. I decided to limit my API request to a max of 5 for each user input. Once the API request was sent, I ended up inserting **specific** data from that object into the recipeList and venueList variables using a loop.

![](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP6%20Screenshots/TSfile.jpg)

In order to display the information from the API's, I used a for loop to display all the objects in my recipeList and venueList in my .html file. For the "How to Make" section of the webpage, I displayed the title of the recipe, the link for the recipe, and the image of the recipe. For the "Where to get" section of the webpage, I displayed the name, address, and clickable google map icon for the restaurant.

![](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP6%20Screenshots/RecipeCode.jpg)
![](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP6%20Screenshots/RecipeCode.jpg)

The final product is shown below. I made minor changes to all the .css files. I changed the background image, changed the font color from white to black (given the background being white), changed the color of the header buttons when you hover over it with a mouse, and changed the font-family.

![Final Site](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP6%20Screenshots/Final.jpg)

### Links specifically to "Search-Recipe" files:
* .CSS file: [CSS file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_6/app/search-recipe/search-recipe.component.css)
* .HTML file: [HTML file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_6/app/search-recipe/search-recipe.component.html)
* .TS file: [TS file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_6/app/search-recipe/search-recipe.component.ts)
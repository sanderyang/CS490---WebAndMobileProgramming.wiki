# Summary:

For this assignment, I learned how to use MEAN stack in order to manage books in a Library Management System.

Given some code, we had to finish writing code for the express router to be able to delete and update books in the system. This required knowledge in using methods similar to http requests (such as get, post, put, delete) and also MongoDB's Mongoose methods (such as findIdAndUpdate, findOneAndRemove, etc.). 
![Express Router](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP7%20Screenshots/Router.jpg)

Once the Express section was completed, the next item that I needed to complete was taking and displaying the results on the book-edit component. The first section that I completed was the book-edit.html file, which was exactly the same as the book-create.html file. Following that, I worked on the book-edit.ts file to get the data to display asynchronously.
 
![tsFile](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP7%20Screenshots/ts%20file.jpg)

Next, I tested the website in conjunction with MongoDB to ensure that the data was being updated on the site and in the database. Below is an example of updating a book's title. 

![Update1](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP7%20Screenshots/Update1.jpg)
![Update2](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP7%20Screenshots/Update2.jpg)

All in all, the final site turned into a success. The example below shows an example of the Library Management System with 2 books.

![Final Site](https://github.com/sanderyang/sy-CS4900002/blob/master/Documentation/ICP7%20Screenshots/BookList.jpg)

### Links specifically to "Routes" folder:
* .JS file: [JS file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_7%20part2/LibraryManagementSystem/routes/book.js)

### Links specifically to "Book-edit" files:
* .HTML file: [HTML file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_7%20part2/LibraryManagementSystem/src/app/book-edit/book-edit.component.html)
* .TS file: [TS file](https://github.com/sanderyang/sy-CS4900002/blob/master/Source/ICP_7%20part2/LibraryManagementSystem/src/app/book-edit/book-edit.component.ts)
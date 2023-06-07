Welcome to the expressBookReviews wiki!

# The Coursera Books Project 
is a web application built using Node.js and Express.js. It allows users to browse, search, and manage a collection of books. The main file, index.js, serves as the backbone of the application, handling incoming requests, routing them to the appropriate endpoints, and executing the corresponding actions.

The index.js file enables users to retrieve the complete book list, search for books by titles or authors, and access detailed information about individual books. Users can register and log in to the system, which facilitates personalized experiences and book recommendations.

Users can also add and modify book reviews, contributing to a community of book enthusiasts. The system allows users to delete their own reviews, giving them control over their contributions.

To enhance performance, the index.js file uses asynchronous operations and promises for efficient data retrieval and external API calls. This ensures smooth and responsive interactions, even with large book databases and complex search operations.

The project includes the booksdb.js file, which serves as the data source for book information, and the userdb.json file for managing user-related information. These files can be expanded and updated to accommodate more books and additional user attributes or preferences.

Overall, the Coursera Books Project showcases the capabilities of Node.js, Express.js, and JSON data management in creating a feature-rich web application for book enthusiasts. It provides an intuitive and efficient way for users to explore, review, and engage with a vast library of books.

## The index.js file serves as the main entry point for the Coursera Books Project. 

Let's explore and explain the different sections and functionalities of this file:

Importing Dependencies:
javascript
Copy code
const express = require('express');
const bodyParser = require('body-parser');
The project relies on the Express.js framework for building the server, and the body-parser middleware for parsing JSON data. These dependencies are imported at the beginning of the file.

Creating the Express Application:
javascript
Copy code
const app = express();
app.use(bodyParser.json());
An instance of the Express application is created, and the bodyParser.json() middleware is used to parse incoming JSON data.

Importing the Book Database:
javascript
Copy code
const books = require('./booksdb');
The booksdb.js file, which contains an array of book objects, is imported. This file serves as the database for book-related information in the project.
<div style="border: 1px solid #ccc; padding: 10px; display: inline-block;">
  <img src="https://user-images.githubusercontent.com/134360221/244002023-0b47aee1-47a7-4613-8083-c6caffb946f3.png" alt="task1" width="300px">
</div>

### Task 1: Get the Book List:


[![task1](https://github-production-user-asset-6210df.s3.amazonaws.com/134360221/244002023-0b47aee1-47a7-4613-8083-c6caffb946f3.png){: width="50px"}](https://github-production-user-asset-6210df.s3.amazonaws.com/134360221/244002023-0b47aee1-47a7-4613-8083-c6caffb946f3.png){: width="300px" target="_blank"}


**javascript code**
app.get('/api/books', (req, res) => {
  // Code to exclude the review property from the response
  // and return the list of books without the review
});
This endpoint handles the request to get the list of available books in the shop. It excludes the review property from each book object and returns the list of books without the review.

### Task 2: Get Books Based on ISBN:
**javascript code**
app.get('/api/books/:isbn', (req, res) => {
  // Code to retrieve a specific book based on ISBN
});
This endpoint handles the request to get a book based on its ISBN. It retrieves the book from the database by matching the ISBN parameter and returns the book if found, or an error message if not found.

### Task 3: Get All Books by Author:
**javascript code**
app.get('/api/books/author/:author', (req, res) => {
  // Code to retrieve all books written by a specific author
});
This endpoint handles the request to get all books written by a specific author. It retrieves the books from the database by matching the author parameter (case-insensitive) and returns the list of books or an error message if no books are found.

### Task 4: Get All Books Based on Title:
**javascript code**
app.get('/api/books/title/:title', (req, res) => {
  // Code to retrieve all books with a specific title
});
This endpoint handles the request to get all books with a specific title. It retrieves the books from the database by matching the title parameter (case-insensitive) and returns the list of books or an error message if no books are found.

### Task 5: Get Book Review:
**javascript code**
app.get('/api/books/:isbn/review', (req, res) => {
  // Code to retrieve the review of a specific book based on ISBN
});
This endpoint handles the request to get the review of a specific book based on its ISBN. It retrieves the book from the database by matching the ISBN parameter and returns the review if found, or an error message if not found.

### Task 6: Register New User:
**javascript code**
app.post("/api/users/register", (req, res) => {
  // Code to register a new user
});
This endpoint handles the request to register a new user. It expects the email and password in the request body and saves the user information. In the example provided, it logs the user details to the console and sends a success message as the response.

### Task 7: User Login:
**javascript code**
app.get("/api/users/login", (req, res) => {
  // Code to perform user login
});
This endpoint handles the request for user login. It expects the email and password in the request body, checks the provided credentials against the registered users' information, and sends a success message or an error message as the response.

### Task 8: Add or Modify Book Review:
**javascript code**
app.post('/api/books/:isbn/review', (req, res) => {
  // Code to add or modify a book review based on ISBN
});
This endpoint handles the request to add or modify a book review based on the book's ISBN. It expects the review data in the request body, finds the book by ISBN, and adds or modifies the review property of the book accordingly. In the provided example, it logs the review to the console and sends a success message as the response.

### Task 9: Delete Book Review:
**javascript code**
app.delete('/api/books/:isbn/review', (req, res) => {
  // Code to delete a book review based on ISBN
});
This endpoint handles the request to delete a book review based on the book's ISBN. It finds the book by ISBN and removes the review property. In the provided example, it logs the review deletion to the console and sends a success message as the response.

### Task 10: Search Books:
**javascript code**
app.get('/api/search', (req, res) => {
  // Code to search books based on different criteria
});
This endpoint handles the request to search books based on different criteria. It expects query parameters in the request URL to specify the search criteria (e.g., ISBN, author, title, or a general search term). It searches the books database and returns the matched books or an error message if no books are found.

Starting the Server:
**javascript code**
app.listen(5000, () => {
  console.log('Server started on port 5000');
});
Finally, the server is started on port 5000, and a message is logged to the console indicating that the server is running.

These are the main sections and functionalities of the index.js file in the Coursera Books Project. It serves as the central controller for handling HTTP requests, interacting with the book and user databases, and providing appropriate responses to the client.
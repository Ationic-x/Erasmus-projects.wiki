# How Works
1. Start Node.js and Mongo.db
2. Open a terminal and go to folder directory CD /path/of/the/folder
3. Run node app.js
4. Start postman and use methods
5. Methods
   * [Get all books **GET http://localhost:5000/v1/books**](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf%23HowWorks%23GET#obtain-all-books)
   * [Filter books by any parameter **GET http://localhost:5000/v1/books[?parameter1=value&parameterN=value**]](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf%23HowWorks%23GET#obtain-books-filtered-by-any-parameter)
   * [Filter books by ID **GET http://localhost:5000/v1/books/[id]**](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf%23HowWorks%23GET#obtain-books-by-id)
   * [Add a book **POST http://localhost:5000/v1/books**]()
   * [Update a book **PUT http://localhost:5000/v1/books/[id]**]()
   * [Delete a book **DELETE http://localhost:5000/v1/books/[id]**]()
   * [Delete all books **DELETE http://localhost:5000/v1/books**]()
6. Extra: if you want testing without make a data base you have a example data base **ExampleData.js** with 5 books and her values, only need to import it to [mongoDB]().
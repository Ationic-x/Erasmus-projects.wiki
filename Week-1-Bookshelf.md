# Index
* [Objective](Week-1-Bookshelf%23Objective)
* [How works](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf%23HowWorks)
  * [Obtain books & filter](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf%23HowWorks%23GET)
  * [Add books]()
  * [Update books]()
  * [Delete book & all books]()
  * [Database]()
* [Dependencies & requirements]()
* [Webgraphy]()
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
## Objective
The objective of this project is make a REST-API where can modify a database of books: add, delete, modify, filter...
## Obtain books & filter
### Obtain all books
**GET http://localhost:5000/v1/books**
#### Code
##### Check and put
```
1. app.get('/v1/books',async (req, res) => {
2.     const filters = req.query
3.     const books = await book.find()
4.     if (Object.keys(filters)[0] === undefined) {
5.     return res.send(books)
6.     }
```
> _2. Put filters of the query into a constant  
> _3. Returns the information of MongoDB into a constant  
> _4. Check if the query is empty  
> _5. 4.True: return all the information of MongoDB (put before in a constant)

### Obtain books filtered by any parameter
**GET http://localhost:5000/v1/books[?parameter1=value&parameterN=value]**
#### Code
##### Record index data
```
1. else {
2.        var index = [
3.            ['id'],
4.            ['title'],
5.            ['author'],
6.            ['cover'],
7.            ['price'],
8.            ['desc'],
9.        ]
10.       var web = []
11.       //Filter by query
12.       if (filters.id) {
13.           for (var i = 0; books[i] !== undefined; i++) {
14.               const idRe = new RegExp(Number(filters.id), 'i')
15.               var search = idRe.exec(books[i]._id)
16.               if (search != null) {
17.                   index[0].push(i)
18.               }
19.        } else {
20.            for (var i = 0; books[i] !== undefined; i++) {
21.                    index[0].push(i)
22.                }
23.        }
```
> _1. Continuation of the previous code  
> _2. Array of the book parameters  
> _10. Initialization of array used after  
> _12. Check if you have filtered by id  
> _13. 12.True: repeat the same times that books have our database  
> _14. Convert filtered id into a number and regexp with insesitive case of match  
> _15. Check if that value are in the database  
> _16. Logical function  
> _17. 16.True: put the index value of the book inside the array of parameters in id parameter  
> _20. 12.False: fill the array of parameters in id parameter  
* Repeat this process for every parameter with little changes.  
#### Code
##### Check that the properties are real and multiple filtering
```
1.  var j = 0
2.          for (var i = 0; Object.keys(filters)[i] !== undefined; i++) {
3.              if (Object.keys(filters)[i] === ('id') ||
4.              Object.keys(filters)[i] === ('title') ||
5.              Object.keys(filters)[i] === ('author') ||
6.              Object.keys(filters)[i] === ('cover') ||
7.              Object.keys(filters)[i] === ('price') ||
8.              Object.keys(filters)[i] === ('desc')) {
9.                  for (var j ; books[j] !== undefined; j++) {
10.                     if (index.filter(book => book.includes(j)).length === 6) {
11.                        web.push(books[j])
12.                    }
13.                }
14.            } else {
15.                return res.status(404).json({ success: false, msg: `Use the corrects parameters` })
16.            }
17.        }
```
> _1. Define a variable  
> _2. Repeat the same times that parameters searched  
> _3. Search if that parameter exist, only can be: id, title, author, cover, price or desc  
> _9. 3.True: repeat the same times that books have the database  
> _10. Check if the array of parameters have a lenght 6 for the book with index n  
> _11. 10.True: uses the array initializate previously and put the book with index n  
> _15. 3.False: returns status 404 with a fail message, end the function  
#### Code
##### Responses
```
1.     if (web[0] === undefined) {
2.         return res.status(404).json({ success: false, msg: `Use the corrects parameters` })
3.     }
4.     return res.send(web)
```
> _1. Check if array web dont have books filtered  
> _2. 1.True: returns status 404 with a fail message, end the function  
> _3. 4.False: returns all the books filtered  
### Obtain books by id
**GET http://localhost:5000/v1/books/[id]**
#### Code
##### Record index data
```
1. app.get('/v1/books/:id',async (req, res) => {
2.     const { id } = req.params
3.     const books = await book.find()
4.     const singleProduct = books.find((product) => product._id === Number(id))
5.     //Responses
6.     if (!singleProduct) {
7.         return res.status(404).json({ success: false, msg: `The book with id ${id} does not exist` })
8.     }
9.     return res.send(singleProduct)
10. })
```
> _1. Define parameter searched like id  
> _2. Assign a constant  
> _3. Returns the information of MongoDB into a constant  
> _4. Check if there is a book with the same id searched and assign to a constant  
> _6. Check if the value of the constant not exist  
> _7. 6.True: returns status 404 with a fail message, end the function  
> _9. 6.False returns the book with assigned id  
# Index
* [Objective](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#objective)
* [How works](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#how-works)
  * [Obtain books & filter](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#obtain-books--filter)
  * [Add book](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#add-a-book)
  * [Update book](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#add-a-book)
  * [Delete book & all books](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#add-a-book)
  * [Database](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#database)
* [Dependencies & requirements](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#dependencies--requirements)
* [Webgraphy](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#dependencies--requirements)
# Objective
The objective of this project is make a REST-API where can modify a database of books: add, delete, modify, filter...
# How Works
1. Starts Node.js and Mongo.db
2. Open a terminal and go to folder directory CD /path/of/the/folder
3. Runs node app.js
4. Starts postman and use methods
5. Methods
   * [Get all books **GET http://localhost:5000/v1/books**](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#obtain-all-books)
   * [Filter books by any parameter **GET http://localhost:5000/v1/books[?parameter1=value&parameterN=value**]](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#obtain-books-filtered-by-any-parameter)
   * [Filter books by ID **GET http://localhost:5000/v1/books/[id]**](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#obtain-books-by-id)
   * [Add a book **POST http://localhost:5000/v1/books**](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#add-a-book)
   * [Update a book **PUT http://localhost:5000/v1/books/[id]**](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#add-a-book)
   * [Delete a book **DELETE http://localhost:5000/v1/books/[id]**](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#delete-a-book)
   * [Delete all books **DELETE http://localhost:5000/v1/books**](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#delete-all)
6. Extra: if you want testing without make a data base you have a example data base **ExampleData.js** with 5 books and her values, only need to import it to [mongoDB]().
## Obtain books & filter
### Obtain all books
**GET http://localhost:5000/v1/books**
#### Code
##### Check & put
```
1. app.get('/v1/books',async (req, res) => {
2.     const filters = req.query
3.     const books = await book.find()
4.     if (Object.keys(filters)[0] === undefined) {
5.     return res.send(books)
6.     }
```
> _2. Put filters of the query into a constant  
> _3. Store the information of MongoDB into a constant  
> _4. Checks if the query is empty  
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
> _12. Checks if you have filtered by id  
> _13. 12.True: repeat the same times that books have our database  
> _14. Convert filtered id into a number and regexp with insesitive case of match  
> _15. Checks if that value are in the database  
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
15.                return res.status(400).json({ success: false, msg: `Use the corrects parameters` })
16.            }
17.        }
```
> _1. Define a variable  
> _2. Repeat the same times that parameters searched  
> _3. Search if that parameter exist, only can be: id, title, author, cover, price or desc  
> _9. 3.True: repeat the same times that books have the database  
> _10. Checks if the array of parameters have a lenght 6 for the book with index n  
> _11. 10.True: uses the array initializate previously and put the book with index n  
> _15. 3.False: returns status 400 with a fail message, end the function  
#### Code
##### Responses
```
1.     if (web[0] === undefined) {
2.         return res.status(400).json({ success: false, msg: `Use the corrects parameters` })
3.     }
4.     return res.send(web)
```
> _1. Checks if array web dont have books filtered  
> _2. 1.True: returns status 400 with a fail message, end the function  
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
7.         return res.status(400).json({ success: false, msg: `The book with id ${id} does not exist` })
8.     }
9.     return res.send(singleProduct)
10. })
```
> _1. Define parameter searched like id  
> _2. Assign a constant to parameter  
> _3. Store the information of MongoDB into a constant  
> _4. Checks if there is a book with the same id searched and assign to a constant  
> _6. Checks if the value of the constant not exist  
> _7. 6.True: returns status 400 with a fail message, end the function  
> _9. 6.False returns the book with assigned id  
## Add a book
**PUT http://localhost:5000/v1/books/[id]**
#### Check & create
```
1. app.post('/v1/books',async (req, res) => {
2.     //Request and check
3.     const info = req.body
4.     const books = await book.find()
5.     if (!info.id || !info.title || !info.author || !info.cover || !info.price || !info.desc) {
6.         return res.status(400).json({ success: false, msg: 'Please provide all the information' })
7.     }
8.     const singleProduct = books.find((product) => product._id === Number(info.id))
9.     if (!(info.price > 0)) {
10.        return res.status(400).json({ success: false, msg: 'Please use a correct value for the price' })
11.    } else if (singleProduct || !(info.id > 0)) {
12.        return res.status(400).json({ success: false, msg: 'Please use a valid id' })
13.    }
14.    //Add
15.    await book.create({
16.        _id: Number(info.id),
17.        title: info.title,
18.        author: info.author,
19.        cover: info.cover,
20.        price: Number(info.price),
21.        desc: info.desc,
22.    })
23.    const update = await book.find()
24.    const New_book = update[books.length]
25.    return res.status(201).json({ success: true, msg: 'Added book', New_book})
26. })
```
> _3. Store all the parameters of the new book  
> _4. Store the information of MongoDB into a constant  
> _5. Checks if one parameter was not introduce  
> _6. 5.True: returns status 400 with a fail message, end the function  
> _8. 5.False: checks if there is a book with the same id searched and assign to a constant  
> _9. Checks if price is not higher than 0  
> _10. 9.True: returns status 400 with a fail message, end the function  
> _11. 9.False: Checks if the value of the constant exist and id is not higher than 0  
> _12. 11.True: returns status 400 with a fail message, end the function  
> _15. 11.False: Starts function create with the parameters given previously
> _23. Store all the parameters of the books plus the new book
> _24. Constant with the new book defined by her index  
> _25. returns status 201 with the book, end the function  
## Update books
### Update book
**PUT http://localhost:5000/v1/books/[id]**
#### Code
##### Check & modify
```
1.  app.put('/v1/books/:id', async (req, res) => {
2.      //Call all data
3.      const books = await book.find()
4.      const { id } = req.params
5.      const info = req.body
6.      const index = books.findIndex(book => book._id === Number(id))
7.      const Outdaded_Book = books[index]
8.      var title = info.title
9.      var author = info.author
10.     var cover = info.cover
11.     var price = Number(info.price)
12.     var desc = info.desc
13.     //Check
14.     if (index < 0) {
15.         return res.status(400).json({ success: false, msg: `No book with id ${id}` })
16.     }
17.     if (!(info.price > 0)) {
18.         return res.status(400).json({ success: false, msg: 'Please use a correct value for the price' })
19.     }
20.     //Update
21.     if (!info.title) { title = books[index].title }
22.     if (!info.author) { author = books[index].author }
23.     if (!info.cover) { cover = books[index].cover }
24.     if (!info.price) { price = Number(books[index].price) }
25.     if (!info.desc) { desc = books[index].desc }
26.     if (info.id === id || !info.id) {
27.         await book.updateOne({ _id: id},
28.             {
29.             _id: Number(id),
30.             title: title,
31.             author: author,
32.             cover: cover,
33.             price: price,
34.             desc: desc,
35.         })
36.         const update = await book.find()
37.         const Updated_Book = update[index]
38.         return res.status(201).json({ success: true, msg: 'Change done', Outdaded_Book, Updated_Book })
39.     } return res.status(400).json({ success: false, msg: `Don't matches id ${id} and id ${info.id}` })
40. })
```
> _1. Define parameter searched like id  
> _3. Store the information of MongoDB into a constant    
> _4. Assign a constant to parameter  
> _5. Store all the parameters of the updated books  
> _6. Define into a constant the index of the book searched by id  
> _7. Store into a constant the outdated book  
> _8. Split parameters of the update book into variables  
> _14. Checks if index is lower than 0  
> _15. 14.True: returns status 400 with a fail message, end the function  
> _17. 14.False: checks if the update value of price is not higher than 0  
> _18. 17.True: returns status 400 with a fail message, end the function  
> _21. 17.False: checks and change update value in the variables for the default value if the parameter are empty, repeat for every parameter  
> _26. Checks if the searched id is the same to the update id and if id does not exist  
> _27. 26.True: Starts function uptade one book by id  
> _29. Parameters to change  
> _36. Store all the parameters of the books plus the new book  
> _37. Constant with the updated book defined by her index  
> _38. Returns status 201 with the outdated book and updated book, end the function  
> _39. 26.False: returns status 400 with a fail message, end the function
## Delete book & all books
### Delete a book
**DELETE http://localhost:5000/v1/books/[id]**
#### Code
##### Check & delete
```
1.  app.delete('/v1/books/:id', async (req, res) => {
2.      const { id } = req.params
3.      const books = await book.find()
4.      //Cheack and searh book index
5.      const index = books.findIndex(book => book._id === Number(id))
6.      if (index < 0) {
7.          return res.status(400).json({ success: false, msg: `No book with id ${id}` })
8.      }
9.      const Deleted_Book = books[index]
10.      //Delete
11.     await book.deleteOne({_id: id})
12.     return res.status(201).json({ success: true, msg: 'Deleted', Deleted_Book})
13. })
```
> _1. Define parameter searched like id  
> _2. Assign a constant to parameter  
> _3. Store the information of MongoDB into a constant  
> _5. Define into a constant the index of the book searched by id  
> _6. Check if the index is lower than 0
> _7. 6.True: returns status 400 with a fail message, end the function  
> _9. 6.False: Store the book to delete
> _11. Starts function delete one book by id  
> _12. Returns status 201 with the deleted book, end the function  
### Delete all
**DELETE http://localhost:5000/v1/books**
#### Code
##### Delete
```
1. app.delete('/v1/books/', async (req, res) => {
2.     await book.remove({})
3.     return res.status(201).json({ success: true, msg: 'All books was delete' })
4. })
```
> _2. Starts function remove all database  
> _3. Returns status 201 with sucess message, end the function  
## Database
### Path of database
**mongodb://localhost/booksdb**
#### Code
##### Generate & export
```
1.  const bookSchema = new mongoose.Schema({      
2.      _id: Number,
3.      title: String,
4.      author: String,
5.      cover: String,
6.      price: Number,
7.      desc: String,
8.  })
9.
10. const book = mongoose.model('Book', bookSchema)
11. 
12. export default book
```
> _1. Make a new schema with mongoose and store in a constant  
> _2. Define parameters of the schema and types  
> _10. Make a model for the schema and store in a constant  
> _12. Export the previous constant  
# Dependencies & requirements
- Dependencies
  - Node.js v.16.14.2
    - Express v.4.17.3
    - Mongoose v.6.2.9
- Reqirements  
  - Mongodb (at localhost)
  - Postman or similar (e.g Insomnia)
  - Node.js
# Webgraphy
- Provided
  - https://www.youtube.com/watch?v=Oe421EPjeBE (Useful video to learn basic concepts, especially the github)
    - https://github.com/john-smilga/node-express-course (Great to test and see calmly the code)
  - https://www.youtube.com/watch?v=o3ka5fYysBM (Not so useful than others (for me) but at least learns things)
- Searched
  - https://stackoverflow.com/questions (A big repository of problems resolves for others that sometimes are similar to me)
  - https://www.youtube.com/watch?v=DZBGEVgL2eE (Basics of mongoose, principally I consulted the first part of the video)
  - https://www.youtube.com/watch?v=YMJEAFVl63E (Fast video but in spanish about learn what is and how works Postman)
  - https://nodejs.org/es/docs/ (Node.js docs, principally to known if exist x function)
  - https://www.tutorialsteacher.com/nodejs/ (Tutorial of how to use Node.js have examples so I can compare my syntax)
  - https://medium.com/geekculture/how-to-send-forms-data-with-fetch-using-get-post-put-delete-and-catching-with-express-js-bfdb85b99709 (Tutorial of express.js with examples)
  - https://www.tabnine.com/code (Great to search examples of code)
  - https://www.codegrepper.com/code-examples/javascript/frameworks/nodejs (Similar to the previous)
  - https://medium.com/swlh/how-to-install-and-use-mongoose-with-node-js-for-mongodb-4cbe973ee3f4 (Basic tutorial to learn use mongoose)
  - https://www.educative.io/ (Tutorials of a great amount of questions in programming)
  - https://www.w3schools.com/ (Ever is good remember the fundamentals of javascript)
# Index
* [Objective](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#objective)
* [How works](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#how-works)
  * [Obtain books & filter](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#obtain-books--filter)
  * [Add book](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#add-a-book)
  * [Update book](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#add-a-book)
  * [Delete book & all books](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#add-a-book)
  * [Send data](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#send-data)
  * [Database](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#database)
* [Dependencies & requirements](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#dependencies--requirements)
* [Webgraphy](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#dependencies--requirements)
# Objective
The objective of this project is make a REST-API where can modify a database of books: add, delete, modify, filter...
For this task I am going to use Node.js like environment, with the node package manager I going to install first of all express to manage our API, specially for the router and port to listen the request and send responses, after that I put all the data in database and for the management in node.js I going to use mongoose, with that I can easily call, filter, create, update my database where is the books.
# How Works
1. Starts **Node.js** and **Mongo.db**
2. Open a terminal and go to folder directory **CD /path/of/the/folder**
3. Runs **node index.js**
4. Starts **postman** and use methods
5. Methods
   * [Get all books **GET http://localhost:5000/v1/books**](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#obtain-all-books)
   * [Filter books by title**GET http://localhost:5000/v1/books?title=[something]**](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#obtain-books-filtered-by-any-parameter)
   * [Filter books by ID **GET http://localhost:5000/v1/books/[id]**](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#obtain-books-by-id)
   * [Add a book **POST http://localhost:5000/v1/books**](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#add-a-book)
   * [Update a book **PUT http://localhost:5000/v1/books/[id]**](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#add-a-book)
   * [Delete a book **DELETE http://localhost:5000/v1/books/[id]**](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#delete-a-book)
   * [Delete all books **DELETE http://localhost:5000/v1/books**](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#delete-all)
6. Extra: if you want testing without make a data base you have a example data base **ExampleDB.js** with 5 books and her values, only need to import it to [mongoDB](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-1-Bookshelf#database).
## Obtain books & filter
**GET http://localhost:5000/v1/books**
**GET http://localhost:5000/v1/books?title=[something]**
### Obtain books & obtain books by title
#### Code
```
export async function getb (req, res) {
    if (Object.entries(req.query).length){
        if (req.query.title === undefined){
            return res.send()
        }
        return res.send(await book.find({ title: { $in: [ new RegExp(req.query.title, 'i') ] }}))   
    }
    return res.send(await book.find())
}
```
Check if we're doing a request and is a title of book, if true send the book/s (RegeExp insensitive case of search) if we're requesting nothing send all the books.
### Obtain book by ID
**GET http://localhost:5000/v1/books/[id]**
#### Code
```
export async function filterb (req, res) {
    return res.send(await book.findById(Object.values(req.params)))
}
```
Return the book with the ID requested (if there isn't blank page).
## Add a book
### Add book
**POST http://localhost:5000/v1/books**
#### Code
```
export async function addb (req, res) {
    const Nbook = req.body
    await book.create({
        _id: Nbook.id,
        title: Nbook.title,
        author: Nbook.author,
        cover: Nbook.cover,
        price: Nbook.price,
        desc: Nbook.desc,
    }, function(err){
        if(err){
            return res.send()
    }
    else{
        return res.send('sucess')
        }
    })
}
```
Get request parameters and create the book with that parameters, if there is a error (certain parameters are not put, numbers changed to strings...), send blank page if not sucess.
## Update books
### Update book by ID
**PUT http://localhost:5000/v1/books/[id]**
#### Code
```
export async function updateb (req, res) {
    const Ubook = req.body
    book.findByIdAndUpdate(Object.values(req.params),
        {
        _id: Ubook.id,
        title: Ubook.title,
        author: Ubook.author,
        cover: Ubook.cover,
        price: Ubook.price,
        desc: Ubook.desc,
    }, function(err){
        if(err){
            return res.send()
        }
        else{
            return res.send('sucess')
        }
    })
}
```
Get requested parameters, find the book with the ID requested and if exist update the book with the parameters, check if there is some error if is true send blank page if not sucess.
## Delete book & all books
### Delete a book by ID
**DELETE http://localhost:5000/v1/books/[id]**
#### Code
```
export async function deleteb (req, res){
    if (await book.findById(Object.values(req.params))) {
        book.deleteOne({_id: Object.values(req.params)}, function(err){
            if(err){
                return res.send()
            }
            else{
                return res.send('sucess')
            }
        })
    }
    return res.send()
}
```
First search if there is a book with the searched ID if not send blank page, if yes run the function deleteOne by the ID parameter, check if there is a error if there is send blank page if not sucesss.
### Delete all
**DELETE http://localhost:5000/v1/books**
#### Code
```
export async function deleteallb (req, res) {
    book.deleteMany({}, function(err){
        if(err){
            return res.send()
        }
        else{
            return res.send('sucess')
        }
    })
}
```
Directly use function deleteMany to delete all, in case of error send blank page if not sucess.
## Send data
All the functions are exported to a file, where is define the port and all router with the method (get, post, put).
### Path of file
./src/books/book.router.js
#### Code
```
router.get('/', BookController.homeb)
router.get('/v1/books', BookController.getb)
router.get('/v1/books/:id', BookController.filterb)

router.post('/v1/books', BookController.addb)

router.put('/v1/books/:id', BookController.updateb)

router.delete('/v1/books', BookController.deleteallb)
router.delete('/v1/books/:id', BookController.deleteb)

router.listen(5000)
```
## Database
### Path of database & schema
**mongodb://localhost/booksdb**
./src/books/book.model.js
#### Code
```
const rstring = {type: String, required: true }
const rnumber = {type: Number, required: true}

const bookSchema = new mongoose.Schema({      
    _id: rnumber,
    title: rstring,
    author: rstring,
    cover: rstring,
    price: rnumber,
    desc: rstring,
})

const book = mongoose.model('Book', bookSchema)

export default book
```
First of all we create a new schema where all the data is required and are defined by string or number, after I create the model and export to be used in the rest of project.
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
  - https://github.com/fatmatto/express-toolkit (Example of project with express-toolkit)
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
  - https://learntutorials.net/it/node-js/topic/10785/route-controller-struttura-del-servizio-per-expressjs (How to strcture a express.js project)
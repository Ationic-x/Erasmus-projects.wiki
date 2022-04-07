# Index
* [Objective](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-2-Express-toolkit-docker#objective)
* [How works](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-2-Express-toolkit-docker#how-works)
   * [Express-toolkit](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-2-Express-toolkit-docker#express-toolkit)
       * [Controller](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-2-Express-toolkit-docker#controller)
       * [Router](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-2-Express-toolkit-docker#router)
       * [Model](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-2-Express-toolkit-docker#model)
   * [Docker](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-2-Express-toolkit-docker#docker)
       * [Dockerfile](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-2-Express-toolkit-docker#dockerfile)
       * [docker-compose](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-2-Express-toolkit-docker#docker-compose)
* [Dependencies & requirements](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-2-Express-toolkit-docker#dependencies--requirements)
* [Webgraphy](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-2-Express-toolkit-docker#webgraphy)
# Objective
The first objective of this project is make the same REST-API of the last week with express-toolkit that is a tool that allow make the REST-API easily and with hooks, default path and more.
Secondly create a docker image of the project, to easily run and development the API.
# How Works
1. Start **Node.js** and **Mongo.db**
1. Open a terminal and go to folder directory **CD /path/of/the/folder**
1. Run **docker-compose up -d --build**
1. Start **postman** and use methods
1. Methods
   * Get all books **GET http://localhost:5000/v1/books**
   * Filter books by **ID GET http://localhost:5000/v1/books/[uuid]**
   * Filter books by any parameter **GET http://localhost:5000/v1/books?[parameter1=value&parameterN=value]**
   * Add a book **POST http://localhost:5000/v1/books**
   * Update a book **PUT http://localhost:5000/v1/books/[uuid]**
   * Delete a book **DELETE http://localhost:5000/v1/books/[uuid]**
   * Delete all books **DELETE http://localhost:5000/v1/books**
## Express-toolkit
Express-toolkit is a tool that allow make a REST-API with express easily, the only that you need is make 3 files controller, router and model, all this file usually don not need a specific configuration, only the default methods with the correct path names.
Obviously the connections and the files must be called in the app.js
### Controller
#### Code
```
'use strict'
const { Controller } = require('express-toolkit')

const { BookModel } = require('./book.model.js')

const BookController = new Controller({
  name: 'book',
  id: 'uuid',
  model: BookModel
})

module.exports = BookController
```
In this file I call the object controller of express-toolkit, the BookModel (of the model file), and create a new controller with a uuid (dependencie tha allow to make unique ids for all the object with a algorithm), the name and all the parameters of the model.
Then exports.
### Router
#### Code
```
'use strict'
const { buildRouter } = require('express-toolkit')

const BookController = require('./book.controller.js')

const BookRouter = buildRouter({
  controller: BookController,
    endpoints: {
      updateByQuery: false,
      count: false,
      patchById: false,
      replaceById: false
    }
})

module.exports = BookRouter
```
In this file I call buildRouter and the BookController, then I make the router with the controller and some rules in the endpoints, deniying some routes that I don not want use.
Then exports routers.
### Model
#### Code
```
import mongoose from 'mongoose'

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
We call mongoose, uuidv4 and Schema from mongoose, then make the Schema like usually with the addition of uuid define like unique and with a default parameters obtained by uuid, then make a model from the Schema and export the boths.
## Docker
Docker is a useful tool to deploy all kind of image easily, making more faster and easy the development with them, to make the image is necesary have a dockerfile and docker-compose (this last because we have multi-container, mongodb and the rest-API)
### Dockerfile
#### Code
```
FROM node:lts-alpine
WORKDIR /usr/src/app
COPY package* ./
RUN npm install
COPY . .
EXPOSE 5000
CMD ["node", "app.js"]
```
In this file I say which version of node I am using and some rules to follow, first the directory where work, copy all the package, then run npm install (to install al dependencies), copy the content from the file to the image, send to the port 5000 and runs node app.js
### docker-compose
#### Code
```
version: '3.4'

services:
  week2bookdocker:
    container_name: week2bookdocker
    restart: always
    build:
      context: .
    ports:
      - 5000:5000
    depends_on:
      - mongo

  mongo:
    container_name: mongo
    image: mongo
    volumes:
      - ./data:/data/db
    ports:
      - 27017:27017
```
First I said the version of the docker compose after I create two services, one for mongo and other to the REST-API.
The REST-API have a name (tag to make easily identify), restart the service always, build in the same path, uses the ports 5000:5000 and depends of the other service (mongo).
In mongo have another name, uses the volume ./data located in /data/db and the port 27017:27017.
# Dependencies & requirements
- Dependencies
  - Node.js v.16.14.2
    - Express v.4.17.3
    - Mongoose v.6.2.9
    - uuid v.8.3.2
- Reqirements  
  - Mongodb (at localhost)
  - Postman or similar (e.g Insomnia)
  - Node.js
  - Docker
# Webgraphy
- Provided
  - https://github.com/fatmatto/express-toolkit (Express-toolkit github)
      - https://www.npmjs.com/package/express-toolkit (Also the website mentioned in the github)
- Searched
  - https://docs.docker.com/ (Documentation of docker)
  - https://stackoverflow.com/questions (A big repository of problems resolves for others that sometimes are similar to me)
  - https://www.mongodb.com/community/forums/ (MongoDB forum for more questions and solutions)
  - https://www.bezkoder.com/docker-compose-nodejs-mongodb/ (Example for reference)
  - https://hevodata.com/learn/docker-nodejs-mongodb/ (Example for reference)
  - https://www.bmc.com/blogs/mongodb-docker-container/ (Example for reference)
  - https://flaviocopes.com/mongodb/#:~:text=log%20and%20the%20database%20is,and%20write%20to%20the%20database. (Example for reference)
  - https://medium.com/swlh/how-to-create-your-first-mern-mongodb-express-js-react-js-and-node-js-stack-7e8b20463e66 (Example with MERN almost equal)
  - https://www.youtube.com/watch?v=BeFT1hcpUPo (Video tutorial)
  - https://www.youtube.com/watch?v=uklyCSKQ1Po (Video tutorial)
  - https://www.youtube.com/watch?v=edPrPcgjTgw (Video tutorial)
  - https://www.youtube.com/watch?v=lzRY5Z59Bso (Video tutorial)
  - https://www.youtube.com/watch?v=tR3C6Dj9sO4 (Video tutorial)
  - https://www.youtube.com/watch?v=0B2raYYH2fE (Video tutorial)
  - https://github.com/sidpalas/devops-directive (Github examples)
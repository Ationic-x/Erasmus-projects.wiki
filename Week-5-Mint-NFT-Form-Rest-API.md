# Index
* [Objective](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#objective)
* [How works](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#how-works)
   * [Set .env variables](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#set-env-variables)
   * [Deploy contract](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#deploy-contract)
   * [Express-toolkit](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#express-toolkit)
       * [Model](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#model)
       * [Router](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#router)
       * [Controller](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#controller)
            * [Web](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#show-web)
            * [Form & Mail](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#after-submit-form)
            * [Store](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#store-file-nftstorage--ipfs)
            * [Collection](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#create-collection)
            * [Mint](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#mint-nft)
   * [Solidity](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#solidity)
       * [Mint contract](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#mint-contract)
       * [Factory pattern](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#factory-pattern)
* [Dependencies & requirements](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#dependencies--requirements)
* [Webgraphy](https://github.com/Ationic-x/Erasmus-projects/wiki/Week-5-Mint-NFT-Form-Rest-API#webgraphy)
# Objective
The objective of this project is bind a big part of the knowledge that I get this last week in one project.
The project consist in make a Tally form (you can uses another form) that sends to my API the data about the form, that works like a contract where you choose between different payments methods with different services (amount of NFTs that the client is allow to mint) and he must puts her email to get mailed with a API-Key; in that moment all her personal data are stored in a database and can be used in postman for Store files and metadata files on IPFS and NFT.Storage, create a collection of NFTs and Mint NFTs, using her API-Key to authenticate.
# How Works
1. Important before all you should make 2 folders inside another one (this happens because github don't allow publish empty folders), the first folder is called **Temporary** and inside **img** and **metadata**.
1. Start **Node.js**, **Mongo.db** and **ngrok** the last with **ngrok http (port used (in my API 5000 default))**
1. Go to your website form, choose webhook option and add the given url by ngrok + **/nfts/port**
1. Go to the file **.env**, fill the parameters with the corresponding (at this moment you don't have contract address).
1. Let's deploy the contract using hardhat **npx hardhat run scripts/deploy-contract.js --network PolygonMumbai** (I'm using Mumbai tesnet so you should change it or get mumbai tokens in some faucets)
1. Copy the returned addres of the contract and end with **.env**.
1. Before nothing go to the path **/scripts/mail.js** and change the email for one of your own.
1. Let's run your API, write **node app.js** at this point you don't need touch more terminals, only if you want see status and console logs.
1. You can acces to the basic website with information in **localhost:5000/nfts** (you also can use the url given by ngrok)
1. Go to your form and submit like a client the form (important, the form model that I'm using have 6 options and the amount to mint and email (with her IDs) this should change for you form model)
1. At this point the email putted was mailed and you have store her data in mongoDB, copy the uuid (that we use like API-Key)
1. Go to postman in **Authorization** uses type **API Key** with Key **APIO_KEY**(or whatever you have) and the value the **uuid**, you have 4 endpoints
   - Store file in IPFS and NFT.Storage **POST http://localhost:5000/nfts/v0/file**
   - Store metada in IPFS and NFT.Storage **POST http://localhost:5000/nfts/v0metadata**
   - Create your collection **POST http://localhost:5000/nfts/v0/collection**
   - Mint your nft **POST http://localhost:5000/nfts/v0/mint**
## Set .env variables
.env is a great library to make more secure things like passwords and address that you don't wat that anybody can read, I use this specially to make a centralize file with sentive data and more secure.
### .env
```
PRIVATE_KEY = "your private key wallet"
NFT_STORAGE_API_KEY = "your api Key on NFT.Storage"
CONTRACT_ADDRESS = "deployed contract address"
EMAIL_PASS = "your email password"
```
Actually I only have 4 parameter, the private of my wallet, the api key generate by NFT.Storage, the contract address after deploy, and my email password for nodemail.
## Deploy Contract
We actually uses two contracts Factory Pattern and a Contract to mint(explained below), with this method you only need deploy a Contract in the blockchain and can be called whener you want, for this task we use hardhat deployment that compile and make easier the task.
### Hardhat-config
```
/**
* @type import('hardhat/config').HardhatUserConfig
*/
require("@nomiclabs/hardhat-ethers");
require('dotenv').config();
const { PRIVATE_KEY } = process.env;
module.exports = {
  defaultNetwork: "PolygonMumbai",
  networks: {
    hardhat: {
    },
     PolygonMumbai: {
      url: "https://rpc-mumbai.maticvigil.com",
      accounts: [PRIVATE_KEY]
    }
  },
  solidity: {
    version: "0.8.12",
    settings: {
      optimizer: {
        enabled: true,
        runs: 200
      }
    }
  },
}
```
This is the basic configuration of a network with hardhat, is important used ethers and dotenv to call the private key parameter.  
I configurated the file in a way that uses the Polygon Mumbai network, you don't need touch nothing of this file (if you want default work)
### Deploy
```
async function deployContract() {
    const ExampleNFT = await ethers.getContractFactory("FactoryNFT")
    const exampleNFT = await ExampleNFT.deploy()
    await exampleNFT.deployed()
    const txHash = exampleNFT.deployTransaction.hash
    const txReceipt = await ethers.provider.waitForTransaction(txHash)
    
    const contractAddress = txReceipt.contractAddress
    console.log("Contract deployed to address:", contractAddress)
}

deployContract()
    .then(() => process.exit(0))
    .catch((error) => {
      console.error(error);
      process.exit(1);
    });
```
Basic deployment of contract, get the contract, deploy although get the transaction to send the correct address.  
The part of below run the function and check for errors, if any exit and send because it fails.  
## Express-toolkit
Express-toolkit is a package that make easier the deploy of a Rest-API using the technologies mongoose and express, I used him specially to make easier, faster and clean the code, but the API don't use some of her functionalities.
### App
```
const express = require('express')
const mongoose = require('mongoose')
const bodyParser = require('body-parser');
const app = express()

app.use(bodyParser.urlencoded({ extended: false}))
app.use(bodyParser.json())
app.use(express.static(__dirname+'/web'));

app.use('/nfts', require('./src/NFT/NFT.router'))

mongoose.connect('mongodb://localhost:27017/ApioNFT',function(err){
    if(err){
        console.error('Can not connect:', err)
    }
    else{
        app.listen(5000, () => {
            console.log('Connected')
        })
    }
})
```
The script nexus that we call with node to run all the api.  
Here I defined the path where is deploy my API (localhost:x/nfts), where is located my mongodb (mongodb://localhost:27017/ApioNFT) and the port (5000), furthemore the urlencoded and json for postman (to make readeable some kind of data sent) and the path of the image file for the endpoint '/' (the website or docs), this is a classic configuration.

***

### Model
```
'use strict'
const mongoose = require('mongoose')
const { stringify } = require('uuid')
const { v4: uuidv4 } = require('uuid')

const { Schema } = mongoose

const rstring = {type: String, required: true }
const rnumber = {type: Number, required: true}

const NFTSchema = new Schema({
  uuid: {
    type: String,
    unique: true,
    required: true,
    default: uuidv4
  },
  formID: {
    type: String,
    unique: true,
    required: true
  },
  email: rstring,
  amount: rnumber,
  index: Number
})

const NFTModel = mongoose.model('NFT', NFTSchema, 'NFTs')

module.exports = { NFTModel, NFTSchema }
```
Basic model of mongodb although I uses uuidv4. 
Firstly we have to variables rstring and rnumber (required string or number), inside the model we have the nex parameter uuid that works like API-key, formID another uuid generate by tally form (uses specially to search the fully event on tally if there is something bad), the user email to contact with him in the future, amount of NFT's that can mint (depend of the service), index used to know inside the array of contracts which is her contract.  
After that exports the model with her name (NFT and NFTs) and schema.

***

### Router
```
'use strict'
const { buildRouter } = require('express-toolkit')
const multer = require('multer')

const NFTController = require('./NFT.controller.js')
const upload = multer()


const NFTRouter = buildRouter({
  controller: NFTController.NFTController,
    endpoints: {
        find: false,
        findById: false,
        create: false,
        updateById: false,
        updateByQuery: false,
        deleteById: false,
        deleteByQuery: false,
        count: false,
        patchById: false,
        replaceById: false
    }
})

NFTRouter.get('/', NFTController.Web)

NFTRouter.post('/form', NFTController.Mail)

const cpUpload = upload.fields([{ name: 'file', maxCount: 1}])
NFTRouter.post('/v0/file', cpUpload, NFTController.PFile)

NFTRouter.post('/v0/metadata', NFTController.PMetada)

NFTRouter.post('/v0/collection', NFTController.PCollection)

NFTRouter.post('/v0/mint', NFTController.PMint)

module.exports = NFTRouter
```
Routers that call middleware and functions in other scripts files, there is compose in two parts the first for express-toolkit the second is the classic of express for personal uses.  
First part I buildrouter using NFTController (from the controller), and we remove from the route all default endpoints we only want localhost:5000/nfts that return a website not for store or search thing in mongodb.  
The second part I created differents methods that call differents scripts of the API.  
First, **get localhost:5000/nfts** : Return the website.  
Second, **post localhost:5000/nfts/form** : Send data of the filled form and return a mail with API-key, this method is never used directly with postman, is used principally in tally form as webhook (for this is necessary ngrok to export your localhost API in a usable public api).  
Third, **post localhost:5000/nfts/v0/file** : Send the file to NFT.Storage and IPFS return the urls, for this part is necessary multer to publish files in form-data also with multer I put that the client is only allowed to send 1 file per post.  
Fourth, **post localhost:5000/nfts/v0/metadata** : Send the metadata to  NFT.Storage and IPFS return the urls (the same as before but without multer).  
Fith, **post localhost:5000/nfts/v0/collection** : Send the name and symbol and is created a collection in the polygon network, return the transaction.  
Sixth, **post localhost:5000/nfts/v0/mint** : Send the wallet and IPFS metadata and the NFT is minted in the polygon network, return the transaction.

***

### Controller
```
'use strict'
const { Controller } = require('express-toolkit')
const fs = require('fs')
const path = require('path')

const { NFTModel } = require('./NFT.model.js')

const Storage = require('../../scripts/store.js')
const CreateCollection = require('../../scripts/collection.js')
const Mint = require('../../scripts/mint.js')
const Mailto = require('../../scripts/mail.js')

const ID = [['15cac03d-b471-4dd7-a7d3-9672f2b1be84', 
'74e24940-ebbe-47e1-9222-5d37a65bfc96', 
'4ed2e475-7d70-4852-83cd-5832037bbb16',
'9c515b70-d881-44d6-8141-164e5195df53',
'14399505-633d-4386-9591-acc0c5f62830',
'f4a82b6a-742a-44e2-b226-e55963139c85'],
[10, 100, 888, 1000, 5000, 10000]]

const NFTController = new Controller({
  name: 'NFT',
  id: 'uuid',
  model: NFTModel
})

.
.
.
.
.
.
.
.

async function ApiAuth(req, res){
  if (!req.headers.apio_key) {
    return res.send('Missing authorization header')
  }
  const auth = await NFTModel.find({'uuid': req.headers.apio_key})
  if(!auth[0]) return res.send('Not authorized')
}

module.exports = {NFTController, Web, PFile, PMetada, PCollection, PMint, Mail}
```
Controller return the controller and all the process inside the method called in the router, we have again split in two parts one the default method for express-toolkit and the second the custom part for the path made before.  
Firstly the controller have a name (NFT), id (uuid) and the model created in the mongodb model.  
Secondly the functions of the endpoints with a auth configuation.  
The auth method check if you have the header APIO_KEY (if not return error message), then check if the API-Key sent exist (if not return erro message). 

***

### Show web
```
async function Web(req,res){
  return res.sendFile(path.join(__dirname, '../../web/index.html'))
}
```
When is called return the website (index.html) stored in the API, this websites is like a very basic Docs.

***

### After submit form
```
const ID = [['15cac03d-b471-4dd7-a7d3-9672f2b1be84', 
'74e24940-ebbe-47e1-9222-5d37a65bfc96', 
'4ed2e475-7d70-4852-83cd-5832037bbb16',
'9c515b70-d881-44d6-8141-164e5195df53',
'14399505-633d-4386-9591-acc0c5f62830',
'f4a82b6a-742a-44e2-b226-e55963139c85'],
[10, 100, 888, 1000, 5000, 10000]]
...   ...   ...   ...   ...   ...   ...
...   ...   ...   ...   ...   ...   ...
...   ...   ...   ...   ...   ...   ...
...   ...   ...   ...   ...   ...   ...
...   ...   ...   ...   ...   ...   ...
...   ...   ...   ...   ...   ...   ...
...   ...   ...   ...   ...   ...   ...
async function Mail(req,res){
  const formID = await req.body.eventId
  const service = await req.body.data.fields[0].value
  const email = await req.body.data.fields[1].value
  const amount = await ID[1][ID[0].indexOf(service)]
  await NFTModel.create({
    formID: formID,
    email: email,
    amount: amount,
  })
  .catch((error) => {
    console.error(error)
    process.exit(1)
  })
  console.log('Stored in database')
  const applicant = await NFTModel.find({'formID': formID})
  await Mailto.Send(email, applicant[0].uuid)
  .catch((error) => {
    console.error(error)
    process.exit(1)
  })
  console.log('Mailed')
  console.log(`Done ${applicant}`)
  return await res.sendStatus(200)
}
```
The form only have two parameters to return, amount of NFTs that can mint and her email, also we get another that the client don't fill the formID (to identify her form in tally).  
I store this three values in const, the only "trouble" is that the amount is returned with the ID of the radio button or checkbox, so I stored the ID in array of two arrays (the first part of the code), the first array the ID and the second the number with the same index to make the conversion.  
After that, we stored that const values in mongodb, then we search inside mongodb using her formID (that's unique) to get her uuid (API-key) at the same time we create data and uuid is generated inside the data, later call the function to send a Mail to the correspondent email and we sent her uuid.  
The nex is check methods, console logs to confirm actions and status 200 to end the queue of tally form and ngrok.
#### Mail script
```
require('dotenv').config()
const { EMAIL_PASS } = process.env

const nodemailer = require('nodemailer')

const transporter = nodemailer.createTransport({
    service: 'Gmail',
    auth: {
      user: 'ationicxeno@gmail.com',
      pass: EMAIL_PASS,
    }
  })


async function Send(email, uuid){
    await transporter.sendMail({
    from: 'ationicxeno@gmail.com',
    to: email,
    subject: 'Confirmation mail',
    text: `Your API Key: ${uuid}`
  })
}

module.exports.Send = Send
```
This is a basic script to send a basic too email, for this task I'm used nodemailer (easy and fast).  
I used a Gmail service, in user I used a email that I made for this kind of things (you must overwrite and use your own) and the pasword inside .env.  
In the part to send email, the function recieve the receiver email and the API-key, from _me_ to _receiver_ subject _whatever_ text _the API-key_.

***

### Store file NFT.Storage + IPFS
```
async function PFile(req,res){
  if (await ApiAuth(req, res)) return
  const bname = await req.files['file'][0].originalname
  const Pname = await req.headers.apio_key + '/' + bname
  const buffer = await req.files['file'][0].buffer.toString('base64')
  await fs.mkdir(`./temporary/img/${req.headers.apio_key}`, {recursive: true}, function (err) {if (err) throw (err)})
  await fs.writeFile(`./temporary/img/${Pname}`, buffer, 'base64', function (err) {if (err) throw err})
  console.log('Created file')
  const CID = await Storage.Store(`img/${Pname}`, bname)
  .catch((error) => {
      console.error(error)
      process.exit(1)
  })
  res.send(`| CID: ${CID} |
  | IPFS URL: ipfs://${CID}/${bname} |
  | URL: https://ipfs.io/ipfs/${CID}/${bname} |
  | Name: ${bname} |
  | Image: <img src="data:image/pngbase64,${buffer}" /> |`)
  return await fs.rm(`./temporary/img/${req.headers.apio_key}`, {recursive: true}, function (err) {if (err) throw err}, console.log("Done"))
}
```
Firstly call auth function (exaplained before).
Then I created 3 const, first one to store the name of the file, the second to store a custom path using the API-Key of the user and third the buffer to create the image inside the API.  
Then I created a directory and the file (this is temporary at the end is going to be deleted), after that call function Store giving the path of the file and the name, this return the CID of the image on IPFS so the API response with the CID, IPFS URL, Name, image and delete the file and folder.
### Store metadata NFT.Storage + IPFS
```
async function PMetada(req,res){
  if (await ApiAuth(req, res)) return
  const b = await req.body
  if (!b.name || !b.image || !b.description) return res.send('Requiered parameters not sent')
  if (b.attributes && (!b.attributes.trait_type || !b.attributes.value)) return res.send ('Requiered parameters not sent')
  const bname = await b.name + '.json'
  const Pname = await req.headers.apio_key + '/' + bname
  await fs.mkdir(`./temporary/metadata/${req.headers.apio_key}`, {recursive: true}, function (err) {if (err) throw (err)})
  await fs.writeFile(`./temporary/metadata/${Pname}`, JSON.stringify(b, null, 4), function (err) {if (err) throw err})
  console.log('Created file')
  const CID = await Storage.Store(`metadata/${Pname}`, bname)
  .catch((error) => {
      console.error(error)
      process.exit(1)
  })
  res.send(`| CID: ${CID} |
  | IPFS URL: ipfs://${CID}/${bname} |
  | URL: https://ipfs.io/ipfs/${CID}/${bname} |`)
  return await fs.rm(`./temporary/metadata/${req.headers.apio_key}`, {recursive: true}, function (err) {if (err) throw err}, console.log("Done"))
}
```
Firstly call auth function (exaplained before).  
Stored the values of the body in a const (b), check that exist name, image and description if not return error message, also if you have a attribute value it must have trait_type and value if not return again error message.  
After passing the checks similar to the store file, I stored in two const the name of the metadata file and the custom path name using the client API-Key, then is created the temporary directory and folder and is sent to the function Store the path and name of the metadata file.  
At the end returns her CID and response to the client with the CID, IPFS URL and URL, and delete file and folder.
#### Store script
```
const { NFTStorage, File } = require("nft.storage")
const fs = require('fs')
require('dotenv').config()

const { NFT_STORAGE_API_KEY } = process.env
var format;

async function Store(n, n2){
    if (n.substring(0, n.indexOf("/")) == 'img'){
        format = 'image/png'
    }
    else{
        format = 'application/json'
    }
    const client = new NFTStorage({ token: NFT_STORAGE_API_KEY })
    const cid = await client.storeDirectory([
        file = new File([await fs.promises.readFile(`./temporary/${n}`)], n2, { type: format }),
    ])
    console.log(cid);
    return cid;
}

module.exports.Store = Store
```
This is a basic function to store files in NFT.Store (you cand found in the docs of NFT.Storage), but with a bit changes firstly get the pathname and search if the first folder where is stored if is img or not (the other is metadata), this changes the file format for img/png or application/json.  
After that I access to my NFTStorage account using my NFT_STORAGE_API_KEY, then I call inside my account that I want to sore things, inside a put the file giving the path of the file, the name that the client want to uses (n2) and the format of file.  
Finally return the CID.

***

### Create collection
```
async function PCollection(req,res){
  if (await ApiAuth(req, res)) return
  if ((await NFTModel.find({'uuid': req.headers.apio_key}))[0].index !== undefined) return res.send('Already have an collection')
  const b = await req.body
  if (!b.name || !b.symbol) return res.send('Requiered parameters not sent')
  const Created = await CreateCollection.Collection(b.name, b.symbol)
  .catch((error) => {
      console.error(error)
      process.exit(1)
  })
  await NFTModel.updateOne({uuid: req.headers.apio_key}, { index: ((await NFTModel.find({index: { $gte: 0}})).length)})
  return await res.send(Created)
}
```
Firstly call auth function (exaplained before).  
Secondly check if the user already have inside mongodb a index (by default the users don't have).  
Thirdly store parameters of body and check if has sent name and symbol for the collection if not return error message.  
Then call function to create collection sending the name and symbol.  
At the end update the mongodb database and give to the client a index to mint NFTs, and return responding the client with the transaction of the 
collection.
#### Collection script
```
require('dotenv').config()

const { ethers } = require("hardhat");
const { CONTRACT_ADDRESS } = process.env

async function Collection(name, symbol) {
      const FactoryNFT = await ethers.getContractFactory("FactoryNFT")
      const result = await FactoryNFT.attach(CONTRACT_ADDRESS).Collection(name, symbol)
      console.log("Collection created")
      return(`| Transaction hash: ${result.hash} | 
      | Transaction url: https://mumbai.polygonscan.com/tx/${result.hash} |`)
}

module.exports.Collection = Collection
```
Basic function to call a function inside contrat, fist get the contract then call inside the deployed contract the function called collection (explained below) that uses name and symbol, then return the transaction of the contract.  
Return the transaction hash and url.

***

### Mint NFT
```
async function PMint(req,res){
  if (await ApiAuth(req, res)) return
  const b = await req.body
  if (!b.wallet || !b.metadata) return res.send('Requiered parameters not sent')
  const Data = await NFTModel.find({'uuid': req.headers.apio_key})
  const Minted = await Mint.Fmint(Data.index, b.wallet, Data.amount, b.metadata)
  .catch((error) => {
      console.error(error)
      process.exit(1)
  })
  return await res.send(Minted)
}
```
Firstly call auth function (exaplained before).
Stored in a const the parameters of the body, then check if has sent the wallet address and metadata ipfs.  
After the check is stored the mongodb data of the client in a const for be used in the function Fmint(Factory mint) sending from mongo the client index and the amount that can mint, and from the postman the wallet where mint the NFT and the metada of the NFT to be minted.
#### FMint script
```
require('dotenv').config()

const { ethers } = require("hardhat");
const { CONTRACT_ADDRESS } = process.env

async function Fmint(index, wallet, supply, metadata) {
      const FactoryNFT = await ethers.getContractFactory("FactoryNFT")
      const result = await FactoryNFT.attach(CONTRACT_ADDRESS).Fmint(index, wallet, supply, metadata)

      console.log("Minted to: ", wallet)
      return(`| Transaction hash: ${result.hash} | 
      | Transaction url: https://mumbai.polygonscan.com/tx/${result.hash} |`)
}

module.exports.Fmint = Fmint
```
The same at collection, get the contract, and call inside the deployed contract the function Fmint (explained below) that uses index, wallet, supply and metadata.  
Return the transaction hash and url.
## Solidity
Also because I'm working with NFT world is necessary some tecnologies like hardhat or truffle, and solidity because that we have two other elements called contracts, in solidity is very similar to .js but have her own rules and differences because that I'm going to explain besides the contracts
### Mint Contract
```
// SPDX-License-Identifier: MIT

pragma solidity >=0.7.0 <0.9.0;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/token/ERC721/extensions/ERC721URIStorage.sol";
import "@openzeppelin/contracts/utils/Counters.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract ContractNFT is ERC721URIStorage, Ownable {
    using Counters for Counters.Counter;
    Counters.Counter private supply;

    constructor(string memory _name, string memory _symbol) ERC721(_name, _symbol) {}

    function mint(address _recipient, string memory _tokenURI, uint256 _maxSupply) public onlyOwner
    {
        supply.increment();
        uint256 newItemId = supply.current();
        require(newItemId <= _maxSupply);
        _mint(_recipient, newItemId);
        _setTokenURI(newItemId, _tokenURI);
    }
}
```
Here I'm using a basic mint contract, firstly we have the libraries ERC721 and ERC721Storage (necessary for NFT and the second to storage, calling the second you're also calling the first), Counters (necessary to count the supply) and Ownable (the contract must be used only for the owner).  
First we have the constructor that receive a name and symbol to be used in ERC721 and give to the NFT and name and symbol.  
Then the mint function that receive the wallet address of who receive the toke, the IPFS token, and the max amount that can mint, then returns the ID.  
Inside of this function every time is used increment by one the supply and is stored in a variable called newItemID, if this value is higher than the max supply you cant mint, then is set the token with a ID (equal to supply current) and the URI (the metadata file).
### Factory Pattern
```
// SPDX-License-Identifier: MIT
pragma solidity >=0.7.0 <0.9.0;
import "./ContractNFT.sol";
import "hardhat/console.sol";

contract FactoryNFT{
    ContractNFT[] private _nft;

    function Collection(string memory name, string memory symbol) public {
        ContractNFT nft = new ContractNFT(name, symbol);
        _nft.push(nft);
    }

    //Call contract inside the array with the index, an call function mint externally
    function Fmint(uint256 _nftIndex, address wallet, uint256 maxSupply, string memory tokenURI) public{
        ContractNFT(address(_nft[_nftIndex])).mint(wallet, tokenURI, maxSupply);
    }
}
```
The factory pattern is a contract that have inside contracts using another contract like template (in this case mint contract), this allow to only deploy one contract and have only one contract address, also you spend less gas.  
Inside we have two functions.  
First create a collection receiving a name and symbol, when you make a collection create a new ContractNFT (mint contract), and is stored inside a array.  
Second the Fmint basically call the function mint inside the contract but to differentiate one from other contracts is necessary use the index to call diferent contracts, this function receive index, adress wallet, max supply and tokeURI and sent to the other function the last 3 values necessaries to mint.
# Dependencies & requirements
- Dependencies
  - Node.js v.16.14.2
    - Express v.4.18.0
    - Mongoose v.6.3.1
    - uuid v.8.3.2
    - nodemailer v.6.7.5
    - dotenv v.16.0.0
    - express-toolkit v.0.8.1
    - multer v.1.4.4
    - nft.storage v.6.2.0
    - hardhat v.2.9.3
    - @nomiclabs/hardhat-ethers v.2.0.5
    - @openzeppelin/contracts v.4.6.0
- Requirements  
  - Mongodb (at localhost)
  - Postman or similar (e.g Insomnia)
  - Node.js
  - Ngrok (free, the latest in 6/05/22)
  - Form with webhook
# Webgraphy
- Provided
  - https://docs.nftport.xyz/ (Reference and similar approach to my project)
  - https://nftschool.dev/tutorial/mint-nftstorage-polygon/#minting-your-nft (Mint NFT in NFT.Storage using polygon network)
  - https://cryptozombies.io/es/ (Solidity learning)
  - https://blog.logrocket.com/creating-contract-factory-clone-solidity-smart-contracts/ (Factory pattern example)
  - https://research.csiro.au/blockchainpatterns/general-patterns/contract-structural-patterns/factory-contract/ (Factory contract information)
  - https://blog.logrocket.com/creating-contract-factory-clone-solidity-smart-contracts/#:~:text=The%20factory%20pattern,-The%20factory%20design&text=In%20Solidity%2C%20a%20factory%20is,factory%20technique%20comes%20in%20handy. (Factory pattern information)
  - https://betterprogramming.pub/learn-solidity-the-factory-pattern-75d11c3e7d29 (Factory pattern information)
  - https://nft.storage/docs/ (NFT.Storage docs the service that I used in my project, the basic to learn)
  - https://docs.pinata.cloud/ (Pinata docs another service similar to NFT.Port)
  - https://www.youtube.com/watch?v=AaCgydeMu64 (Tutorial how to mint 10,000 NFTs, I'm going to say for developers her github and video is not very useful almost for me)
  - https://metamask.zendesk.com/hc/en-us/articles/360015489531-Getting-started-with-MetaMask (Metamask basics)
  - https://hardhat.org/tutorial/ (Hardhat how works)
- Searched
  - https://ethereum.stackexchange.com/ (Specific stackexchange for ethereum, similar to stackoverflow to search problems similars to me)
  - https://docs.soliditylang.org/ (Docs solidity)
  - https://www.tutorialspoint.com/solidity/ (Tutorials about solidity)
  - https://www.geeksforgeeks.org/solidity-arrays/ (More tutorials about solidity)
  - https://soliditydeveloper.com/ (Another tutorial from solidity)
  - https://medium.com/coinmonks/my-pattern-for-async-transactions-of-smart-contracts-written-in-ethereums-solidity-8b44008fe708 (Factory pattern Example)
  - https://netfreeman.com/2022/02/202202032047092521.html (Solidity variables function)
  - https://remix-ide.readthedocs.io/en/latest/index.html (Remix ide Docs to make easier the tests)
  - https://stackoverflow.com/questions (A big repository of problems resolves for others that sometimes are similar to me)
  - https://mirror.xyz/0xD08624Cdbd8646a74C24565deb103001215d0Bf6/npj_4kUOO3CchPotenyNDylULS9Oeb3XQm2GNShJbFc (Tutorial mint with pinata and hashlips)
     - https://github.com/0xYao/nft-contracts/blob/main/contracts/NFTLowerGas.sol (Hashlips mint contract edited in the tutorial)
     - https://github.com/HashLips/hashlips_nft_contract/blob/main/contract/SimpleNftLowerGas.sol (Hashlips mint contract)
  - https://nodejs.org/api/fs.html (Remember things about file system)
  - https://jasonwatmore.com/post/2018/09/24/nodejs-basic-authentication-tutorial-with-example-api (Auth System)
  - https://auth0.com/blog/create-a-simple-and-secure-node-express-app/ (Another auth system)
  - https://www.postman.com/litecure-backend/workspace/backend-s-public-workspace/documentation/3308521-860c2be7-729c-450d-8c9a-500d68277652 (Postman document about system)
  - https://nodemailer.com/about/ (Nodemailer documentation)
  - https://www.youtube.com/watch?v=aJ10nbRoD8Q (Video basic auth)
  - https://www.youtube.com/watch?v=S1uExj7mMgM (Video basic ngrok webhook)
# Index
* [Objective]()
* [How works]()
   * [Set .env variables]()
   * [Deploy contract]()
   * [Express-toolkit]()
       * [Controller]()
       * [Router]()
       * [Model]()
   * [Nodemailer]()
   * [Solidity]()
       * [Mint contract]()
       * [Factory pattern]()
* [Dependencies & requirements]()
* [Webgraphy]()
# Objective
The objective of this project is bind a big part of the knowledge that I get this last week in one project.
The project consist in make a Tally form (you can uses another form) that sends to my API the data about the form, that works like a contract where you choose between different payments methods with different services (amount of NFTs that the client is allow to mint) and he must puts her email to get mailed with a API-Key; in that moment all her personal data are stored in a database and can be used in postman for Store files and metadata files on IPFS and NFT.Storage, create a collection of NFTs and Mint NFTs, using her API-Key to authenticate.
# How Works
1. Start **Node.js**, **Mongo.db** and **ngrok** the last with **http** (with **ngrok http (port used (in my API 5000 default))**)
1. Go to your website form, choose webhook option and add the given url by ngrok + **/nfts/port**
1. Go to the file **.env**, fill the parameters with the corresponding (at this moment you don't have contract address).
1. Let's deploy the contract using hardhat **npx hardhat run scripts/deploy-contract.js --network PolygonMumbai** (I'm using Mumbai tesnet so you should change it or get mumbai tokens in some faucets)
1. Copy the returned addres of the contract and end with **.env**.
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
This is the basic configuration of a network with hardhat, Is important used ethers and dotenv to call the private key parameter.
I configurated the file in a way that uses the PolygonMumbai networks, you don't need touch nothing of this file (if you want default work)
### Deploy Script
........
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
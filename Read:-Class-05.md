1)what is Mongoose?and why to use it?
Mongoose is a Node library that makes it easy for developers to not only interface with a Mongo database, but reliably structure the data (without losing flexibility). Mongoose provides 2 essential things to make this easy for you:

1. Schema - the rules to structure your data
1. CRUD methods (on steroids) to work easier with the data
Accessing Mongo Data
 * 1. Command Line Client mongo
 * The stock client is the easiest way to view and query your data, right from your terminal.
 * 1. Compass Client
* Compass GUI Client is a slick graphical client to view your mongo data
* 1. IDE Plugins - Both VSCode and Webstorm have plugins that let you work with your database right in the editor.
2)Cloud Databases
There are a few alternatives to running Mongo locally for your web servers
* MLab - remotely hosted mongoDB systems. Easily setup a free database (or pay for more horsepower). Works great with Heroku
* Atlas - Cloud based, highly scalable Mongo DB
* DynamoDB - AWS NoSQL Database. Very highly scalable. Also provides a ‘mongoose’-like ORM called ‘dynamoose’
* CosmosDB - The Microsoft Azure equivalent for Atlas and Dynamo
3)Model()
Parameters
* doc «Object» values for initial set
* optional «[fields]» object containing the fields that were selected in the query which returned this document. You do not need to set this parameter to ensure Mongoose handles your query projection.
A Model is a class that's your primary tool for interacting with MongoDB. An instance of a Model is called a Document.

In Mongoose, the term "Model" refers to subclasses of the mongoose.Model class. You should not use the mongoose.Model class directly. The mongoose.model() and connection.model() functions create subclasses of mongoose.Model
4)Types of Middleware
Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware. Document middleware is supported for the following document functions. In document middleware functions, this refers to the document.
5)mongodb-memory-server
This package spins up a actual/real MongoDB Server programmatically from node for testing or mocking during development. By default it holds the data in memory. Fresh spinned up mongod process takes about 7Mb of memory. The server will allow you to connect your favorite ODM or client library to the MongoDB Server and run integration tests isolated from each other.
6)SuperTest
**About**
The motivation with this module is to provide a high-level abstraction for testing HTTP, while still allowing you to drop down to the lower-level API provided by superagent.
* Getting Started
Install SuperTest as an npm module and save it to your package.json file as a development dependency:
npm install supertest --save-dev
Once installed it can now be referenced by simply calling require('supertest');
**Example**
You may pass an http.Server, or a Function to request() - if the server is not already listening for connections then it is bound to an ephemeral port for you so there is no need to keep track of ports.

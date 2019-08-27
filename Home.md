![](https://pixabay.com/photos/ace-cards-hooded-hood-man-adult-1869825/)

## Welcome to Anonymous Team Feedback!

### What is Anonymous Team Feedback?

Receive feedback that is honest. This is often difficult to get from the peers you work with the most. Protect their identity by giving them anonymity, and receive the genuine feedback you need. The purpose of this project is to provide a Backend for the Anonymous Team Feedback application.

**Overview of the technologies used for the backend part of the project:**
- The server is run using Node.

- Express is a minimalist Node web application framework for building APIs.

- Sequelize is a powerful library in Javascript that makes it easy to manage a SQL database. Sequelize can layer over 
  different protocols, for this project we are using PostgreSQL. At its core, Sequelize is an Object-Relational Mapper – 
  meaning that it maps an object syntax onto our database schemas. Sequelize uses Node.JS and Javascript's object syntax 
  to accomplish its mapping.

- GraphQL is a syntax that describes how to ask for data, and is generally used to load data from a server to a client.
  With GraphQL, the user is able to make a single call to fetch the required information rather than to construct several 
  REST requests to fetch the same. The option to precisely generate the information that a user wants is a great advantage.

- Apollo is a complete platform for implementing a graph over your data. It includes two runtime libraries, Apollo 
  Server(for backend) and Apollo Client(for frontend), for building and querying our graph's API. It also features 
  developer tooling that integrates with your existing workflow and gives you full visibility into the performance and 
  security of your graph.

- Postgres is an advanced open source relational database that supports both SQL(relational) querying. 

- Autobind is an NPM package which binds methods of a class to the correct instance of `this`, even when the methods are 
  detached.

- Passport is authentication middleware for Node.js. As it's extremely flexible and modular, Passport can be unobtrusively 
  dropped into any Express-based web application.

- Jsonwebtoken is used for authenticating users.

- Bcrypt is used for hashing passwords.

- Google OAuth 2.0 authentication strategy authenticates users using a Google account and OAuth 2.0 
  tokens. 

- Nodemon is a utility that will monitor for any changes in your source and automatically restart your server.

- Coveralls is a web service to help you track your code coverage over time, and ensure that all your new code is fully 
  covered.

- Helmet adds a base layer of security by hiding basic info about the API when interacting with it.

- Dotenv allows the server to interact with environment variables.

- Cors is a dependency used to allow Cross Origin Resource Sharing. This allows the Frontend client to interact with the 
  Backend.

- Cross-env allows the developer to set environment variables in a script.

- Jest is the library used for writing tests.

## Dependencies Used

- express
- graphql
- apollo-server-express
- pg
- pg-hstore
- auto-bind
- sequelize
- bcryptjs
- jsonwebtoken
- passport-google-oauth2
- passport-google-oauth20
- passport-google-token
- cors
- helmet
- dotenv
- uuid
- nodemon (Development)
- cross-env (Development)
- jest (Development)
- eslint (Development)
- prettier (Development)
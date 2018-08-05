# What I’m Using on the Back-end
https://www.howtographql.com/graphql-js/0-introduction/

## GraphQL Yoga
Fully-featured GraphQL server with focus on easy setup, performance & great developer experience. It is built on top of Express, apollo-server, graphql-js and more.

Here’s a list of its features:
* GraphQL spec-compliant
* Supports file upload
* Realtime functionality with GraphQL subscriptions
* Works with TypeScript typings
* Out-of-the-box support for GraphQL Playground
* Extensible via Express middlewares
* Resolves custom directives in your GraphQL schema
* Query performance tracing
* Accepts both application/json and application/graphql content-types
* Runs everywhere: Can be deployed via now, up, AWS Lambda, Heroku etc.

## Prisma 
GraphQL database proxy that turns your database into a GraphQL API. This API provides powerful, realtime CRUD operations for your data model.

## GraphQL Playground
“GraphQL IDE” that allows to interactively explore the functionality of a GraphQL API by sending queries and mutations to it. It’s somewhat similar to Postman which offers comparable functionality for REST APIs. Among other things, a GraphQL Playground…
* … auto-generates a comprehensive documentation for all available API operations.
* … provides an editor where you can write queries, mutations & subscriptions, with auto-completion(!) and syntax highlighting.
* … lets you easily share your API operations.

# Setup Time!
1. Create a git repo in your repo of choice. I will be using Github
2. Copy the repo locally and open it with VSCode
3. “yarn init -y” to get the repo setup for packages
4. Create your app structure
5. Create a src directory
6. Create index.js as an entry point
7. “yarn add graphql-yoga” to install graphql-yoga

# Let’s Write Some GraphQL
## Queries
1. Create a “/resolvers” directory under “/src”. This is the place where you will put all of your GraphQL resolver functions
2. Create a schema.graphql file. This will house your GraphQL schema definitions\

To get the idea of how this will flow, start by creating a very simple Query that will return a string.

Setup your index.js file like this:

```
const { GraphQLServer } = require('graphql-yoga')

const Query = require('./resolvers/Query')

const resolvers = {
  Query,
}

const server = new GraphQLServer({
  typeDefs: './src/schema.graphql',
  resolvers,
})

server.start(() => console.log('Server is running on http://localhost:4000'))
```

 




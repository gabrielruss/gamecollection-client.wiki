# index.js
1. Create a “/resolvers” directory under “/src”. This is the place where you will put all of your GraphQL resolver functions
2. Create a schema.graphql file. This will house your GraphQL schema definitions\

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
1. The `typeDefs` property defines your GraphQL schema.
2. The `resolvers` object is the actual implementation of the GraphQL schema. We will be adding any seperate resolver file within this object.
3. Finally, the schema and resolvers are bundled and passed to the `GraphQLServer` which is imported from `graphql-yoga`. This tells the server what API operations are accepted and how they should be resolved.

# First Query

To get the idea of how this will flow, start by creating a very simple Query that will return a string.

Setup your `Query.js` file like so: 

```
const info = () => 'TYPE SOME STUFF THAT MAKES YOU HAPPY'

module.exports = {
  info,
}
```

With that in place, you should be able to run your server and test your first Query. 

Run `node src/index.js`

Now in the playground, run the following query:

```
query {
   info
}
```

If you receive the following output, you did good things

```
{
  "data": {
    "info": "WHATEVER YOU TYPED IN THE RESOLVER"
  }
}
```
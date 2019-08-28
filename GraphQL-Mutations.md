### Run mutations in the playground

Its time for the fun part - running our mutations in the playground! Go back to the playground in your browser and reload schema. In this example, we will run a mutation to create a new account(user). 

Mutation queries modify data in the data store and return a value. It can be used to insert, update, or delete data. Mutations are defined as a part of the schema.

Mutation example for creating a new account:

` mutation{
  createAccount(username:"Petar", email:"random@mail.com", password:"password18") {
    username
  }
} `

Response example:

`{
  "data": {
    "createAccount": {
      "username": "Zivko"
    }
  }
}`



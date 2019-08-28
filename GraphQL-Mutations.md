### Run mutations in the playground

Its time for the fun part - running our mutations in the playground! Go back to the playground in your browser and reload schema. In this example, we will run mutation to create to create new account(user). 

Mutation queries modify data in the data store and returns a value. It can be used to insert, update, or delete data. Mutations are defined as a part of the schema.

Mutation example for creating new account:

``` mutation{
  createAccount(username:"Petar", email:"random@mail.com", password:"password18") {
    username
  }
} ```





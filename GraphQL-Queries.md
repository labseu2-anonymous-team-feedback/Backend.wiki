Apollo Server sets up GraphQL Playground so that you can run queries and explore your schema. Start your local server by running `npm start` and open up the playground in a browser window at http://localhost:4000/

Start by copying the GraphQL query below and pasting it in the left side of the playground. Then, hit the play button at the center to get a response

Query example

```
query{
getAllUsers{
  username
  email
}
} 
```

Response example

```
{
  "data": {
    "getAllUsers": [
      {
        "username": "amossdale0",
        "email": "agiacovazzo0@mashable.com"
      },
      {
        "username": "taddy1",
        "email": "soffield1@boston.com"
      },
      {
        "username": "ldalton2",
        "email": "khandrek2@feedburner.com"
      },
      {
        "username": "acaulliere3",
        "email": "jvanichkin3@usatoday.com"
      },
      {
        "username": "hbriance4",
        "email": "ggoldsworthy4@wordpress.com"
      },
      {
        "username": "hboundey5",
        "email": "mbrantzen5@bbc.co.uk"
      },
      {
        "username": "mcadalleder6",
        "email": "nantcliffe6@domainmarket.com"
      },
      {
        "username": "cdicken7",
        "email": "eleeming7@jigsy.com"
      },
      {
        "username": "hwickenden8",
        "email": "dvigus8@tiny.cc"
      },
      {
        "username": "sashby9",
        "email": "tjorissen9@smh.com.au"
      }
    ]
  }
} 
```

When you write GraphQL query, you always want to start with the **operation keyword**(either query or mutation).
Next, we use a pair of curly braces after the query to indicate the body of the query. We specify the getAllUsers and use another pair of curly braces to indicate a **selection set**. The selection set describes which fields we want our query response to contain(in this example username and email).

What's awesome about GraphQL is that the shape of your query will match the shape of your response. Try adding and removing fields from your query and notice how response shape changes.

***

Now, let's write a query that accepts an argument. Copy the query below and paste it in the playground. Then, click the play button to get a response.

Query example for getting the user by id

```
query {
  getUserById(userId: "136530bc-2d6b-4059-a978-ae49ed663156") {
    username
    email
  }
}
```

Response example

```
{
  "data": {
    "getUserById": {
      "username": "amossdale0",
      "email": "agiacovazzo0@mashable.com"
    }
  }
}
```


***

This query returns the surveys of the logged-in user, so it will query if there are surveys of the user that is logged in.
In this example, the particular user has not created any surveys so the query will return an empty object.

_Important to note that in order to run this query you need to have already created an account and logged in._
_If you haven't created an account and logged-in head over to GraphQL Mutations chapter._

Query example for getting the surveys of the logged-in user

```
query {
  getUserSurveys{
    title
    owner{
      username
      email
    }
  }
}
```

Response example

```
{
  "data": {
    "getUserSurveys": []
  }
}
```



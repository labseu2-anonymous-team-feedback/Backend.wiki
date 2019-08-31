### Run mutations in the playground

Its time for the fun part - running our mutations in the playground! Go back to the playground in your browser and reload schema. In this example, we will run a mutation to create a new account(user). 

Mutation queries modify data in the data store and return a value. It can be used to insert, update, or delete data. Mutations are defined as a part of the schema.

**Creating new account**

We will now create a new account, required fields are username, email and password.
Mutation example for creating a new account:

```
 mutation{
  createAccount(username:"Petar", email:"random@mail.com", password:"password18") {
    username
  }
} 
```

Response example:

```
{
  "data": {
    "createAccount": {
      "username": "Petar"
    }
  }
}
```


***

**Logging in the user**

In the following example, we will log in the user. Required fields are email and password. Logging the user is necessary because we will get token for that particular user and later we will set that token in the authorization header.
Without this token user cannot query for surveys that he created and will not have access to other data because its protected.

Mutation example for logging the user:

```
mutation {
  userLogin(email:"random@mail.com", password:"password18"){
    username
    email
    token
  }
}
```

Response example:
```
{
  "data": {
    "userLogin": {
      "username": "Petar",
      "email": "random@mail.com",
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfX3V1aWQiOiJlZjI0NDIyNi03ZWUxLTRjYTYtYjA2Yy0xYjVhNDMwNjNiMjMiLCJ1c2VybmFtZSI6IlBldGFyIiwiaWF0IjoxNTY2OTkwNTAyLCJleHAiOjE1NzIxNzQ1MDJ9.tLr-iC-4z65V_xg1HtZt1ThZSMuLTT9CeGDY0g83bxI"
    }
  }
}
```

Now when can copy that token in authorization header and use it for our queries. 

***

**Creating a new survey**

Mutation example for creating new survey:

```
mutation {
  createNewSurvey(
    input: {
      title: "Newest survey"
      questions: [{ question: "first survey", type: "text" }]
    }
  ) {
    id
    title
    questions {
      question
    }
  }
}
```

Response example:

```
{
  "data": {
    "createNewSurvey": {
      "id": "a718e3d9-1ad8-4d39-92c6-a82115b6a870",
      "title": "Newest survey",
      "questions": [
        {
          "question": "first survey"
        }
      ]
    }
  }
}
```

**Reset your password**

Let's say for example you want to change/reset your password, maybe you forgot the password.
Required fields for resetting the password are newPassword and token. You got the token when you signed in so just copy that token in the authorization header. In newPassword field type the new password.

Mutation example for resetting the password: 

```
mutation {
  resetPassword(newPassword: "password2", token: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfX3V1aWQiOiIyZjhiMTEwNy1mMTQ4LTQ5ZjctYWFmMy01MjM1MDhhOGY0ZGQiLCJ1c2VybmFtZSI6ImJlb3d1bGYiLCJpYXQiOjE1NjcyNTU3NzcsImV4cCI6MTU3MjQzOTc3N30.EWAfedMrTQr3xfdqjcI_m0gm0pUiRq8LeravmlFrzqY"){
    message
  }
}
```

Response example:

```
{
  "data": {
    "resetPassword": {
      "message": "Password updated successfully"
    }
  }
}
```

**Verify your account**

To verify the account, the token is required so go ahead and copy the token from login into the token field in mutation and copy it again into the authorization header. These two tokens need to match.

```
mutation Verification {
  verifyAccount(token: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfX3V1aWQiOiIyZjhiMTEwNy1mMTQ4LTQ5ZjctYWFmMy01MjM1MDhhOGY0ZGQiLCJ1c2VybmFtZSI6ImJlb3d1bGYiLCJpYXQiOjE1NjcyNTkwOTMsImV4cCI6MTU3MjQ0MzA5M30.YZ6YXF_8CLaeLmkJvOWzI1Ploz4DxyWB33PE0OE16OM"){
    username
    verified
    token
  }
}
```

Response example:

```
{
  "data": {
    "verifyAccount": {
      "username": "beowulf",
      "verified": true,
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfX3V1aWQiOiIyZjhiMTEwNy1mMTQ4LTQ5ZjctYWFmMy01MjM1MDhhOGY0ZGQiLCJpYXQiOjE1NjcyNTk0NzAsImV4cCI6MTU3MjQ0MzQ3MH0.3ElnO1IL7zWFiYpH239mGxBbEDjSQh79jlLnI4LzQRo"
    }
  }
}
```


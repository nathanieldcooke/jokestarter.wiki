# Profile
  ## - A user can create(sign up) for a new account
POST '/users/signup'

  - Request JSON:
```js
        {
         username: (string),
         email: (string),
         password: (string),
         confirmPassword: (string)
        }
```
  - Response JSON:
```js
        {
         status: (boolean),
         errors: (array),
         user: { userId: (number), 
                 username: (string)
               }
        }
```
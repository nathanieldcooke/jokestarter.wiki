# Profile
## A user can create(sign up) for a new account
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

## A user can use demo profile to experience website
POST '/users/demo'

  - Request JSON:
```js
        {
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

## A user can update(log in) session
POST '/users/login'

  - Request JSON:
```js
        {
         credential: (string),
         password: (string),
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

## A user can update(log out) session
POST '/users/logout/:id'

  - Request JSON:
```js
        {
        }
```
  - Response JSON:
```js
        {
         status: (boolean),
         errors: (array),
         user: { userId: (null), 
                 username: (null)
               }
        }
```
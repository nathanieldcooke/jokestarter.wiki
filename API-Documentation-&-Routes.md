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
PUT '/users/login'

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
PUT '/users/logout/:id'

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
# Bookmarks

## A user can add projects to their bookmarks
POST '/users/:userId/bookmarks/:projectId'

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
        }
```

## A user can see projects in their bookmarks
GET '/users/:userId/bookmarks'

  - Request JSON:
```js
        {
         pageNumber: (number),
        }
```
  - Response JSON:
```js
        {
         status: (boolean),
         errors: (array),
         content: projects[]
        }
```

## A user can delete projects from their bookmarks
DELETE '/users/:userId/bookmarks/:bookmarkId'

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
         content: bookmarkId
        }
```

# Projects

## A user can see projects
GET '/projects/:category/page/:pageNumber'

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
         content: projects[]
        }
```

## A user can see specific project details
GET '/projects/:category/:projectId'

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
         content: projectDetails
        }
```

## A user can remove visibility of projects
DELETE '/projects/:projectId'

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
         content: projectId
        }
```

# Contributions
## A user can contribute to projects
POST '/users/:userId/contributions'

  - Request JSON:
```js
        {
         supportTierId: (number),
         amountPledged: (number)
        }
```
  - Response JSON:
```js
        {
        }
```

## A user can see their contributions and the respective projects
GET '/users/:userId/contributions'

  - Request JSON:
```js
        {
         pageNumber: (number),
        }
```
  - Response JSON:
```js
        {
         status: (boolean),
         errors: (array),
         content: projects[]
        }
```
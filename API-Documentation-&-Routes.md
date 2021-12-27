# Profile
## A user can create(sign up) for a new account
POST '/api/users/signup'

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
PUT '/api/users/demo'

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
PUT '/api/users/login'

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
PUT '/api/users/logout/:id'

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

## A user can restore prior active session
GET '/api/users/profile'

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
         user: { userId: (string|null), 
                 username: (string|null)
               }
        }
```
# Bookmarks

## A user can add projects to their bookmarks
POST '/api/users/:userId/bookmarks/:projectId'

  - Request JSON:
```js
        {
        bookmarked: (boolean)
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
GET '/api/users/:userId/bookmarks/page/:pageNumber'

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
DELETE '/api/users/:userId/bookmarks/:bookmarkId'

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
GET '/api/projects/:category/page/:pageNumber'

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
GET '/api/projects/:projectId'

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
DELETE '/api/users/:userId/hide-project/:projectId'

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
POST '/api/users/:userId/contributions'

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
GET '/api/users/:userId/contributions'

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
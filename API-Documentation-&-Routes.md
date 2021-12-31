This website uses the following API routes to dynamically update the page.

## **Profile**
- `POST /api/users/signup` - A user can create (i.e. sign up) a new account. 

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
      user: { 
              userId: (number), 
              username: (string)
            }
    }
  ```

- `PUT /api/users/demo` - A user can use a demo profile to experience the website.

  - Request JSON:
  ```js
    {
      // No data required for request body
    }
  ```
  - Response JSON:
  ```js
    {
      status: (boolean),
      errors: (array),
      user: { 
              userId: (number), 
              username: (string)
            }
    }
  ```

- `PUT /api/users/login` - A user can update (i.e. log in) the session.

  - Request JSON:
  ```js
    {
      credential: (string),
      password: (string)
    }
  ```
  - Response JSON:
  ```js
    {
      status: (boolean),
      errors: (array),
      user: { 
              userId: (number), 
              username: (string)
            }
    }
  ```

- `PUT /api/users/logout/:id` - A user can update (i.e. log out) the session.

  - Request JSON:
  ```js
    {
      // No data required for request body
    }
  ```
  - Response JSON:
  ```js
    {
      status: (boolean),
      errors: (array),
      user: { 
              userId: (null), 
              username: (null)
            }
    }
  ```

- `GET /api/users/profile` - A user can restore prior active session.

  - Request JSON:
  ```js
    {
      // No data required for request body
    }
  ```
  - Response JSON:
  ```js
    {
      status: (boolean),
      errors: (array),
      user: { 
              userId: (string|null), 
              username: (string|null)
            }
    }
  ```

## **Bookmarks**

- `POST /api/users/:userId/bookmarks/:projectId` - A user can add projects to their bookmarks.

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
      errors: (array)
    }
  ```

- `GET /api/users/:userId/bookmarks/page/:pageNumber` - A user can view projects in their bookmarks.

  - Request JSON:
  ```js
    {
      pageNumber: (number)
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

- `DELETE /api/users/:userId/bookmarks/:bookmarkId` - A user can remove projects from their bookmarks.

  - Request JSON:
  ```js
    {
      // No data required for request body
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

## **Projects**

- `GET /api/projects/:category/page/:pageNumber` - A user can view projects.

  - Request JSON:
  ```js
    {
      // No data required for request body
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

- `GET /api/projects/:projectId` - A user can view a specific project and its details.

  - Request JSON:
  ```js
    {
      // No data required for request body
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

- `DELETE /api/users/:userId/hide-project/:projectId` - A user can delete the visibility of a project.

  - Request JSON:
  ```js
    {
      // No data required for request body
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

## **Contributions**

- `POST /api/users/:userId/contributions` - A user can contribute to projects.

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
      url: (string)
    }
  ```

- `GET /api/users/:userId/contributions` - A user can view their contributions and the related projects.

  - Request JSON:
  ```js
    {
      pageNumber: (number)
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
# **Application Architecture**

## Model
  - PostgreSQL
  - Stripe API
## View
  - React Frontend 
## Controller
  - Local Express API, working in tandem with Redux

![Alt Text](https://nathanielcookesairbnblite.s3.us-east-2.amazonaws.com/views/mvc-example.gif)


## **Jokestarter Technologies mapped to MVC Architecture**
---

### Example of what Data Flow Diagram demonstrates in relation to MVC design:

1. The user clicks a category on the `Projects` (Splash/Home) view.

2. The category click triggers a thunk action in the Redux store's slice of state that is related to `Projects`.

3. The thunk action makes a fetch that hits the `Projects` router in the Express server. 

4. The `Projects` route grabs projects from the Model (database) that is relevant to the category that was selected.

5. The `Projects` route returns the retrieved projects.

6. The Redux store state is updated with the new projects. 

7. The `Projects` view re-renders when it is triggered by the Redux store update. 

![MVC Diagram](https://nathanielcookesairbnblite.s3.us-east-2.amazonaws.com/jokes-wires/jokes-app-arch.jpg)
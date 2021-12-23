# MVC 
## Model
  - PostgresQL
  - Stripe API
## View
  - React frontend 
## Controller
  - Local Express API, working in tandem with Redux

![Alt Text](https://nathanielcookesairbnblite.s3.us-east-2.amazonaws.com/views/mvc-example.gif)

## Jokestarter Technologies Mapped to MVC Architecture 

### Example of what the below Data Flow Diagram demonstrates in relation to MVC design:

1. The user clicks a category on the Projects(Splash/Home) view

2. The category click triggers a Thunk Action with the Redux store slice of state related to Projects

3. The Thunk make a fetch that hits the projects router on the express server. 

4. The projects route grabs from the Model(database), projects relevant to the category that was selected.

5. The projects route returns the retrieved projects

6. The Redux store updates to the new projects. 

7. The Projects view that is listening to the redux store projects slice of state, re-renders, which is triggered by the store update. 

![Alt Text](https://nathanielcookesairbnblite.s3.us-east-2.amazonaws.com/jokes-wires/jokes-app-arch.jpg)
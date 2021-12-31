## Welcome to Jokestarter!

_**[Jokestarter](https://joke-starter.herokuapp.com/)**_ is a human driven, crowd-sourcing platform that allows people to bring to the market the greatest products from the hit TV show, _Impractical Jokers_. 

## Meeting Project Requirements

### Requirement 1: Use a modern JS Library/Framework like React, Angular, etc. We suggest using React.js
  - The jokestarter application uses React for the frontend.
### Requirement 2: Create an application that can be interacted with in a minimum of three different ways by the user. 
  - The jokestarter application consist of 4 features; user profile, projects, bookmarks, and contributions 
    - further details on these features can be found in the Wiki/**[Feature List](https://github.com/nathanieldcooke/jokestarter/wiki/Feature-List)** and the Wiki/**[User Stories](https://github.com/nathanieldcooke/jokestarter/wiki/User-Stories)**
### Requirement 3: Integration with a backend service developed by you, integrated with a PostgreSQL database, with CRUD (create, read, update, delete) operations.
  - The jokestarter application uses a custom made API, that utilizes the sequelize ORM to interact with the PostgrSQL database, in-order to perform CRUD operations for the 4 site features.
    - further details on the API and CRUD functionality can be found in the Wiki/**[API Documentation & Routes](https://github.com/nathanieldcooke/jokestarter/wiki/API-Documentation-&-Routes)** and the Wiki/**[Application Architecture](https://github.com/nathanieldcooke/jokestarter/wiki/Application-Architecture)**
### Requirement 4: The usage of a specified architectural pattern (MVC, MVP, MVVM, etc.)
  - The jokestarter application is designed with an MVC architecture.
    - further details on the mapping of the architecture to the application can be found in the Wiki/**[Application Architecture](https://github.com/nathanieldcooke/jokestarter/wiki/Application-Architecture)**
### Requirement 5: Integration of a third party RESTful API
  - The jokestarter application uses the Stripe API to process payments
    - Note: The current state of the app uses a test key, further details on how to make payments can be found below. 
### Requirement 6: 
    
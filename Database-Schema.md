# Tables

## HideLists
| name      | type     |
|-----------|----------|
| id        | pKey int |
| userId    | fKey int |
| projectId | fKey int |

## Bookmarks
| name      | type     |
|-----------|----------|
| id        | pKey int |
| userId    | fKey int |
| projectId | fKey int |

## CategoriesToProjects
| name       | type     |
|------------|----------|
| id         | pKey int |
| categoryId | fKey int |
| projectId  | fKey int |

## UsersToSupportTiers
| name          | type     |
|---------------|----------|
| id            | pKey int |
| userId        | fKey int |
| supportTierId | fKey int |

## Users
| name           | type         |
|----------------|--------------|
| id             | pKey int     |
| username       | varchar(50)  |
| email          | varchar(50)  |
| hashedPassword | varchar(100) |

## Categories 
| name     | type        |
|----------|-------------|
| id       | pKey int    |
| name     | varchar(25) |
| loggedIn | boolean     |

## Projects
| name       | type         |
|------------|--------------|
| id         | pKey int     |
| goal       | int          |
| endDate    | date         |
| title      | varchar(50)  |
| summary    | varchar(500) |
| media      | varchar(500) |
| categoryId | fKey int     |

## SupportTiers
| name              | type        |
|-------------------|-------------|
| id                | pKey int    |
| projectId         | fKey int    |
| name              | varchar(50) |
| summary           | text(1000)  |
| estimatedDelivery | date        |
| shipsTo           | varchar(50) |
| amountAvailable   | int         |
| minPledge         | int         |

# Schema 
![db schema](https://nathanielcookesairbnblite.s3.us-east-2.amazonaws.com/db-schema-jokestarter.png)

![db schema](https://nathanielcookesairbnblite.s3.us-east-2.amazonaws.com/db-schema-jokestarter-v3.png)

## `Users`
| name           | type         |
|----------------|--------------|
| `id`             | pKey int     |
| `username`       | varchar(50)  |
| `email`          | varchar(50)  |
| `hashedPassword` | varchar(60) |
| `createdAt`      | date         |
| `updatedAt`      | date         |


## `HideLists`
| name      | type     |
|-----------|----------|
| `id`        | pKey int |
| `userId`    | fKey int |
| `projectId` | fKey int |
| `createdAt` | date     |
| `updatedAt` | date     |


## `Bookmarks`
| name      | type     |
|-----------|----------|
| `id`        | pKey int |
| `userId`    | fKey int |
| `projectId` | fKey int |
| `createdAt` | date     |
| `updatedAt` | date     |


## `UsersToSupportTiers`
| name          | type     |
|---------------|----------|
| `id`            | pKey int |
| `userId`        | fKey int |
| `supportTierId` | fKey int |
| `amountPledged` | int      |
| `createdAt`     | date     |
| `updatedAt`     | date     |

## `SupportTiers`
| name              | type         |
|-------------------|--------------|
| `id`                | pKey int     |
| `projectId`         | fKey int     |
| `name`              | varchar(50)  |
| `summary`           | varchar(1000)|
| `estimatedDelivery` | date         |
| `shipsTo`           | varchar(50)  |
| `amountAvailable`   | int          |
| `minPledge`         | int          |
| `createdAt`         | date         |
| `updatedAt`         | date         |


## `Categories` 
| name      | type        |
|-----------|-------------|
| `id`        | pKey int    |
| `name`      | varchar(25) |
| `loggedIn`  | boolean     |
| `createdAt` | date        |
| `updatedAt` | date       |


## `Projects`
| name        | type         |
|-------------|--------------|
| `id`          | pKey int     |
| `goal`        | int          |
| `endDate`     | date         |
| `title`       | varchar(50)  |
| `summary`     | varchar(500) |
| `video`       | varchar(500) |
| `screenShot`  | varchar(500) |
| `creatorName` | varchar(25)  |
| `categoryId`  | fKey int     |
| `createdAt`   | date         |
| `updatedAt`   | date         |

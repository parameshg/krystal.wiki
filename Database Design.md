The below diagram shows the database schema of the system. For simplicity, all of the tables are deployed in a single database since each of the microservices uses one table and hence there are no database schema references (between tables) intentionally so that each of the service can use different datasources and/or databases.

[[images/database.png|database]]

## Tables

The following are the tables used by the system. To keep it simple, each table can be logically mapped to a microservice, each faciliating different usecase of the system.

| Table   | Description                                                                                                                               |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------|
| Users   | The user table, as the name suggests stores identity information of the users to be used for authentication and authorization.            |
| Links   | This table stores the short links created by the user and facilitates reads and mutation (writes and deletes) of the links by the user.   |
| FastMap | This table stores the short link and its corresponding source (original url) for fast retrival (read optimized).                          |
| Usage   | This table serves as an analytics store (OLAP) recording events and usage for future analytics processing.                                |

## ORM

The microservices uses EntityFramework Core as the object-relational mapping layer to talk to the database.
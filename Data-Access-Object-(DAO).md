# Data Access Object (DAO)

The Data Access Object (DAO) pattern is a structural pattern that allows us to isolate the application/business layer from the persistence layer (usually a relational database but could be any other persistence mechanism) using an abstract API.

The API hides from the application all the complexity of performing CRUD in the underlying storage mechanism. This permits both layers to evolve separately without knowing anything about each other.

<details>

<summary>DAO vs Repository</summary>

1. **DAO (Data Access Object)**:
   - **Database-centric**: It is closely connected with the database and its structure. Its primary responsibility is the CRUD operations (Create, Read, Update, Delete) for specific tables in the database.
   - **Raw Data Handling**: DAO is concerned with handling raw data, converting database rows to objects, and vice versa.
   - **Granularity**: Typically has a one-to-one mapping with database tables. If there's a `User` table, there's a corresponding `UserDAO`.

2. **Repository**:
   - **Domain-centric**: It is more aligned with the domain model and business logic. It operates at a higher level than the DAO.
   - **Aggregate Roots**: In Domain-Driven Design, the Repository works with aggregate roots, which might encompass multiple related entities. It provides a more abstract, collection-like interface to these aggregates.
   - **Richer Functionalities**: Beyond just CRUD, it can offer domain-specific operations like `findActiveUsers`, `findOrdersOverValue`, etc.
   - **Abstraction Over Storage**: A Repository ideally abstracts away the details of data storage. Whether the data is coming from a database, a web service, or an in-memory store, the Repository provides a consistent interface to the domain model.

To sum it up: 
- The **DAO** is like a direct bridge to the database, dealing with raw data and basic operations. 
- The **Repository**, on the other hand, is like a higher-level manager that understands the broader business or domain logic, providing richer functionalities and acting as an intermediary between the domain model and the data source (which might be DAOs or direct data sources).

Your understanding that the DAO is more about the "how" (how to access and store data) and the Repository is more about the "what" (what operations and functionalities are relevant for the domain) is accurate.

</details>


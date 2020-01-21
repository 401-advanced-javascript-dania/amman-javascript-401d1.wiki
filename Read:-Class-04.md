1) Javascript Data Modeling
Javascript has a limited number of built-in data types. This includes objects, arrays, strings, numbers, and booleans. Data modeling in Javascript is the process of taking a real world or conceptual idea and encoding it into Javascript’s built in data types.
**Creating reusable models means not having to be explicit about this every time you need to modify/use data.**
2)Modeling behaviors
CRUD - Basic Data Operations
* CREATE - Add a record to a data store
* READ - Retrieve a record from a data store
* UPDATE - Update a record within a data store
* DELETE - Remove a record from a data store
**“A modeling technique providing common access points in an API (i.e. the CRUD methods) that is agnostic to the storage medium and techniques.”**
3)Implementation
The specific means by which a data model interacts with a persistence layer (file, mongo, postgres, etc)
4)Normalization and Validation
Sanity checking data to ensure that it conforms to the modeling rules, integrity checks, etc prior to doing any operations with it.
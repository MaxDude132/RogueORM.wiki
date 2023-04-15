Before we can talk about building queries, we need to talk about the 3 main parts of the ORM and how they interact with each other. They are the Model, the Field and the Manager

# Model
The model is core of the ORM. That is where you define your fields, as well as being the entry point of all your queries. The Model exposes a number of methods to allow manipulating the data in the DB. Those can be devided in 2 separate categores: the ones that return a Model instance and the ones that return a Manager instance.

## Returning a Model instance

### `get(**kwargs)`
Allows getting a specific model from the database. Note that only the first row that fits the criterias given will be returned. No error is raised if more than one rows would have been returned, so be careful about what you request.

### `save()`
Allows saving the model's data in the database. Until you call this method, no change made to the model will impact the stored data in the database.

### `delete()`
Allows deleting the row in the database. Note that the model data will still be available, as it was already previously fetched.

## Returning a Manager instance

### `all()`
Returns a manager that represents all rows in the table. Note that the data is only actually fetched when the Manager is iterated over.

### `where(**kwargs)`
Returns a manager that represents all rows in the table that fit the parameters passed.

### `where_not(**kwargs)`
Similar to `where`, but returns all rows that do NOT fit the parameters passed.

### `none()`
Return an empty Manager for the model.

# Manager
The manager is the class that actually takes care of all database interactions. It is always loaded lazily, so no data is ever fetched until the it needs to be used. The Manager implements all the same Manager instance methods as described in the Model section, and will always return themselves, making it very easy to chain methods together. Users should never interact directly with the Manager class, but rather only with instances that originate from a Model instance.

# Field
The field instances define how to process the data coming from database to turn it into a usable Model instance. Other than defining them on the Model, users should never interact with fields directly.
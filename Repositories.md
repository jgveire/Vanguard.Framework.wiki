The Vanguard Framework make use of the repository pattern to decouple the ORM from the rest of the application. Although the framework is based on the Entity Framework the repository pattern makes it easier to change is to something else. It also makes it easier to create unit tests.

The Vanguard Framework support two kinds of repositories; the read repository and the write repository. Both repositories are generic repositories to keep writing code to a minimum. But when you need more specific functionality you can extend the base classes and interfaces or create your own.

## Read Repository
The read repository makes use of the Entity Framework to retrieve data from the database. In the read repository all overhead is kept to a minimum by turning of the tracking functionality.

``` csharp
// Note that repositories should be injected and not created manually.
IReadRepository<Car> carRepository = new ReadRepository<Car>(new ExampleDbContext());
```

## Normal Repository
The normal repository also makes use of the Entity Framework to write to the database and retrieve data from the database. 

``` csharp
// Note that repositories should be injected and not created manually.
IRepository<Car> carRepository = new Repository<Car>(new ExampleDbContext());
```
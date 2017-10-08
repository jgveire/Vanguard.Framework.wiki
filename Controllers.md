The Vanguard Framework has two base controllers; the ControllerBase and the CrudController.

## ControllerBase
The controller base inherits from the ASP.NET Controller and only add a constructor and properties for the Command Dispatcher and the Query Dispatcher. No other functionality is made available. This base class make it easier to make use of the CQRS design pattern inside your application.

``` csharp
Route("v1/cars")]
public class CarsController : ControllerBase
{
    public CarsController(
        ICommandDispatcher commandDispatcher,
        IQueryDispatcher queryDispatcher)
        : base(commandDispatcher, queryDispatcher)
    {
    }

    [HttpPut("{id}/reportstolen")]
    public IActionResult ReportCarStolen(Guid id)
    {
        var command = new ReportCarStolenCommand(id);
        CommandDispatcher.Dispatch(command);
        return new NoContentResult();
    }
}
```

## CrudController
The CRUD controller makes it possible to do basic CRUD operations on a table while not exposing your data layer to your service layer. This is done by making use of the CQRS design pattern. To implement this functionality you only have too define a controller and inherit it from the CrudController. The rest is done via dependency injection configuration.

``` csharp
[Route("v1/cars")]
public class CarController : CrudController<Guid, CarModel>
{
    public CarController(
        ICommandDispatcher commandDispatcher,
        IQueryDispatcher queryDispatcher)
        : base(commandDispatcher, queryDispatcher)
    {
    }
}
```

### Configuration

Below you can find an example how to setup dependency injection in Autofac so that the CRUD controller will work.

``` csharp
// Register the command and query dispatcher.
builder.RegisterType<CommandDispatcher>().As<ICommandDispatcher>().SingleInstance();
builder.RegisterType<QueryDispatcher>().As<IQueryDispatcher>().SingleInstance();

// Register the mapper.
builder.RegisterType<Mapper>().As<IMapper>().SingleInstance();

// Register the generic repositories.
builder.RegisterGeneric(typeof(Repository<>)).AsImplementedInterfaces();
builder.RegisterGeneric(typeof(ReadRepository<>)).AsImplementedInterfaces();

// Register your database context.
builder.RegisterType<ExampleContext>().As<DbContext>();
```

``` csharp
// Register the CRUD command and query handlers for the car model and the car 
// database entity. We don't use the car database entity directly because we 
// don't want the service layer to have access to the data layer.
builder.RegisterType<GetQueryHandler<CarModel, Car>>()
	.As<IQueryHandler<CarModel, GetQuery<CarModel>>>();
builder.RegisterType<CountQueryHandler<CarModel, Car>>()
	.As<IQueryHandler<int, CountQuery<CarModel>>>();
builder.RegisterType<FindQueryHandler<CarModel, Car>>()
	.As<IQueryHandler<IEnumerable<CarModel>, FindQuery<CarModel>>>();
builder.RegisterType<DeleteCommandHandler<CarModel, Car>>()
	.As<ICommandHandler<DeleteCommand<CarModel>>>();
builder.RegisterType<AddCommandHandler<CarModel, Car>>()
	.As<ICommandHandler<AddCommand<CarModel>>>();
builder.RegisterType<UpdateCommandHandler<CarModel, Car>>()
	.As<ICommandHandler<UpdateCommand<CarModel>>>();
```

Setting up dependency injection for a CRUD controller is a lot of work. Fortunately you only have to do the first part once for your application. The second part you have to do for every CRUD controller. This is still a lot of work but you can simplify this process by creating an extension method.

``` csharp
/// <summary>
/// The Autofac extensions class.
/// </summary>
public static class AutofacExtensions
{
    /// <summary>
    /// Registers the CRUD command and query handlers for an entity.
    /// </summary>
    /// <typeparam name="TModel">The type of the model.</typeparam>
    /// <typeparam name="TEntity">The type of the entity.</typeparam>
    /// <param name="builder">The Autofac container builder.</param>
    public static void RegisterCrudHandlers<TModel, TEntity>(this ContainerBuilder builder)
        where TEntity : class, IDataEntity
    {
        builder.RegisterType<GetQueryHandler<TModel, TEntity>>()
		.As<IQueryHandler<TModel, GetQuery<TModel>>>();
        builder.RegisterType<CountQueryHandler<TModel, TEntity>>()
		.As<IQueryHandler<int, CountQuery<TModel>>>();
        builder.RegisterType<FindQueryHandler<TModel, TEntity>>()
		.As<IQueryHandler<IEnumerable<TModel>, FindQuery<TModel>>>();
        builder.RegisterType<DeleteCommandHandler<TModel, TEntity>>()
		.As<ICommandHandler<DeleteCommand<TModel>>>();
        builder.RegisterType<AddCommandHandler<TModel, TEntity>>()
		.As<ICommandHandler<AddCommand<TModel>>>();
        builder.RegisterType<UpdateCommandHandler<TModel, TEntity>>()
		.As<ICommandHandler<UpdateCommand<TModel>>>();
    }
}
```

``` csharp
// Simplified notation for registering CRUD command and query handlers.
builder.RegisterCrudHandlers<CarModel, Car>();
```
### Mapper
The CRUD command and query handlers make use of the IMapper interface. You have to create your own implementation of for this interface. Below you can find an example how to implement this interface with AutoMapper.

```csharp
public class Mapper : IMapper
{
    public TDestination Map<TDestination>(object source)
    {
        return AutoMapper.Mapper.Map<TDestination>(source);
    }

    public TDestination Map<TSource, TDestination>(
        TSource source,
        TDestination destination)
    {
        return AutoMapper.Mapper.Map(source, destination);
    }
}
```

Make sure you have initialized your AutoMapper configuration correctly.

```csharp
Mapper.Initialize(config =>
{
    config.CreateMap<Car, CarModel>();
    config.CreateMap<CarModel, Car>();
});
```
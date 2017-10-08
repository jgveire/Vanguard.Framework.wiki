The Vanguard Framework has two base controllers; the ControllerBase and the CrudController.

## ControllerBase
The controller base inherits from the ASP.NET Controller and only add a constructor and properties for the Command Dispatcher and the Query Dispatcher. No other functionality is made available. This base class make it easier to make use of the CQRS design pattern inside your application.

``` csharp
Route("v1/cars")]
public class CarsController : ControllerBase
{
    public CarsController(ICommandDispatcher commandDispatcher, IQueryDispatcher queryDispatcher)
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
// Setting up the car CRUD controller
[Route("v1/cars")]
public class CarController : CrudController<Guid, CarModel>
{
    public CarController(ICommandDispatcher commandDispatcher, IQueryDispatcher queryDispatcher)
        : base(commandDispatcher, queryDispatcher)
    {
    }
}
```
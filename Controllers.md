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
The CRUD controller makes it possible to do basic CRUD operations on a table while not exposing your data layer to your service layer. This is done by making use of the CQRS design pattern.
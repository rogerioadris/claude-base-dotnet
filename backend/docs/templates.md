# Templates de Código — Backend

## Entidade de Domínio

```csharp
// Auth.Domain/Entities/Example.cs
public sealed class Example
{
    // Construtor privado para uso exclusivo do EF Core
    private Example() { }

    // Construtor público para criação via domínio
    public Example(string name, string description)
    {
        Id          = Guid.NewGuid();
        Name        = name;
        Description = description;
        CreatedAt   = DateTime.UtcNow; // sempre UtcNow, nunca DateTime.Now
    }

    public Guid     Id          { get; private set; }
    public string   Name        { get; private set; } = default!;
    public string   Description { get; private set; } = default!;
    public DateTime CreatedAt   { get; private set; }
    public DateTime? UpdatedAt  { get; private set; }

    // Toda mutação via método público — sem setters públicos
    public void UpdateName(string name)
    {
        if (string.IsNullOrWhiteSpace(name))
            throw new Exceptions.DomainException("Nome não pode ser vazio.");

        Name      = name;
        UpdatedAt = DateTime.UtcNow;
    }
}
```

## Command

```csharp
// {Action}{Feature}Command.cs
public sealed record CreateExampleCommand(
    string Name,
    string Description
) : IRequest<ErrorOr<Guid>>;
```

```csharp
// {Action}{Feature}CommandHandler.cs
public sealed class CreateExampleCommandHandler(
    IExampleRepository exampleRepository,
    IAuditService      auditService,
    IUnitOfWork        unitOfWork
) : IRequestHandler<CreateExampleCommand, ErrorOr<Guid>>
{
    public async Task<ErrorOr<Guid>> Handle(CreateExampleCommand request, CancellationToken cancellationToken)
    {
        var exists = await exampleRepository.ExistsByNameAsync(request.Name, cancellationToken);
        if (exists)
            return Error.Conflict("Example.Duplicate", $"'{request.Name}' já existe."); // nunca throw

        var example = new Example(request.Name, request.Description);
        await exampleRepository.AddAsync(example, cancellationToken);
        await unitOfWork.SaveChangesAsync(cancellationToken); // save primeiro

        await auditService.LogAsync(                          // auditoria após save
            action:    "CREATE",
            tableName: "Examples",
            entityId:  example.Id.ToString(),
            newValues: JsonSerializer.Serialize(new { example.Name }),
            cancellationToken: cancellationToken);

        return example.Id;
    }
}
```

```csharp
// {Action}{Feature}CommandValidator.cs
public sealed class CreateExampleCommandValidator : AbstractValidator<CreateExampleCommand>
{
    public CreateExampleCommandValidator()
    {
        RuleFor(x => x.Name).NotEmpty().MaximumLength(150);
        RuleFor(x => x.Description).NotEmpty().MaximumLength(300);
    }
}
```

## Query

```csharp
// Get{Feature}ByIdQuery.cs
public sealed record GetExampleByIdQuery(Guid Id) : IRequest<ErrorOr<ExampleDto>>;

// ExampleDto.cs
public sealed record ExampleDto(Guid Id, string Name, string Description, DateTime CreatedAt);
```

```csharp
// Get{Feature}ByIdQueryHandler.cs
public sealed class GetExampleByIdQueryHandler(IExampleRepository exampleRepository)
    : IRequestHandler<GetExampleByIdQuery, ErrorOr<ExampleDto>>
{
    public async Task<ErrorOr<ExampleDto>> Handle(GetExampleByIdQuery request, CancellationToken cancellationToken)
    {
        var example = await exampleRepository.GetByIdAsync(request.Id, cancellationToken); // .AsNoTracking() no repositório

        if (example is null)
            return Error.NotFound("Example.NotFound", $"'{request.Id}' não encontrado.");

        return new ExampleDto(example.Id, example.Name, example.Description, example.CreatedAt);
    }
}
```

## Query com Paginação

```csharp
public sealed record GetAllExamplesQuery(
    int     Page     = 1,
    int     PageSize = 20,
    string? Search   = null
) : IRequest<ErrorOr<PagedResult<ExampleDto>>>;
```

## ValidationBehavior

```csharp
public sealed class ValidationBehavior<TRequest, TResponse>(
    IEnumerable<IValidator<TRequest>> validators
) : IPipelineBehavior<TRequest, TResponse> where TRequest : notnull
{
    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        if (!validators.Any()) return await next();

        var failures = validators
            .Select(v => v.Validate(new ValidationContext<TRequest>(request)))
            .SelectMany(r => r.Errors)
            .Where(f => f != null)
            .ToList();

        if (failures.Count == 0) return await next();

        var errors = failures
            .Select(f => Error.Validation(f.PropertyName, f.ErrorMessage))
            .ToList();

        return (TResponse)(dynamic)errors; // conversão implícita List<Error> → ErrorOr<T>
    }
}
```

## Controller

```csharp
[ApiController]
[Route("api/[controller]")]
[Authorize(Policy = AppPolicies.CanView)]
public sealed class ExamplesController(IMediator mediator) : ControllerBase
{
    [HttpGet]
    public async Task<IActionResult> GetAll(
        [FromQuery] int page = 1, [FromQuery] int pageSize = 20,
        [FromQuery] string? search = null, CancellationToken cancellationToken = default)
    {
        var result = await mediator.Send(new GetAllExamplesQuery(page, pageSize, search), cancellationToken);
        return result.ToActionResult(this, Ok);
    }

    [HttpGet("{id:guid}")]
    public async Task<IActionResult> GetById(Guid id, CancellationToken cancellationToken)
    {
        var result = await mediator.Send(new GetExampleByIdQuery(id), cancellationToken);
        return result.ToActionResult(this, Ok);
    }

    [HttpPost]
    [Authorize(Policy = AppPolicies.AdminOnly)]
    public async Task<IActionResult> Create([FromBody] CreateExampleCommand command, CancellationToken cancellationToken)
    {
        var result = await mediator.Send(command, cancellationToken);
        return result.ToActionResult(this, id => CreatedAtAction(nameof(GetById), new { id }, new { id }));
    }

    [HttpDelete("{id:guid}")]
    [Authorize(Policy = AppPolicies.AdminOnly)]
    public async Task<IActionResult> Delete(Guid id, CancellationToken cancellationToken)
    {
        var result = await mediator.Send(new DeleteExampleCommand(id), cancellationToken);
        return result.ToActionResult(this, _ => NoContent());
    }
}
```

## ErrorOrExtensions

```csharp
// Auth.API/Extensions/ErrorOrExtensions.cs
public static class ErrorOrExtensions
{
    public static IActionResult ToActionResult<T>(
        this ErrorOr<T>        result,
        ControllerBase         controller,
        Func<T, IActionResult> onSuccess)
        => result.IsError
            ? controller.MapErrors(result.Errors)
            : onSuccess(result.Value);

    private static IActionResult MapErrors(this ControllerBase controller, IReadOnlyList<Error> errors)
    {
        var first      = errors[0];
        var statusCode = first.Type switch
        {
            ErrorType.NotFound   => StatusCodes.Status404NotFound,
            ErrorType.Forbidden  => StatusCodes.Status403Forbidden,
            ErrorType.Conflict   => StatusCodes.Status409Conflict,
            ErrorType.Validation => StatusCodes.Status422UnprocessableEntity,
            _                    => StatusCodes.Status500InternalServerError,
        };
        return controller.Problem(statusCode: statusCode, title: first.Code, detail: first.Description);
    }
}
```

## DependencyInjection (Application)

```csharp
public static IServiceCollection AddApplicationServices(this IServiceCollection services)
{
    services.AddMediatR(cfg =>
    {
        cfg.RegisterServicesFromAssembly(Assembly.GetExecutingAssembly());
        // Ordem importa: Logging → Authorization → Validation → Handler
        cfg.AddOpenBehavior(typeof(LoggingBehavior<,>));
        cfg.AddOpenBehavior(typeof(AuthorizationBehavior<,>));
        cfg.AddOpenBehavior(typeof(ValidationBehavior<,>));
    });
    services.AddValidatorsFromAssembly(Assembly.GetExecutingAssembly());
    return services;
}
```

## Program.cs

`Program.cs` deve conter **apenas chamadas de alto nível** — toda a lógica de configuração fica em métodos de extensão em `Auth.API/Extensions/`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.AddApiServices();
var app = builder.Build();
await app.InitializeDatabaseAsync();
app.UseApiPipeline();
app.Run();
```

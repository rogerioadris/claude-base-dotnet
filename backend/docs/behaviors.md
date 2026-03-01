# MediatR Pipeline Behaviors

Os Behaviors são executados em cadeia antes (e depois) de cada Handler, na ordem registrada em `DependencyInjection.cs`.

```
Controller
   │
   └─► IMediator.Send(command/query)
              │
   ┌──────────▼──────────────────────────────┐
   │  LoggingBehavior                        │
   │  AuthorizationBehavior  ← claims        │
   │  ValidationBehavior     ← FluentValid.  │
   └──────────┬──────────────────────────────┘
              │
              ▼
         Handler (lógica de negócio)
```

---

## Behaviors Disponíveis

| Behavior | Arquivo | Responsabilidade |
|---|---|---|
| `LoggingBehavior` | `Common/Behaviors/LoggingBehavior.cs` | Log de entrada/saída e tempo de execução |
| `AuthorizationBehavior` | `Common/Behaviors/AuthorizationBehavior.cs` | Validação de claims do usuário autenticado |
| `ValidationBehavior` | `Common/Behaviors/ValidationBehavior.cs` | Validação de entrada via FluentValidation |

---

## AuthorizationBehavior — Validação de Claims

### Conceito

Commands e Queries que exigem um usuário autenticado implementam a interface marcadora `IAuthorizedRequest`. O `AuthorizationBehavior` intercepta esses requests no pipeline e verifica se o `ICurrentUserService` consegue resolver o `UserId` a partir do `ClaimsPrincipal`.

Isso mantém a lógica de autorização fora dos Controllers e dos Handlers, respeitando o princípio de responsabilidade única.

### ICurrentUserService

```csharp
// Auth.Application/Common/Interfaces/ICurrentUserService.cs
public interface ICurrentUserService
{
    Guid?   UserId { get; }
    string? Email  { get; }
    string? Name   { get; }
    bool    IsAuthenticated { get; }
}
```

A implementação fica em `Auth.API/Services/CurrentUserService.cs`, lendo os claims do `IHttpContextAccessor`:

```csharp
// Auth.API/Services/CurrentUserService.cs
public sealed class CurrentUserService(IHttpContextAccessor accessor) : ICurrentUserService
{
    private ClaimsPrincipal? User => accessor.HttpContext?.User;

    public Guid?   UserId          => Guid.TryParse(User?.FindFirstValue(ClaimTypes.NameIdentifier), out var id) ? id : null;
    public string? Email           => User?.FindFirstValue(ClaimTypes.Email);
    public string? Name            => User?.FindFirstValue(ClaimTypes.Name);
    public bool    IsAuthenticated => User?.Identity?.IsAuthenticated ?? false;
}
```

### Interface Marcadora

```csharp
// Auth.Application/Common/Interfaces/IAuthorizedRequest.cs

/// <summary>
/// Marque o Command/Query com esta interface para exigir usuário autenticado no pipeline.
/// </summary>
public interface IAuthorizedRequest { }
```

### AuthorizationBehavior

```csharp
// Auth.Application/Common/Behaviors/AuthorizationBehavior.cs
public sealed class AuthorizationBehavior<TRequest, TResponse>(
    ICurrentUserService currentUser)
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest  : IRequest<TResponse>
    where TResponse : IErrorOr
{
    public async Task<TResponse> Handle(
        TRequest                          request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken                 cancellationToken)
    {
        if (request is not IAuthorizedRequest)
            return await next();

        if (!currentUser.IsAuthenticated || currentUser.UserId is null)
            return UnauthorizedError();

        return await next();
    }

    private static TResponse UnauthorizedError()
    {
        var error = Error.Unauthorized(
            code:        "Auth.Unauthorized",
            description: "Usuário não autenticado.");

        // ErrorOr<T> — cria o resultado de erro via reflexão/downcast
        return (TResponse)(dynamic)error;
    }
}
```

> **Nota:** o cast `(TResponse)(dynamic)error` funciona porque `TResponse` implementa `IErrorOr` e `ErrorOr<T>` aceita conversão implícita de `Error`. Se preferir evitar o `dynamic`, use um método estático genérico auxiliar.

### Uso em Commands e Queries

Basta implementar `IAuthorizedRequest` no record:

```csharp
// Endpoint protegido — exige usuário autenticado no pipeline
public sealed record GetUserByIdQuery(Guid Id)
    : IRequest<ErrorOr<UserDto>>, IAuthorizedRequest;

// Endpoint público — NÃO implementa IAuthorizedRequest
public sealed record LoginUserCommand(string Email, string Password)
    : IRequest<ErrorOr<LoginUserResult>>;
```

O Handler pode injetar `ICurrentUserService` normalmente se precisar do `UserId`:

```csharp
public sealed class GetUserByIdQueryHandler(
    IUserRepository     users,
    ICurrentUserService currentUser)
    : IRequestHandler<GetUserByIdQuery, ErrorOr<UserDto>>
{
    public async Task<ErrorOr<UserDto>> Handle(GetUserByIdQuery request, CancellationToken ct)
    {
        // currentUser.UserId já foi validado pelo AuthorizationBehavior
        var user = await users.GetByIdAsync(request.Id, ct);
        if (user is null) return Errors.User.NotFound;

        return user.ToDto();
    }
}
```

---

## ClaimsPrincipalExtensions

Utilitário para leitura de claims diretamente do `ClaimsPrincipal` (usado nos Controllers quando necessário):

```csharp
// Auth.API/Extensions/ClaimsPrincipalExtensions.cs
public static class ClaimsPrincipalExtensions
{
    public static Guid GetUserId(this ClaimsPrincipal user)
    {
        var value = user.FindFirstValue(ClaimTypes.NameIdentifier)
            ?? throw new UnauthorizedAccessException("Claim 'sub' ausente no token.");

        return Guid.Parse(value);
    }

    public static string GetEmail(this ClaimsPrincipal user)
        => user.FindFirstValue(ClaimTypes.Email)
           ?? throw new UnauthorizedAccessException("Claim 'email' ausente no token.");
}
```

---

## Registro em DependencyInjection.cs

```csharp
// Auth.Application/DependencyInjection.cs
services.AddMediatR(cfg =>
{
    cfg.RegisterServicesFromAssembly(Assembly.GetExecutingAssembly());

    cfg.AddOpenBehavior(typeof(LoggingBehavior<,>));
    cfg.AddOpenBehavior(typeof(AuthorizationBehavior<,>));  // ← após Logging, antes de Validation
    cfg.AddOpenBehavior(typeof(ValidationBehavior<,>));
});

// Auth.API/Extensions/WebApplicationBuilderExtensions.cs
services.AddHttpContextAccessor();
services.AddScoped<ICurrentUserService, CurrentUserService>();
```

> A **ordem de registro importa**: o `AuthorizationBehavior` deve vir antes do `ValidationBehavior` para rejeitar requests não autenticados sem executar validações desnecessárias.

---

## Claims Incluídas no JWT

| Claim (tipo) | Valor | Mapped de |
|---|---|---|
| `ClaimTypes.NameIdentifier` (`sub`) | `Guid` do usuário | `User.Id` |
| `ClaimTypes.Email` (`email`) | E-mail | `User.Email` |
| `ClaimTypes.Name` (`name`) | Nome completo | `User.Name` |
| `ClaimTypes.Role` (`role`) | Nome do role | `AppRoles.*` |
| `jti` | UUID único do token | `Guid.NewGuid()` |

Geradas em `Auth.Infrastructure/Services/JwtService.cs` → `GenerateAccessToken(User user, IEnumerable<string> roles)`.

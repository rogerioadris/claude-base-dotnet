# Autenticação e Autorização — Backend

Veja o modelo de segurança completo (papéis, hierarquia, fluxo) em [`../../docs/auth.md`](../../docs/auth.md).

> **Importante:** o projeto **não usa ASP.NET Core Identity**. Autenticação e hashing são implementados manualmente via serviços de infraestrutura, com JWT para acesso e tokens de refresh na tabela `RefreshTokens`.

---

## Stack de Autenticação

| Componente           | Tecnologia                                                      |
|----------------------|-----------------------------------------------------------------|
| Entidades de usuário | Domínio próprio (`User`, `Role`, `UserClaim`, `Permission`)     |
| Token                | JWT Bearer (`Microsoft.AspNetCore.Authentication.JwtBearer`)    |
| Hashing de senha     | BCrypt (`BCrypt.Net-Next`)                                      |
| Autorização          | ASP.NET Core Authorization com Policies                         |

---

## Pacotes NuGet Obrigatórios

```
Microsoft.AspNetCore.Authentication.JwtBearer  → Auth.API
BCrypt.Net-Next                                → Auth.Infrastructure
```

---

## Constantes de Role e Policy

```csharp
// Auth.Domain/Constants/AppRoles.cs
public static class AppRoles
{
    public const string Admin          = "Admin";
    public const string Staff          = "Staff";
    public const string Representative = "Representative";
    public const string Customer       = "Customer";
}

// Auth.Domain/Constants/AppPolicies.cs
public static class AppPolicies
{
    public const string AdminOnly    = "AdminOnly";
    public const string CanImport    = "CanImport";
    public const string CanReconcile = "CanReconcile";
    public const string CanView      = "CanView";
}
```

---

## Entidades de Identidade (domínio próprio)

```csharp
// Auth.Domain/Entities/User.cs
public sealed class User
{
    private User() { } // EF Core

    public User(string name, string email, string passwordHash)
    {
        Id           = Guid.NewGuid();
        Name         = name;
        Email        = email.ToLowerInvariant();
        PasswordHash = passwordHash;
        IsActive     = true;
        CreatedAt    = DateTime.UtcNow;
    }

    public Guid      Id           { get; private set; }
    public string    Name         { get; private set; } = string.Empty;
    public string    Email        { get; private set; } = string.Empty;
    public string    PasswordHash { get; private set; } = string.Empty;
    public bool      IsActive     { get; private set; }
    public DateTime  CreatedAt    { get; private set; }
    public DateTime? UpdatedAt    { get; private set; }
    public DateTime? DeletedAt    { get; private set; }
    public bool      IsDeleted    => DeletedAt.HasValue;

    public ICollection<UserRole>       UserRoles   { get; private set; } = new List<UserRole>();
    public ICollection<UserClaim>      Claims      { get; private set; } = new List<UserClaim>();
    public ICollection<UserPermission> Permissions { get; private set; } = new List<UserPermission>();
    public ICollection<RefreshToken>   RefreshTokens { get; private set; } = new List<RefreshToken>();

    public void AssignRole(Role role)      { if (UserRoles.All(r => r.RoleId != role.Id)) UserRoles.Add(new UserRole(Id, role.Id)); }
    public void UpdateName(string name)    { Name = name; UpdatedAt = DateTime.UtcNow; }
    public void UpdateEmail(string email)  { Email = email.ToLowerInvariant(); UpdatedAt = DateTime.UtcNow; }
    public void Delete()                   { DeletedAt = DateTime.UtcNow; IsActive = false; }
    public void GrantPermission(Permission p) { if (Permissions.All(up => up.PermissionId != p.Id)) Permissions.Add(new UserPermission(Id, p.Id)); }
    public void RevokePermission(Guid permId) { /* remove da coleção */ }
}
```

```csharp
// Auth.Domain/Entities/RefreshToken.cs
public sealed class RefreshToken
{
    private RefreshToken() { } // EF Core

    public RefreshToken(Guid userId, string token, DateTime expiresAt)
    {
        Id        = Guid.NewGuid();
        UserId    = userId;
        Token     = token;
        ExpiresAt = expiresAt;
        CreatedAt = DateTime.UtcNow;
    }

    public Guid      Id        { get; private set; }
    public Guid      UserId    { get; private set; }
    public string    Token     { get; private set; } = string.Empty;
    public DateTime  ExpiresAt { get; private set; }
    public DateTime  CreatedAt { get; private set; }
    public DateTime? RevokedAt { get; private set; }

    public bool IsRevoked => RevokedAt.HasValue;
    public bool IsExpired => DateTime.UtcNow >= ExpiresAt;
    public bool IsActive  => !IsRevoked && !IsExpired;

    public void Revoke() => RevokedAt = DateTime.UtcNow;
}
```

---

## IPasswordHasher (interface)

```csharp
// Auth.Application/Common/Interfaces/IPasswordHasher.cs
public interface IPasswordHasher
{
    string Hash(string password);
    bool   Verify(string password, string hash);
}
```

A implementação fica em `Auth.Infrastructure/Services/PasswordHasher.cs` usando BCrypt com `workFactor: 12`.

---

## IJwtService (interface)

```csharp
// Auth.Application/Common/Interfaces/IJwtService.cs
public interface IJwtService
{
    string           GenerateAccessToken(User user, IEnumerable<string> roles);
    string           GenerateRefreshToken();
    ClaimsPrincipal? ValidateToken(string token);
}
```

A implementação fica em `Auth.Infrastructure/Services/JwtService.cs`.

Claims incluídas no access token: `sub` (userId), `email`, `role`, `name`, `jti`.

---

## IAuditService (interface)

```csharp
// Auth.Application/Common/Interfaces/IAuditService.cs
public interface IAuditService
{
    Task LogAsync(
        string    action,
        string    tableName,
        string?   entityId          = null,
        Guid?     userId            = null,
        string?   userName          = null,
        string?   oldValues         = null,
        string?   newValues         = null,
        string?   ipAddress         = null,
        CancellationToken cancellationToken = default);
}
```

Ações padronizadas: `"CREATE"`, `"UPDATE"`, `"DELETE"`, `"LOGIN"`, `"LOGOUT"`, `"ASSIGN_PERMISSION"`, `"REVOKE_PERMISSION"`, `"SEED"`.

---

## Configuração em Program.cs

```csharp
// Auth.API/Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.AddApiServices();
var app = builder.Build();
await app.InitializeDatabaseAsync();
app.UseApiPipeline();
app.Run();
```

```csharp
// Auth.API/Extensions/WebApplicationBuilderExtensions.cs (trecho relevante)

// JWT Bearer
.AddJwtBearer(options =>
{
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer           = true,
        ValidateAudience         = true,
        ValidateLifetime         = true,
        ValidateIssuerSigningKey = true,
        ValidIssuer              = jwtSettings["Issuer"],
        ValidAudience            = jwtSettings["Audience"],
        IssuerSigningKey         = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(jwtSettings["SecretKey"]!)),
    };
});

// Authorization — Policies refletem a hierarquia de roles
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy(AppPolicies.AdminOnly,    p => p.RequireRole(AppRoles.Admin));
    options.AddPolicy(AppPolicies.CanImport,    p => p.RequireRole(AppRoles.Admin, AppRoles.Staff));
    options.AddPolicy(AppPolicies.CanReconcile, p => p.RequireRole(AppRoles.Admin, AppRoles.Staff, AppRoles.Representative));
    options.AddPolicy(AppPolicies.CanView,      p => p.RequireAuthenticatedUser());
});

// Middleware (ordem obrigatória)
app.UseCors("AllowAngular");
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```

---

## Feature Auth — Estrutura de Pastas

```
Auth.Application/Features/Auth/
└── Commands/
    ├── LoginUser/
    │   ├── LoginUserCommand.cs
    │   ├── LoginUserCommandHandler.cs       ← busca User por email, valida hash, emite tokens
    │   └── LoginUserCommandValidator.cs
    ├── RefreshToken/
    │   ├── RefreshTokenCommand.cs
    │   └── RefreshTokenCommandHandler.cs    ← valida RefreshToken.IsActive, rotaciona tokens
    └── Logout/
        ├── LogoutCommand.cs
        └── LogoutCommandHandler.cs          ← revoga todos os RefreshTokens ativos do usuário
```

### LoginUserCommand

```csharp
public sealed record LoginUserCommand(
    string Email,
    string Password
) : IRequest<ErrorOr<LoginUserResult>>;

public sealed record LoginUserResult(
    string AccessToken,
    string RefreshToken,
    int    ExpiresIn
);
```

---

## AuthController

```csharp
[ApiController]
[Route("api/auth")]
public class AuthController(IMediator mediator) : ControllerBase
{
    [HttpPost("login")]
    public async Task<IActionResult> Login(LoginUserCommand command, CancellationToken ct)
        => (await mediator.Send(command, ct)).ToActionResult(this, Ok);

    [HttpPost("refresh")]
    public async Task<IActionResult> Refresh(RefreshTokenCommand command, CancellationToken ct)
        => (await mediator.Send(command, ct)).ToActionResult(this, Ok);

    [HttpPost("logout")]
    [Authorize]
    public async Task<IActionResult> Logout(CancellationToken ct)
        => (await mediator.Send(new LogoutCommand(User.GetUserId()), ct))
            .ToActionResult(this, _ => NoContent());
}
```

---

## Uso de [Authorize] nos Controllers

```csharp
// Somente Admin
[Authorize(Policy = AppPolicies.AdminOnly)]
[HttpDelete("{id:guid}")]
public async Task<IActionResult> Delete(Guid id, CancellationToken ct) { ... }

// Admin e Staff
[Authorize(Policy = AppPolicies.CanImport)]
[HttpPost]
public async Task<IActionResult> Import(...) { ... }
```

> Prefira sempre `[Authorize(Policy = AppPolicies.XXX)]` com as constantes — evita strings soltas.

---

## Respostas de Erro (401 / 403)

```json
// 401 — Não Autenticado
{ "status": 401, "title": "Auth.InvalidCredentials", "detail": "E-mail ou senha incorretos." }

// 403 — Acesso Negado
{ "status": 403, "title": "Forbidden", "detail": "Permissão insuficiente para esta operação." }
```

---

## Tabelas Criadas no MariaDB

| Tabela            | Conteúdo                                    |
|-------------------|---------------------------------------------|
| `Users`           | Usuários do sistema (soft-delete)           |
| `Roles`           | Papéis disponíveis                          |
| `Permissions`     | Permissões granulares (resource + action)   |
| `UserRoles`       | N:N Usuário ↔ Role                          |
| `RolePermissions` | N:N Role ↔ Permission                       |
| `UserPermissions` | N:N Usuário ↔ Permission (extras diretas)   |
| `UserClaims`      | Claims adicionais por usuário               |
| `RefreshTokens`   | Tokens de renovação do JWT                  |
| `AuditLogs`       | Auditoria imutável                          |

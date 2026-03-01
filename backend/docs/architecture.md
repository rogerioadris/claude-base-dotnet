# Arquitetura do Backend

## Stack

| Camada | Tecnologia | Versão |
|--------|-----------|--------|
| API | ASP.NET Core Web API | .NET 8 |
| Mediator/CQRS | MediatR | 12.x |
| Resultado tipado | ErrorOr | 2.x |
| Validação | FluentValidation + MediatR Pipeline | 11.x |
| ORM | Entity Framework Core | 8.x |
| Banco | MariaDB | — |
| Autenticação | JWT Bearer + BCrypt (custom) | — |
| Hashing de senha | BCrypt.Net-Next | — |
| Testes | xUnit + Moq | — |

## Command vs Query

| Tipo | Uso | Retorna |
|------|-----|---------|
| **Command** | Muda estado: criar, atualizar, deletar | `ErrorOr<Guid>` / `ErrorOr<Unit>` |
| **Query** | Apenas leitura, nunca altera estado | `ErrorOr<UserDto>` / `ErrorOr<PagedResult<T>>` |

---

## Estrutura de Pastas

```
Auth.API/
├── Controllers/
├── Extensions/
│   ├── WebApplicationBuilderExtensions.cs
│   ├── WebApplicationExtensions.cs
│   ├── ErrorOrExtensions.cs
│   └── ClaimsPrincipalExtensions.cs
├── Program.cs
└── appsettings.json

Auth.Application/
├── Common/
│   ├── Behaviors/
│   │   ├── LoggingBehavior.cs
│   │   ├── AuthorizationBehavior.cs
│   │   └── ValidationBehavior.cs
│   ├── Interfaces/
│   │   ├── IUnitOfWork.cs
│   │   ├── IPasswordHasher.cs
│   │   ├── IJwtService.cs
│   │   ├── IAuditService.cs
│   │   ├── IUserRepository.cs
│   │   ├── IRoleRepository.cs
│   │   ├── IPermissionRepository.cs
│   │   └── IRefreshTokenRepository.cs
│   └── PagedResult.cs
├── Features/
│   ├── Auth/
│   │   └── Commands/
│   │       ├── LoginUser/
│   │       ├── RefreshToken/
│   │       └── Logout/
│   ├── Users/
│   │   ├── Commands/
│   │   │   ├── CreateUser/
│   │   │   ├── UpdateUser/
│   │   │   └── DeleteUser/
│   │   └── Queries/
│   │       ├── GetUserById/
│   │       └── GetAllUsers/
│   └── Permissions/
│       └── Commands/
│           ├── AssignPermission/
│           └── RevokePermission/
└── DependencyInjection.cs

Auth.Domain/
├── Entities/
│   ├── User.cs
│   ├── Role.cs
│   ├── Permission.cs
│   ├── UserRole.cs
│   ├── RolePermission.cs
│   ├── UserPermission.cs
│   ├── UserClaim.cs
│   ├── RefreshToken.cs
│   └── AuditLog.cs
├── Constants/
│   ├── AppRoles.cs
│   └── AppPolicies.cs
└── Exceptions/
    └── DomainException.cs

Auth.Infrastructure/
├── Data/
│   ├── AppDbContext.cs
│   ├── Configurations/         ← um IEntityTypeConfiguration<T> por entidade
│   └── Migrations/
├── Repositories/
│   ├── UnitOfWork.cs
│   ├── UserRepository.cs
│   ├── RoleRepository.cs
│   ├── PermissionRepository.cs
│   └── RefreshTokenRepository.cs
├── Services/
│   ├── PasswordHasher.cs
│   ├── JwtService.cs
│   └── AuditService.cs
└── DependencyInjection.cs

Auth.Tests/
├── Unit/Features/
└── Integration/Controllers/
```

## Fluxo CQRS via MediatR

Toda operação é representada por um `Command` ou `Query` despachado pelo Controller e processado por um Handler dedicado.

```
Controller
   │
   └─► IMediator.Send(command/query)
              │
              ▼
   [Pipeline Behaviors — executados em ordem]
   1. LoggingBehavior        → registra entrada/saída e tempo de execução
   2. AuthorizationBehavior  → valida claims do usuário autenticado (IAuthorizedRequest)
   3. ValidationBehavior     → valida o request com FluentValidation; retorna erro 400 se inválido
              │
              ▼
         Handler (lógica de negócio pura)
              │
              ├── IUserRepository / IRoleRepository / ...
              ├── IUnitOfWork    → persiste via EF Core
              └── IAuditService  → registra operações em AuditLogs
```

**Regras do fluxo:**

- **Controllers** delegam 100% para `IMediator.Send()` — sem lógica de negócio
- **Commands** retornam `ErrorOr<Guid>` ou `ErrorOr<Unit>`; **Queries** retornam `ErrorOr<TDto>` ou `ErrorOr<PagedResult<T>>`
- **Handlers nunca lançam exceções** para erros de negócio — usam `ErrorOr` para retornar erros tipados
- **Behaviors** abortam o pipeline retornando `ErrorOr` de erro quando detectam falha (sem chamar `next()`)
- **`[Authorize(Policy = ...)]`** no Controller filtra por role antes mesmo de chegar ao MediatR; o `AuthorizationBehavior` valida os claims após essa camada

> Detalhes de cada Behavior e exemplos de uso em [`behaviors.md`](behaviors.md).

## Responsabilidade por Camada

| Camada | Responsabilidade |
|--------|--------------------|
| `Domain` | Entidades, enums, exceções de domínio e constantes |
| `Application` | Casos de uso, commands, queries, handlers e behaviors (MediatR + ErrorOr) |
| `Infrastructure` | EF Core + MariaDB, implementações de repositório, serviços de JWT/BCrypt/Auditoria |
| `API` | Controllers, middlewares, configuração do ASP.NET Core |

## Autenticação e Autorização

> O projeto **não usa ASP.NET Core Identity**. Autenticação e hashing são implementados manualmente.

- **Entidades de identidade**: `User`, `UserClaim`, `Role`, `RefreshToken`, `Permission` — entidades de domínio puras, sem herança de `IdentityUser`/`IdentityRole`.
- **`IPasswordHasher`**: interface em `Application/Common/Interfaces/`; implementada em `Infrastructure/Services/PasswordHasher.cs` via BCrypt.
- **`IJwtService`**: gera access token (JWT, 60 min) e refresh token (7 dias); valida tokens.
- **`IAuditService`**: registra todas as operações relevantes na tabela `AuditLogs`.
- **JWT Bearer**: token stateless para autenticação da API (access token + refresh token).
- **`AppDbContext`**: estende `DbContext` diretamente (sem `IdentityDbContext`).
- **Policies**: hierarquia de papéis (`Admin → Staff → Representative → Customer`) implementada via `AddAuthorization` com `RequireRole` composto.
- Consulte [`auth.md`](auth.md) para templates de código, configuração completa e lista de policies.

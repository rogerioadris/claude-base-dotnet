# Planejamento de Desenvolvimento — Backend

Checklist de referência para guiar o desenvolvimento do backend do início ao fim.
Siga a ordem das fases e marque cada item ao concluí-lo.

---

## Fase 0 — Configuração do Ambiente

### Infraestrutura Local

- [ ] Clonar o repositório
- [ ] Copiar `appsettings.Development.example.json` → `appsettings.Development.json` e preencher os valores reais (incluindo `SeedSettings`)
- [ ] Subir o MariaDB localmente (ex: instalação local ou serviço gerenciado)

### Serviços e Portas

| Serviço  | Porta(s)    |
|----------|-------------|
| API      | 5000 / 5001 |
| MariaDB  | 3306        |

---

## Fase 1 — Estrutura da Solução .NET

- [ ] Criar a solução: `dotnet new sln -n Auth`
- [ ] Criar e adicionar os projetos à solução:

```bash
dotnet new webapi   -n Auth.API
dotnet new classlib -n Auth.Application
dotnet new classlib -n Auth.Domain
dotnet new classlib -n Auth.Infrastructure
dotnet new xunit    -n Auth.Tests

dotnet sln add Auth.API/Auth.API.csproj
dotnet sln add Auth.Application/Auth.Application.csproj
dotnet sln add Auth.Domain/Auth.Domain.csproj
dotnet sln add Auth.Infrastructure/Auth.Infrastructure.csproj
dotnet sln add Auth.Tests/Auth.Tests.csproj
```

- [ ] Configurar referências entre projetos:
  - `API` → `Application` e `Infrastructure`
  - `Application` → `Domain`
  - `Infrastructure` → `Application` e `Domain`
  - `Tests` → `Application` e `Infrastructure`

- [ ] Habilitar `<Nullable>enable</Nullable>` em todos os `.csproj`

### Pacotes NuGet por Projeto

**Auth.Application**

```bash
dotnet add package MediatR --version 12.*
dotnet add package FluentValidation.DependencyInjectionExtensions --version 11.*
dotnet add package ErrorOr --version 2.*
```

**Auth.Infrastructure**

```bash
dotnet add package Microsoft.EntityFrameworkCore --version 8.*
dotnet add package Pomelo.EntityFrameworkCore.MySql --version 8.*
// Nota: O provider MySql é totalmente compatível e recomendado para o uso com o MariaDB na stack atual.
dotnet add package Microsoft.EntityFrameworkCore.Design --version 8.*
dotnet add package BCrypt.Net-Next --version 4.*
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer --version 8.*
```

**Auth.API**

```bash
dotnet add package Swashbuckle.AspNetCore --version 6.*
dotnet add package Microsoft.EntityFrameworkCore.Design --version 8.*
```

**Auth.Tests**

```bash
dotnet add package Moq
dotnet add package FluentAssertions
```

---

## Fase 2 — Domínio Base

### Constantes

- [ ] Criar `Auth.Domain/Constants/AppRoles.cs` (`Admin`, `Staff`, `Representative`, `Customer`)
- [ ] Criar `Auth.Domain/Constants/AppPolicies.cs` (`AdminOnly`, `CanImport`, `CanReconcile`, `CanView`)

### Exceções

- [ ] Criar `Auth.Domain/Exceptions/DomainException.cs`

### Entidades de Identidade

> O domínio **não** estende `IdentityUser`. Entidades próprias com construtor privado para EF Core, sem setters públicos e mutações via métodos.

- [ ] Criar `Auth.Domain/Entities/User.cs`
- [ ] Criar `Auth.Domain/Entities/Role.cs`
- [ ] Criar `Auth.Domain/Entities/Permission.cs`
- [ ] Criar `Auth.Domain/Entities/UserRole.cs` (tabela de junção N:N)
- [ ] Criar `Auth.Domain/Entities/RolePermission.cs` (tabela de junção N:N)
- [ ] Criar `Auth.Domain/Entities/UserPermission.cs` (tabela de junção N:N)
- [ ] Criar `Auth.Domain/Entities/UserClaim.cs`
- [ ] Criar `Auth.Domain/Entities/RefreshToken.cs` (propriedades: `IsRevoked`, `IsExpired`, `IsActive`)
- [ ] Criar `Auth.Domain/Entities/AuditLog.cs` (imutável — sem métodos de mutação)

---

## Fase 3 — Infraestrutura e Banco de Dados

- [ ] Criar `Auth.Infrastructure/Data/AppDbContext.cs` estendendo `DbContext` (sem Identity)
- [ ] Adicionar `DbSet<T>` para cada entidade
- [ ] Criar `IEntityTypeConfiguration<T>` para cada entidade em `Infrastructure/Data/Configurations/`
  - Configurar `HasQueryFilter(u => !u.IsDeleted)` na entidade `User`
  - Configurar chaves compostas nas tabelas de junção
- [ ] Registrar `AppDbContext` com a connection string do MariaDB em `DependencyInjection.cs`
- [ ] Criar e aplicar a migration inicial com seed:

```bash
dotnet ef migrations add InitialMigration \
  --project Auth.Infrastructure \
  --startup-project Auth.API

dotnet ef database update \
  --project Auth.Infrastructure \
  --startup-project Auth.API
```

- [ ] Confirmar que as 9 tabelas foram criadas no MariaDB
- [ ] Confirmar que o seed criou os 4 roles, as 7 permissões e o usuário admin

---

## Fase 4 — Application Core (Behaviors e Interfaces)

- [ ] Criar `Auth.Application/Common/Interfaces/IUnitOfWork.cs`
- [ ] Criar `Auth.Application/Common/Interfaces/IPasswordHasher.cs`
- [ ] Criar `Auth.Application/Common/Interfaces/IJwtService.cs`
- [ ] Criar `Auth.Application/Common/Interfaces/IAuditService.cs`
- [ ] Criar `Auth.Application/Common/Interfaces/IUserRepository.cs`
- [ ] Criar `Auth.Application/Common/Interfaces/IRoleRepository.cs`
- [ ] Criar `Auth.Application/Common/Interfaces/IPermissionRepository.cs`
- [ ] Criar `Auth.Application/Common/Interfaces/IRefreshTokenRepository.cs`
- [ ] Criar `Auth.Application/Common/PagedResult.cs`
- [ ] Criar `Auth.Application/Common/Interfaces/IAuthorizedRequest.cs` (interface marcadora)
- [ ] Criar `Auth.Application/Common/Interfaces/ICurrentUserService.cs`
- [ ] Implementar `LoggingBehavior<TRequest, TResponse>` em `Application/Common/Behaviors/`
- [ ] Implementar `AuthorizationBehavior<TRequest, TResponse>` em `Application/Common/Behaviors/`
- [ ] Implementar `ValidationBehavior<TRequest, TResponse>` retornando `ErrorOr<T>` em `Application/Common/Behaviors/`
- [ ] Registrar MediatR + Behaviors + Validators em `AddApplicationServices()`:

```csharp
// Ordem do pipeline: Logging → Authorization → Validation → Handler
cfg.AddOpenBehavior(typeof(LoggingBehavior<,>));
cfg.AddOpenBehavior(typeof(AuthorizationBehavior<,>));
cfg.AddOpenBehavior(typeof(ValidationBehavior<,>));
```

---

## Fase 5 — Autenticação e Autorização

- [ ] Implementar `PasswordHasher.cs` em `Infrastructure/Services/` usando BCrypt (`workFactor: 12`)
- [ ] Implementar `JwtService.cs` em `Infrastructure/Services/` — claims: `sub` (userId), `email`, `role`, `name`, `jti`
- [ ] Implementar `AuditService.cs` em `Infrastructure/Services/`
- [ ] Implementar `CurrentUserService.cs` em `Auth.API/Services/` via `IHttpContextAccessor`
- [ ] Registrar `ICurrentUserService` e `IHttpContextAccessor` em `WebApplicationBuilderExtensions.cs`
- [ ] Implementar repositórios: `UserRepository`, `RoleRepository`, `PermissionRepository`, `RefreshTokenRepository`
- [ ] Implementar `UnitOfWork.cs`
- [ ] Registrar todos os serviços e repositórios em `Infrastructure/DependencyInjection.cs`
- [ ] Configurar JWT Bearer em `WebApplicationBuilderExtensions.cs`
- [ ] Registrar as policies em `AddAuthorization(...)` (ver [`auth.md`](auth.md))
- [ ] Criar a feature Auth:
  - `LoginUser` — busca User por email, valida hash, emite tokens, registra auditoria
  - `RefreshToken` — valida `RefreshToken.IsActive`, rotaciona tokens
  - `Logout` — revoga todos os RefreshTokens ativos do usuário, registra auditoria
- [ ] Criar `AuthController` com os endpoints `/api/auth/login`, `/refresh`, `/logout`
- [ ] Testar o fluxo completo: login → access token → chamada autenticada → refresh → logout

---

## Fase 6 — Usuários e Permissões

- [ ] Feature `Users`:
  - Commands: `CreateUser`, `UpdateUser`, `DeleteUser` + respectivos Validators
  - Queries: `GetUserById`, `GetAllUsers` (paginado)
- [ ] Feature `Permissions`:
  - Commands: `AssignPermissionToUser`, `RevokePermissionFromUser` + respectivos Validators
- [ ] Criar `UsersController` com `[Authorize(Policy = AppPolicies.AdminOnly)]`
- [ ] Criar `PermissionsController` com `[Authorize(Policy = AppPolicies.AdminOnly)]`

---

## Fase 7 — Configuração Final da API

- [ ] Configurar `JsonNamingPolicy.CamelCase` globalmente em `AddControllers()`
- [ ] Configurar CORS lendo as origens permitidas do `appsettings.json` (ex: `CorsSettings:AllowedOrigins`)
- [ ] Criar `WebApplicationExtensions.cs` com `InitializeDatabaseAsync()` e `UseApiPipeline()`
- [ ] Confirmar ordem do middleware no `UseApiPipeline()`:
  1. `UseCors`
  2. `UseAuthentication`
  3. `UseAuthorization`
  4. `MapControllers`
- [ ] Criar `ErrorOrExtensions.cs` em `Auth.API/Extensions/`
- [ ] Criar `ClaimsPrincipalExtensions.cs` em `Auth.API/Extensions/`
- [ ] Validar Swagger funcionando em `http://localhost:5000/swagger`
- [ ] Validar Swagger com suporte a JWT Bearer (botão "Authorize")
- [ ] Confirmar `.gitignore` excluindo `appsettings.Development.json` e `appsettings.Production.json`
- [ ] Garantir que `appsettings.Development.example.json` existe com valores fictícios e `SeedSettings`

---

## Fase 8 — Testes e Qualidade

- [ ] Testes unitários para `LoginUserCommandHandler`
- [ ] Testes unitários para `CreateUserCommandHandler`
- [ ] Testes de integração para `AuthController`
- [ ] Executar todos os testes: `dotnet test`
- [ ] Revisar que nenhum Handler lança exceção para erros de negócio (apenas `ErrorOr`)
- [ ] Revisar que nenhuma entidade de domínio é exposta diretamente nas responses

---

## Checklist de Revisão Final

- [ ] Todos os `.csproj` com `<Nullable>enable</Nullable>`
- [ ] Nenhum `DateTime.Now` — apenas `DateTime.UtcNow`
- [ ] Nenhum setter público nas entidades de domínio
- [ ] Nenhum `throw` para erros de negócio nos Handlers
- [ ] Nenhuma entidade exposta na API — sempre DTOs
- [ ] Nenhum `IMediator` injetado dentro de Handler
- [ ] `SaveChangesAsync` antes de `IAuditService.LogAsync`
- [ ] `.AsNoTracking()` em todos os Query Handlers
- [ ] Hashing de senha via `IPasswordHasher` — nunca armazenar senha em texto puro
- [ ] `RefreshToken.IsActive` verificado antes de rotacionar tokens
- [ ] `appsettings.Development.json` fora do controle de versão
- [ ] `appsettings.Development.example.json` atualizado com novos campos (incluindo `SeedSettings`)
- [ ] Todos os testes passando: `dotnet test`
- [ ] Swagger documentado e acessível

---

> **Referências rápidas**
> - Arquitetura e estrutura: [`architecture.md`](architecture.md)
> - Convenções e nomenclatura: [`conventions.md`](conventions.md)
> - Templates de código: [`templates.md`](templates.md)
> - Infraestrutura e configurações: [`infra.md`](infra.md)
> - Autenticação e policies: [`auth.md`](auth.md)
> - Domínio do sistema: [`../../docs/domain.md`](../../docs/domain.md)
> - Sequência para novo recurso: [`new-feature.md`](new-feature.md)

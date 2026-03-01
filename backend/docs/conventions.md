# Convenções do Backend

## Entidades de Domínio

- Construtor sem parâmetros `private` para uso exclusivo do EF Core.
- **Nenhum setter público** — toda mutação via métodos públicos (ex: `user.UpdateName(...)`).
- Comportamento de negócio vive na entidade, não em serviços.
- Use `DateTime.UtcNow` sempre — **nunca** `DateTime.Now`.

## C# e .NET

- **Nullable obrigatório**: todos os `.csproj` devem ter `<Nullable>enable</Nullable>` — trate nulos explicitamente.
- **Primary constructor** (C# 12) nos Handlers para injeção de dependência.
- **JSON**: configure `JsonNamingPolicy.CamelCase` globalmente — todas as respostas da API devem usar camelCase.

## ErrorOr

- Handlers retornam `ErrorOr<T>` — **nunca lance exceções** para erros de negócio.
- Use os helpers semânticos para criar erros:
  - `Error.Validation("Campo", "Mensagem")` — falha de validação de negócio
  - `Error.NotFound("Entidade", "Mensagem")` — recurso não encontrado
  - `Error.Conflict("Campo", "Mensagem")` — conflito de estado (ex: duplicata)
  - `Error.Failure("Código", "Mensagem")` — falha genérica
- Controllers consomem o resultado via `.ToActionResult()` (extensão em `Auth.API/Extensions/ErrorOrExtensions.cs`).
- Exceções lançadas por infraestrutura (EF Core) continuam sendo capturadas pelo middleware global de exceções.

## MediatR / CQRS

- `Command` e `Query` são sempre `sealed record` implementando `IRequest<ErrorOr<T>>`.
- Nome de Command no imperativo: `CreateUserCommand`, `DeleteUserCommand`.
- Nome de Query descritivo: `GetUserByIdQuery`, `GetAllUsersQuery`.
- **Um Handler por arquivo**, classe `sealed` — nunca agrupe múltiplos Handlers.
- **Nunca reutilize Handlers** entre features.
- **Nunca injete `IMediator` dentro de um Handler** — apenas repositórios e serviços.
- Cada Query tem seu próprio DTO — evite DTOs "universais".
- Pipeline Behaviors são a única exceção cross-cutting (logging, validação).
- **Query Handlers**: use `.AsNoTracking()` em todas as consultas de leitura; projete para DTO via `.Select()` — nunca retorne entidades do handler.

## Auditoria

- Todo CREATE, UPDATE e DELETE em entidades relevantes deve chamar `IAuditService.LogAsync(...)`.
- Ações padronizadas: `"CREATE"`, `"UPDATE"`, `"DELETE"`, `"LOGIN"`, `"LOGOUT"`, `"ASSIGN_PERMISSION"`, `"REVOKE_PERMISSION"`.
- `oldValues` e `newValues` devem ser serializados como JSON via `System.Text.Json.JsonSerializer.Serialize(...)`.
- Nunca chame `IAuditService` antes de `SaveChangesAsync` — registre a auditoria após confirmar a operação.

## Controllers e API

- Actions com máximo 5–10 linhas: apenas receber, despachar via `IMediator`, responder.
- Nunca acesse `DbContext` diretamente no Handler — use repositório ou `IUnitOfWork`.
- Resultados `ErrorOr<T>` são convertidos para HTTP via `.ToActionResult(this, Ok)` — erros mapeiam automaticamente para `Problem()` com status HTTP semântico (404, 403, 409, 422, 401, 500).
- Nunca exponha entidades de domínio — sempre mapeie para DTO antes de retornar.
- Nunca commite segredos — gere `appsettings.Development.example.json` para configs sensíveis.

## Nomenclatura de Arquivos

| Tipo | Padrão | Exemplo |
|------|--------|---------|-
| Entidade | `PascalCase.cs` | `User.cs` |
| Command | `{Action}{Feature}Command.cs` | `CreateUserCommand.cs` |
| Handler | `{Action}{Feature}CommandHandler.cs` | `CreateUserCommandHandler.cs` |
| Validator | `{Action}{Feature}CommandValidator.cs` | `CreateUserCommandValidator.cs` |
| Query | `Get{Feature}By{Criteria}Query.cs` | `GetUserByIdQuery.cs` |
| DTO | `{Feature}Dto.cs` / `{Feature}SummaryDto.cs` | `UserDto.cs` |
| Repositório | `I{Feature}Repository.cs` | `IUserRepository.cs` |
| Controller | `{Feature}sController.cs` | `UsersController.cs` |
| Teste | `{Class}Tests.cs` | `CreateUserCommandHandlerTests.cs` |

## Pacotes NuGet Obrigatórios

```xml
<!-- Auth.Application.csproj -->
<PackageReference Include="MediatR" Version="12.*" />
<PackageReference Include="FluentValidation.DependencyInjectionExtensions" Version="11.*" />
<PackageReference Include="ErrorOr" Version="2.*" />

<!-- Auth.Infrastructure.csproj -->
<PackageReference Include="Microsoft.EntityFrameworkCore" Version="8.*" />
<PackageReference Include="Pomelo.EntityFrameworkCore.MySql" Version="8.*" />
<!-- Nota: O provider Pomelo.EntityFrameworkCore.MySql é o recomendado para MariaDB -->
<PackageReference Include="BCrypt.Net-Next" Version="4.*" />
<PackageReference Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="8.*" />

<!-- Auth.API.csproj -->
<PackageReference Include="Swashbuckle.AspNetCore" Version="6.*" />
```

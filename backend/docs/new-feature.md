# Criando um Novo Recurso — Backend

Ao adicionar qualquer novo recurso ao projeto, siga **sempre** esta sequência.
Não pule etapas nem inverta a ordem.

## Sequência — Um recurso por vez

### 1 — Domain

- Crie a entidade em `Auth.Domain/Entities/{Feature}.cs`
  - Construtor `private` para EF Core
  - Construtor público para criação via domínio
  - Sem setters públicos — mutações via métodos
  - `DateTime.UtcNow` sempre

### 2 — Interface do Repositório

- Crie `I{Feature}Repository.cs` em `Auth.Application/Common/Interfaces/`

### 3 — Command (escrita)

- Crie pasta `Auth.Application/Features/{Feature}/Commands/{Action}{Feature}/`
- `{Action}{Feature}Command.cs` — `sealed record` implementando `IRequest<ErrorOr<Guid>>`
  - Se o endpoint exige usuário autenticado, implemente também `IAuthorizedRequest` (ver [`behaviors.md`](behaviors.md))
- `{Action}{Feature}CommandHandler.cs` — `sealed class`, primary constructor, nunca `throw` para erros de negócio, chame `IAuditService.LogAsync` após `SaveChangesAsync`
- `{Action}{Feature}CommandValidator.cs` — regras com FluentValidation

### 4 — Query (leitura)

- Crie pasta `Auth.Application/Features/{Feature}/Queries/Get{Feature}ById/`
- `Get{Feature}ByIdQuery.cs` — `sealed record` implementando `IRequest<ErrorOr<{Feature}Dto>>`
  - Se o endpoint exige usuário autenticado, implemente também `IAuthorizedRequest` (ver [`behaviors.md`](behaviors.md))
- `Get{Feature}ByIdQueryHandler.cs` — usar `.AsNoTracking()`, projetar para DTO
- `{Feature}Dto.cs` — DTO exclusivo desta query, nunca expor a entidade

### 5 — Repositório

- Implemente `{Feature}Repository.cs` em `Auth.Infrastructure/Repositories/`
- Registre em `Auth.Infrastructure/DependencyInjection.cs`:
  ```csharp
  services.AddScoped<I{Feature}Repository, {Feature}Repository>();
  ```

### 6 — Configuração EF Core

- Crie `{Feature}Configuration.cs` em `Auth.Infrastructure/Data/Configurations/`
  implementando `IEntityTypeConfiguration<{Feature}>`
- O `AppDbContext` descobre automaticamente via `ApplyConfigurationsFromAssembly`

### 7 — Migration

```bash
dotnet ef migrations add Add{Feature} \
  --project Auth.Infrastructure \
  --startup-project Auth.API
dotnet ef database update \
  --project Auth.Infrastructure \
  --startup-project Auth.API
```

### 8 — Controller

- Crie `{Feature}sController.cs` em `Auth.API/Controllers/`
  - Actions com no máximo 5–10 linhas
  - Delegar 100% para `IMediator`
  - Converter resultado via `.ToActionResult(this, Ok)`
- Aplique `[Authorize(Policy = AppPolicies.XXX)]` conforme necessidade (consulte [`auth.md`](auth.md))

### 9 — Testes

- Crie `Auth.Tests/Unit/Features/{Feature}/{Action}{Feature}CommandHandlerTests.cs`
- Crie `Auth.Tests/Unit/Features/{Feature}/Get{Feature}ByIdQueryHandlerTests.cs`
- Execute: `dotnet test --filter "FullyQualifiedName~{Feature}"`

---

## Checklist Rápido

- [ ] Entidade criada com construtor privado e sem setters públicos
- [ ] Interface de repositório em `Application/Common/Interfaces/`
- [ ] Command + Handler + Validator criados
- [ ] Query + Handler + DTO criados
- [ ] Handler retorna `ErrorOr<T>` — nenhum `throw` para erros de negócio
- [ ] `SaveChangesAsync` chamado antes de `IAuditService.LogAsync`
- [ ] Repositório implementado e registrado no DI
- [ ] Configuração EF Core criada em `Data/Configurations/`
- [ ] Migration criada e aplicada
- [ ] Controller criado com `[Authorize(Policy = ...)]` apropriado
- [ ] Entidade nunca exposta na response — sempre DTO
- [ ] `IAuthorizedRequest` implementado nos Commands/Queries que exigem usuário autenticado
- [ ] `.AsNoTracking()` nas queries de leitura
- [ ] Testes unitários para Handler de Command e Query

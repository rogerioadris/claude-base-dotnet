# CLAUDE.md — Backend

Orientações específicas para o backend. Consulte o `CLAUDE.md` raiz para idioma e stack geral.

## Documentação Detalhada

- **Arquitetura e estrutura de pastas**: [`docs/architecture.md`](docs/architecture.md)
- **Convenções e pacotes NuGet**: [`docs/conventions.md`](docs/conventions.md)
- **Templates de código**: [`docs/templates.md`](docs/templates.md)
- **Infraestrutura e configurações**: [`docs/infra.md`](docs/infra.md)
- **Criando um novo recurso**: [`docs/new-feature.md`](docs/new-feature.md)
- **Planejamento de desenvolvimento**: [`docs/planejamento.md`](docs/planejamento.md)
- **Implementação da Autenticação (Endpoints e Policies)**: [`docs/auth.md`](docs/auth.md)
- **MediatR Behaviors e validação de claims**: [`docs/behaviors.md`](docs/behaviors.md)
- **Modelo de segurança (visão geral)**: [`../docs/auth.md`](../docs/auth.md)
- **Domínio do sistema**: [`../docs/domain.md`](../docs/domain.md)

## Comandos Comuns

```bash
# Restaurar pacotes NuGet
dotnet restore

# Compilar o projeto
dotnet build

# Executar a aplicação
dotnet run --project Auth.API

# Modo watch (reinicia automaticamente ao salvar)
dotnet watch run --project Auth.API

# Executar todos os testes
dotnet test

# Criar migration
dotnet ef migrations add <NomeDaMigration> --project Auth.Infrastructure --startup-project Auth.API

# Aplicar migrations
dotnet ef database update --project Auth.Infrastructure --startup-project Auth.API

# Reverter última migration
dotnet ef migrations remove --project Auth.Infrastructure --startup-project Auth.API
```

## Resumo das Convenções

- Clean Architecture: `Domain` → `Application` → `Infrastructure` → `API`
- CQRS via MediatR: toda operação passa por `Command` ou `Query` (`IRequest<ErrorOr<T>>`)
- **ErrorOr**: handlers retornam `ErrorOr<T>` — nunca use `throw` para erros de negócio
- Controllers delegam 100% para `IMediator` e convertem resultado via `.ToActionResult(this, Ok)`
- **Program.cs** deve conter apenas chamadas de alto nível — toda a lógica em extensões em `Auth.API/Extensions/`
- Entidades: sem setters públicos; toda mutação via métodos; construtor privado para EF Core
- `DateTime.UtcNow` sempre — nunca `DateTime.Now`
- Query Handlers: `.AsNoTracking()` + projeção `.Select()` para DTO
- Nunca exponha entidades de domínio — mapeie para DTO
- **Sempre fazer commit git ao final de cada conjunto de alterações** (mensagem em pt-br)

> Detalhes completos em [`docs/conventions.md`](docs/conventions.md)

## Fluxo de Autenticação

> **Importante:** o projeto **não usa ASP.NET Core Identity**. Autenticação e hashing são implementados manualmente via `IPasswordHasher` (BCrypt) e `IJwtService` — entidades de domínio próprias (`User`, `Role`, `RefreshToken`).

1. `POST /api/auth/login` → retorna `accessToken` (JWT, 60 min) + `refreshToken` (7 dias)
2. `POST /api/auth/refresh` → troca refresh token por novo par de tokens (rotação)
3. Endpoints protegidos: `Authorization: Bearer <token>`
4. Roles: `Admin`, `Staff`, `Representative`, `Customer` — via `[Authorize(Policy = "...")]`

> Configuração completa, policies e templates em [`docs/auth.md`](docs/auth.md)

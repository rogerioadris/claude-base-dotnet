# Configurações e Infraestrutura — Backend

## appsettings.Development.json

> **Não commite este arquivo.** Use `appsettings.Development.example.json` com valores fictícios para referência.

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=3306;Database=auth_db;User=root;Password=senha123;"
  },
  "JwtSettings": {
    "SecretKey": "SUA_CHAVE_SECRETA_AQUI_MINIMO_32_CARACTERES_OBRIGATORIO",
    "Issuer": "AuthSystem",
    "Audience": "AuthSystemClientes",
    "ExpirationMinutes": 60
  },
  "RefreshTokenSettings": {
    "ExpirationDays": 7,
    "RotateOnUse": true
  },
  "SeedSettings": {
    "AdminEmail": "admin@sistema.com",
    "AdminPassword": "Admin@123456",
    "AdminName": "Administrador"
  }
}
```

> ⚠️ Troque `AdminPassword` imediatamente após o primeiro acesso em qualquer ambiente não-local.

## Migrations (Entity Framework Core)

```bash
# Criar migration
dotnet ef migrations add <NomeDaMigration> \
  --project Auth.Infrastructure \
  --startup-project Auth.API

# Aplicar migrations
dotnet ef database update \
  --project Auth.Infrastructure \
  --startup-project Auth.API

# Reverter última migration
dotnet ef migrations remove \
  --project Auth.Infrastructure \
  --startup-project Auth.API

# Listar migrations e seus status
dotnet ef migrations list \
  --project Auth.Infrastructure \
  --startup-project Auth.API
```

> A migration `InitialMigration` cria todas as tabelas e o seed inicial (roles, permissões e usuário admin). Não altere os IDs fixos do seed após aplicar em produção.

## Inicialização do Banco

O método `InitializeDatabaseAsync()` em `WebApplicationExtensions.cs` aplica automaticamente todas as migrations pendentes ao iniciar a aplicação:

```csharp
public static async Task InitializeDatabaseAsync(this WebApplication app)
{
    using var scope = app.Services.CreateScope();
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    await db.Database.MigrateAsync(); // aplica migrations + executa seed
}
```

## .gitignore (.NET)

```gitignore
bin/
obj/
*.user
*.suo
.vs/
*.db
appsettings.Production.json
appsettings.Development.json
```

> Mantenha sempre `appsettings.Development.example.json` e `appsettings.Production.example.json` com valores fictícios para que novos desenvolvedores saibam o que configurar.

## Soft-Delete e QueryFilter

A entidade `User` possui `HasQueryFilter(u => !u.IsDeleted)` configurado no EF Core. Isso significa que todas as queries automáticas excluem usuários deletados — sem necessidade de filtrar manualmente.

Quando precisar consultar usuários deletados (ex: auditoria), use `.IgnoreQueryFilters()`:

```csharp
var deletedUser = await context.Users
    .IgnoreQueryFilters()
    .FirstOrDefaultAsync(u => u.Id == id);
```

# Autenticação e Autorização — Modelo de Segurança

Todo acesso ao sistema exige autenticação. Usuários não autenticados recebem `401 Unauthorized`.

---

## Papéis do Sistema

| Role           | Pt-BR          | Code Name        | Permissões no sistema                                                        |
|----------------|----------------|------------------|------------------------------------------------------------------------------|
| Administrador  | Administrador  | `Admin`          | Acesso total: usuários, roles, permissões, auditoria                         |
| Funcionário    | Funcionário    | `Staff`          | Acesso operacional. Sem gestão de usuários nem configurações do sistema       |
| Representante  | Representante  | `Representative` | Visualiza dados dos clientes vinculados. Sem acesso a importações             |
| Cliente        | Cliente        | `Customer`       | Visualiza apenas seus próprios dados                                          |

---

## Hierarquia de Papéis

```
Admin → Staff → Representative → Customer
```

Cada nível inclui todas as permissões do nível abaixo. A hierarquia é implementada via **Policies compostas** no ASP.NET Core Authorization — não via herança nativa de roles do Identity (que não existe, pois o projeto não usa Identity).

---

## Mapeamento de Policies

| Policy               | Roles autorizadas                         | Uso típico                                 |
|----------------------|-------------------------------------------|--------------------------------------------|
| `"AdminOnly"`        | `Admin`                                   | Gestão de usuários, roles, permissões      |
| `"CanImport"`        | `Admin`, `Staff`                          | Operações de importação                    |
| `"CanReconcile"`     | `Admin`, `Staff`, `Representative`        | Operações de leitura e operação            |
| `"CanView"`          | Qualquer usuário autenticado              | Endpoints de leitura básica                |

> As policies são definidas em `AddAuthorization(...)` no `Program.cs` via extensão `WebApplicationBuilderExtensions`. Veja templates em [`../backend/docs/auth.md`](../backend/docs/auth.md).

---

## Permissões Granulares

Além dos roles, o sistema suporta permissões diretas por usuário (tabela `UserPermissions`), permitindo acesso extra sem alterar o role.

| Permissão            | Resource      | Action   | Descrição                      |
|----------------------|---------------|----------|--------------------------------|
| `users.create`       | `users`       | `create` | Criar usuários                 |
| `users.read`         | `users`       | `read`   | Listar/consultar usuários      |
| `users.update`       | `users`       | `update` | Atualizar usuários             |
| `users.delete`       | `users`       | `delete` | Excluir usuários               |
| `roles.manage`       | `roles`       | `manage` | Gerenciar roles                |
| `permissions.manage` | `permissions` | `manage` | Gerenciar permissões           |
| `audit.read`         | `audit`       | `read`   | Visualizar logs de auditoria   |

---

## Fluxo de Autenticação

```
1. POST /api/auth/login
   → credenciais validadas → retorna { accessToken, refreshToken, expiresIn }

2. Cliente armazena tokens
   → chave "access_token" e "refresh_token"

3. Cada requisição inclui: Authorization: Bearer {accessToken}

4. Token expirado (resposta 401):
   → Cliente tenta POST /api/auth/refresh com refreshToken
   → Sucesso: novo accessToken armazenado, requisição original repetida
   → Falha: logout forçado, redirect para /login

5. POST /api/auth/logout
   → refreshToken invalidado no servidor (soft-revoke)
   → Estado do cliente limpo, redirect para /login
```

---

## Usuário Inicial (Seed)

A migration inicial cria um usuário administrador para o primeiro acesso, com credenciais lidas da seção `SeedSettings` do `appsettings.json`:

| Campo  | Valor padrão        | Configuração              |
|--------|---------------------|---------------------------|
| E-mail | `admin@sistema.com` | `SeedSettings:AdminEmail` |
| Senha  | `Admin@123456`      | `SeedSettings:AdminPassword` |
| Nome   | `Administrador`     | `SeedSettings:AdminName`  |
| Role   | `Admin`             | fixo no seed              |

> ⚠️ Troque `SeedSettings:AdminPassword` no `appsettings.Development.json` antes de iniciar e altere a senha após o primeiro acesso em qualquer ambiente não-local. Veja o template em [`../backend/docs/infra.md`](../backend/docs/infra.md).

---

## Decisões de Design

| Decisão | Escolha | Justificativa |
|---|---|---|
| Framework de identidade | Sem Identity | Maior controle sobre entidades; sem overhead do IdentityUser/IdentityRole |
| Armazenamento de token | A cargo do cliente | Flexibilidade para SPA, mobile ou API-to-API |
| Refresh de token | On-demand (na falha 401) + rotação | Evita complexidade de background rotation; mais seguro com revogação imediata |
| Roles dinâmicas | Não (nesta versão) | Escopo controlado; cada usuário tem um ou mais roles fixos |
| Claims no JWT | `sub`, `email`, `role`, `name` | Mínimo necessário para autorização e exibição no frontend |
| Herança de roles | Via Policies compostas | Policies são explícitas e testáveis |
| Soft-delete de usuário | Sim (`DeletedAt`) | Preserva histórico de auditoria; tokens são revogados automaticamente |

---

## Melhorias Futuras (fora do escopo atual)

- RBAC dinâmico: permissões por recurso específico
- Revogação de tokens em tempo real via Redis
- Autenticação multifator (MFA / 2FA)
- OAuth2 / OIDC com provedores externos
- Vinculação de usuário a entidades de negócio (ex: Representative → Customer)

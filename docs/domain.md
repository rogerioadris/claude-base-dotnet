# Domínio: Sistema de Autenticação

## Contexto

Sistema base de autenticação e autorização para uso como fundação em novos projetos. Não possui regras de negócio específicas — seu domínio é o gerenciamento de identidade, acesso e rastreabilidade.

---

## Entidades Principais

### User (Usuário)

O usuário representa qualquer pessoa com acesso ao sistema. Pode ter um ou mais roles e permissões diretas.

| Campo          | Obrigatório | Descrição                                       |
|----------------|-------------|-------------------------------------------------|
| `Id`           | Sim         | Guid único gerado automaticamente               |
| `Name`         | Sim         | Nome completo (máx. 150 chars)                  |
| `Email`        | Sim         | E-mail único, normalizado para minúsculas        |
| `PasswordHash` | Sim         | Hash BCrypt da senha — nunca armazenar em claro |
| `IsActive`     | Sim         | Controla se o usuário pode fazer login           |
| `CreatedAt`    | Sim         | Data de criação (UTC)                            |
| `UpdatedAt`    | Não         | Data da última alteração (UTC)                   |
| `DeletedAt`    | Não         | Soft-delete — preenchido ao excluir              |

**Regras:**
- E-mail deve ser único entre usuários não excluídos
- Usuário com `IsActive = false` não pode realizar login
- Usuário com `DeletedAt` preenchido é considerado excluído (soft-delete)
- Toda mutação de estado ocorre via métodos de domínio (`UpdateName`, `Delete`, `Activate`, etc.)

---

### Role (Papel)

Define o nível de acesso de um usuário. Roles são pré-definidos pelo sistema.

| Role           | Code Name        | Nível |
|----------------|------------------|-------|
| Administrador  | `Admin`          | 1     |
| Funcionário    | `Staff`          | 2     |
| Representante  | `Representative` | 3     |
| Cliente        | `Customer`       | 4     |

**Regras:**
- Um usuário pode ter múltiplos roles (tabela `UserRoles`)
- Roles podem ter permissões granulares associadas (tabela `RolePermissions`)

---

### Permission (Permissão)

Permissão granular que define acesso a um recurso + ação específica.

| Campo         | Descrição                                    | Exemplo          |
|---------------|----------------------------------------------|------------------|
| `Name`        | Identificador único legível                  | `users.create`   |
| `Resource`    | Recurso protegido                            | `users`          |
| `Action`      | Ação permitida                               | `create`         |
| `Description` | Descrição legível para exibição na UI        | `Criar usuários` |

**Regras:**
- Permissões podem ser atribuídas a roles (via `RolePermissions`) ou diretamente a usuários (via `UserPermissions`)
- Permissões diretas no usuário complementam as do role — não substituem

---

### RefreshToken

Token de renovação do JWT, armazenado no servidor para validação e revogação.

| Campo       | Descrição                                        |
|-------------|--------------------------------------------------|
| `Token`     | String aleatória gerada via `RandomNumberGenerator` |
| `ExpiresAt` | Validade de 7 dias por padrão                    |
| `RevokedAt` | Preenchido ao revogar (logout ou rotação)        |
| `IsActive`  | `true` apenas se não revogado e não expirado     |

**Regras:**
- Na rotação (refresh), o token atual é revogado e um novo é emitido
- No logout, todos os tokens ativos do usuário são revogados
- Tokens expirados ou revogados retornam `401`

---

### AuditLog (Log de Auditoria)

Registro imutável de todas as operações relevantes. Nunca é atualizado ou excluído.

| Campo       | Descrição                                              |
|-------------|--------------------------------------------------------|
| `Action`    | Ação realizada: `CREATE`, `UPDATE`, `DELETE`, `LOGIN`, `LOGOUT`, `ASSIGN_PERMISSION`, etc. |
| `TableName` | Entidade afetada: `Users`, `UserRoles`, `UserPermissions`, etc. |
| `EntityId`  | ID da entidade afetada                                 |
| `UserId`    | ID do usuário que realizou a ação (null = sistema)     |
| `UserName`  | Snapshot do nome do usuário no momento da ação         |
| `OldValues` | JSON com os valores anteriores (UPDATE/DELETE)         |
| `NewValues` | JSON com os valores novos (CREATE/UPDATE)              |
| `IpAddress` | IP do cliente originador (quando disponível)           |
| `OccurredAt`| Timestamp UTC da ocorrência                            |

**Regras:**
- Todo CREATE, UPDATE e DELETE em entidades de usuário gera um log
- Login e logout geram logs com `Action = "LOGIN"` / `"LOGOUT"`
- Atribuição e revogação de permissões geram logs próprios
- Logs de auditoria são escritos via `IAuditService` — nunca diretamente pelo repositório

---

## Tabelas do Banco de Dados

| Tabela            | Descrição                                              |
|-------------------|--------------------------------------------------------|
| `Users`           | Usuários do sistema (com soft-delete)                  |
| `Roles`           | Papéis disponíveis                                     |
| `Permissions`     | Permissões granulares (resource + action)              |
| `UserRoles`       | N:N Usuário ↔ Role                                     |
| `RolePermissions` | N:N Role ↔ Permission                                  |
| `UserPermissions` | N:N Usuário ↔ Permission (permissões extras diretas)   |
| `UserClaims`      | Claims adicionais por usuário (incluídas no JWT)       |
| `RefreshTokens`   | Tokens de renovação JWT                                |
| `AuditLogs`       | Auditoria imutável de todas as operações               |

---

## Seed Inicial

A migration `InitialMigration` popula automaticamente:

1. **4 roles** padrão: `Admin`, `Staff`, `Representative`, `Customer`
2. **7 permissões** base: `users.*`, `roles.manage`, `permissions.manage`, `audit.read`
3. **Role Admin** com todas as permissões associadas via `RolePermissions`
4. **1 usuário administrador** (`admin@sistema.com`) com role `Admin`
5. **1 log de auditoria** registrando a criação do seed

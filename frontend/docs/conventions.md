# Convenções Obrigatórias — Frontend Angular

## Regras de Componentes

- **Standalone components** — NgModules são proibidos.
- `ChangeDetectionStrategy.OnPush` em **todos** os componentes, sem exceção.
- Injeção via `inject()` — nunca via construtor com `@Inject`.
- Inputs via `input()` signal, outputs via `output()` — não usar `@Input()` / `@Output()`.
- **Signals** para estado local e compartilhado; RxJS apenas para streams HTTP e WebSockets.
- **Lazy loading** em todos os feature modules via `loadChildren` / `loadComponent`.
- Chamadas HTTP apenas em **services**, nunca em componentes.
- Variáveis de ambiente sempre via `environment.ts`, nunca hardcoded.

## Regras de Template

- Usar `@if`, `@for`, `@switch` — nunca `*ngIf`, `*ngFor`.
- `track` obrigatório no `@for`.
- Nunca usar `any` — preferir `unknown` quando o tipo não é conhecido.
- `strict: true` no `tsconfig.json`.

## Prefixo de Seletor

- Prefixo `app-` em todos os seletores (configurar em `angular.json`).
- Exemplo: `app-user-list`, `app-login-form`.

## Commits

- Padrão **Conventional Commits** em português: `feat(users): adiciona filtro por status`.

## Cobertura de Testes

- Mínimo de **80%** de cobertura para serviços.

---

## Nomenclatura de Arquivos

| Tipo        | Padrão                      | Exemplo                          |
|-------------|-----------------------------|----------------------------------|
| Componente  | `kebab-case.component.ts`   | `user-list.component.ts`         |
| Serviço     | `kebab-case.service.ts`     | `auth.service.ts`                |
| Guard       | `kebab-case.guard.ts`       | `auth.guard.ts`                  |
| Interceptor | `kebab-case.interceptor.ts` | `auth.interceptor.ts`            |
| Model       | `kebab-case.model.ts`       | `user.model.ts`                  |
| Rotas       | `kebab-case.routes.ts`      | `users.routes.ts`                |
| Store       | `kebab-case.store.ts`       | `auth.store.ts`                  |
| Spec        | `kebab-case.spec.ts`        | `auth.service.spec.ts`           |

---

## Models

```typescript
// Interfaces sem prefixo "I" — nunca IUser
export interface User {
  id: string;
  name: string;
  email: string;
  role: AppRole;
  isActive: boolean;
  createdAt: string;
}

export interface UserPaginated {
  data: User[];
  total: number;
  page: number;
  lastPage: number;
}

export interface CreateUserDto {
  name: string;
  email: string;
  role: AppRole;
}

// Enums com valores SCREAMING_SNAKE_CASE
export enum AppRole {
  ADMIN          = 'Admin',
  STAFF          = 'Staff',
  REPRESENTATIVE = 'Representative',
  CUSTOMER       = 'Customer',
}
```

---

## Configuração de Infraestrutura

### environment.ts

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:5000/api'
};
```

### app.config.ts

```typescript
export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(appRoutes, withViewTransitions()),
    provideHttpClient(
      withInterceptors([authInterceptor, errorInterceptor])
    ),
  ],
};
```

### auth.interceptor.ts

```typescript
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).getToken();
  if (token) req = req.clone({ setHeaders: { Authorization: `Bearer ${token}` } });
  return next(req);
};
```

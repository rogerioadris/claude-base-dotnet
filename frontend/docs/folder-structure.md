# Estrutura de Pastas — Frontend Angular

```
src/
├── app/
│   ├── core/                        # Singleton: guards, interceptors, serviços globais
│   │   ├── guards/
│   │   │   ├── auth.guard.ts
│   │   │   └── role.guard.ts
│   │   ├── interceptors/
│   │   │   ├── auth.interceptor.ts
│   │   │   └── error.interceptor.ts
│   │   ├── services/
│   │   │   ├── auth.service.ts
│   │   │   └── notification.service.ts
│   │   ├── models/
│   │   │   └── auth.model.ts
│   │   └── core.providers.ts
│   │
│   ├── shared/                      # Componentes "burros", pipes, diretivas
│   │   ├── components/
│   │   │   ├── page-header/
│   │   │   ├── data-table/
│   │   │   ├── confirmation-modal/
│   │   │   ├── status-badge/
│   │   │   └── empty-state/
│   │   ├── directives/
│   │   ├── pipes/
│   │   └── utils/
│   │
│   ├── layout/                      # Shell da aplicação
│   │   ├── main-layout/
│   │   ├── sidebar/
│   │   ├── navbar/
│   │   └── footer/
│   │
│   ├── features/                    # Lazy-loaded por padrão
│   │   ├── auth/
│   │   │   ├── login/
│   │   │   │   └── login.component.ts
│   │   │   └── unauthorized/
│   │   │       └── unauthorized.component.ts
│   │   ├── dashboard/
│   │   │   ├── dashboard.component.ts
│   │   │   └── dashboard.routes.ts
│   │   ├── users/
│   │   │   ├── components/
│   │   │   │   ├── user-list/
│   │   │   │   └── user-form/
│   │   │   ├── services/
│   │   │   │   └── user.service.ts
│   │   │   ├── models/
│   │   │   │   └── user.model.ts
│   │   │   ├── users.routes.ts
│   │   │   └── users.component.ts
│   │
│   ├── app.component.ts
│   ├── app.config.ts
│   └── app.routes.ts
│
├── assets/
│   ├── icons/
│   ├── images/
│   └── fonts/
│
├── environments/
│   ├── environment.ts
│   └── environment.production.ts
│
└── styles/
    ├── _variables.scss
    ├── _mixins.scss
    ├── _typography.scss
    └── styles.scss
```

---

## Regras da Estrutura

- **`core/`** — importado apenas uma vez em `app.config.ts`. Nunca importar em features.
- **`shared/`** — sem lógica de negócio. Apenas componentes "burros" e utilitários.
- **`features/`** — cada feature é lazy-loaded. Nunca importar diretamente em `appRoutes`.
- Cada componente vive em **sua própria pasta** com `.ts`, `.html`, `.scss`, `.spec.ts`.
- Stores ficam dentro da feature que os utiliza (se compartilhado entre rotas da mesma feature) ou em `core/` (se global).

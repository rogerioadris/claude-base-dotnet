# Gerenciamento de Estado e Roteamento

## Signals vs RxJS

| Cenário                                   | Usar        |
|-------------------------------------------|-------------|
| Estado de UI (loading, filtros, seleção)  | **Signals** |
| Estado compartilhado entre componentes    | **Signals** (via service) |
| Chamadas HTTP, streams de dados           | **RxJS**    |
| WebSockets, eventos em tempo real         | **RxJS**    |
| Combinação de múltiplos observables       | **RxJS**    |

---

## Store com Signals

```typescript
@Injectable({ providedIn: 'root' })
export class UserStore {
  private readonly _users     = signal<User[]>([]);
  private readonly _isLoading  = signal(false);
  private readonly _filtro     = signal('');

  // Expor como readonly para fora
  readonly users     = this._users.asReadonly();
  readonly isLoading = this._isLoading.asReadonly();

  readonly usersFiltrados = computed(() => {
    const filtro = this._filtro().toLowerCase();
    return this._users().filter(u =>
      u.name.toLowerCase().includes(filtro) ||
      u.email.toLowerCase().includes(filtro)
    );
  });

  readonly totalInativos = computed(() =>
    this._users().filter(u => !u.isActive).length
  );

  setUsers(u: User[]): void     { this._users.set(u); }
  setLoading(v: boolean): void  { this._isLoading.set(v); }
  setFiltro(v: string): void    { this._filtro.set(v); }

  adicionarUser(u: User): void {
    this._users.update(lista => [...lista, u]);
  }
}
```

---

## app.routes.ts

```typescript
export const appRoutes: Routes = [
  {
    path: '',
    component: MainLayoutComponent,
    canActivate: [authGuard],
    children: [
      { path: '', redirectTo: 'dashboard', pathMatch: 'full' },
      {
        path: 'dashboard',
        loadChildren: () =>
          import('./features/dashboard/dashboard.routes').then(m => m.dashboardRoutes),
        title: 'Dashboard',
      },
      {
        path: 'usuarios',
        loadChildren: () =>
          import('./features/users/users.routes').then(m => m.usersRoutes),
        title: 'Usuários',
      },
    ],
  },
  {
    path: 'login',
    loadComponent: () =>
      import('./features/auth/login/login.component').then(m => m.LoginComponent),
    title: 'Login',
  },
  {
    path: 'unauthorized',
    loadComponent: () =>
      import('./features/auth/unauthorized/unauthorized.component').then(m => m.UnauthorizedComponent),
    title: 'Acesso Negado',
  },
  { path: '**', redirectTo: 'dashboard' },
];
```

## {feature}.routes.ts

```typescript
export const usersRoutes: Routes = [
  {
    path: '',
    loadComponent: () =>
      import('./users.component').then(m => m.UsersComponent),
    children: [
      {
        path: '',
        loadComponent: () =>
          import('./components/user-list/user-list.component')
            .then(m => m.UserListComponent),
        title: 'Lista de Usuários',
      },
      {
        path: 'novo',
        loadComponent: () =>
          import('./components/user-form/user-form.component')
            .then(m => m.UserFormComponent),
        title: 'Novo Usuário',
      },
      {
        path: ':id/detalhe',
        loadComponent: () =>
          import('./components/user-detail/user-detail.component')
            .then(m => m.UserDetailComponent),
        title: 'Detalhe do Usuário',
      },
    ],
  },
];
```

---

## Regras de Roteamento

- Todas as features são lazy-loaded — nunca importar componente diretamente em `appRoutes`.
- Usar `withViewTransitions()` no `provideRouter`.
- Toda rota protegida usa `canActivate: [authGuard]` no nível do layout.
- Definir `title` em todas as rotas.

### Proteção por Role

Rotas que exigem role específica combinam `authGuard` + `roleGuard` com `data`:

```typescript
{
  path: 'usuarios',
  data: { requiredRole: 'Admin' as AppRole },
  canActivate: [authGuard, roleGuard],
  loadChildren: () =>
    import('./features/usuarios/usuarios.routes').then(m => m.usuariosRoutes),
  title: 'Usuários',
}
```

O `roleGuard` lê `route.data['requiredRole']` e aplica a hierarquia (`Admin → Staff → Representative → Customer`). Acesso insuficiente redireciona para `/unauthorized`.

Consulte [`auth.md`](auth.md) para a implementação completa de `authGuard`, `roleGuard` e `AuthService`.

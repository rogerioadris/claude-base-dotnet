# Autenticação e Autorização — Frontend

Veja o modelo de segurança completo (papéis, hierarquia, fluxo) em [`docs/auth.md`](../../docs/auth.md).

---

## Arquivos Envolvidos

| Arquivo | Responsabilidade |
|---|---|
| `core/guards/auth.guard.ts` | Bloqueia rota se usuário não estiver autenticado |
| `core/guards/role.guard.ts` | Bloqueia rota se role do usuário for insuficiente |
| `core/interceptors/auth.interceptor.ts` | Injeta Bearer token em todas as requisições HTTP |
| `core/services/auth.service.ts` | Estado global de autenticação e operações de login/logout |
| `features/auth/login/login.component.ts` | Tela de login (formulário + redirect) |
| `features/auth/unauthorized/unauthorized.component.ts` | Tela de acesso negado (403) |
| `core/models/auth.model.ts` | Tipos e utilitários de autenticação |

---

## Modelos de Tipos

```typescript
// core/models/auth.model.ts

export type AppRole = 'Admin' | 'Staff' | 'Representative' | 'Customer';

export interface AuthUser {
  id: string;
  email: string;
  displayName: string;
  role: AppRole;
}

export interface LoginCredentials {
  email: string;
  password: string;
}

export interface AuthTokens {
  accessToken: string;
  refreshToken: string;
  expiresIn: number;
}

// Hierarquia: maior número = maior privilégio
const ROLE_HIERARCHY: Record<AppRole, number> = {
  Admin:          4,
  Staff:          3,
  Representative: 2,
  Customer:       1,
};

export function hasMinimumRole(userRole: AppRole, required: AppRole): boolean {
  return ROLE_HIERARCHY[userRole] >= ROLE_HIERARCHY[required];
}
```

---

## AuthService

```typescript
// core/services/auth.service.ts
@Injectable({ providedIn: 'root' })
export class AuthService {
  private readonly http = inject(HttpClient);
  private readonly router = inject(Router);

  private readonly _currentUser = signal<AuthUser | null>(this.loadUser());

  readonly isAuthenticated = computed(() => this._currentUser() !== null);
  readonly currentUser     = this._currentUser.asReadonly();
  readonly currentRole     = computed(() => this._currentUser()?.role ?? null);

  login(credentials: LoginCredentials): Observable<void> {
    return this.http.post<AuthTokens>('/api/auth/login', credentials).pipe(
      tap(tokens => {
        localStorage.setItem('access_token',  tokens.accessToken);
        localStorage.setItem('refresh_token', tokens.refreshToken);
        this._currentUser.set(this.parseUser(tokens.accessToken));
      }),
      map(() => void 0)
    );
  }

  logout(): void {
    this.http.post('/api/auth/logout', {}).subscribe();
    localStorage.removeItem('access_token');
    localStorage.removeItem('refresh_token');
    this._currentUser.set(null);
    this.router.navigate(['/login']);
  }

  refreshAccessToken(): Observable<void> {
    const refreshToken = localStorage.getItem('refresh_token');
    return this.http.post<AuthTokens>('/api/auth/refresh', { refreshToken }).pipe(
      tap(tokens => {
        localStorage.setItem('access_token',  tokens.accessToken);
        localStorage.setItem('refresh_token', tokens.refreshToken);
        this._currentUser.set(this.parseUser(tokens.accessToken));
      }),
      map(() => void 0)
    );
  }

  getAccessToken(): string | null {
    return localStorage.getItem('access_token');
  }

  hasRole(role: AppRole): boolean {
    const current = this.currentRole();
    return current !== null && current === role;
  }

  hasMinimumRole(required: AppRole): boolean {
    const current = this.currentRole();
    return current !== null && hasMinimumRole(current, required);
  }

  private loadUser(): AuthUser | null {
    const token = localStorage.getItem('access_token');
    return token ? this.parseUser(token) : null;
  }

  private parseUser(token: string): AuthUser {
    const payload = JSON.parse(atob(token.split('.')[1]));
    return {
      id:          payload.sub,
      email:       payload.email,
      displayName: payload.name,
      role:        payload.role as AppRole,
    };
  }
}
```

---

## auth.guard.ts

```typescript
// core/guards/auth.guard.ts
export const authGuard: CanActivateFn = (route, state) => {
  const auth   = inject(AuthService);
  const router = inject(Router);

  if (auth.isAuthenticated()) return true;

  return router.createUrlTree(['/login'], {
    queryParams: { returnUrl: state.url },
  });
};
```

---

## role.guard.ts

```typescript
// core/guards/role.guard.ts
export const roleGuard: CanActivateFn = (route) => {
  const auth     = inject(AuthService);
  const router   = inject(Router);
  const required = route.data['requiredRole'] as AppRole;

  if (auth.hasMinimumRole(required)) return true;

  return router.createUrlTree(['/unauthorized']);
};
```

Uso em rotas:

```typescript
{
  path: 'usuarios',
  data: { requiredRole: 'Admin' as AppRole },
  canActivate: [authGuard, roleGuard],
  loadChildren: () =>
    import('../features/usuarios/usuarios.routes').then(m => m.usuariosRoutes),
  title: 'Usuários',
}
```

---

## auth.interceptor.ts

```typescript
// core/interceptors/auth.interceptor.ts
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth  = inject(AuthService);
  const token = auth.getAccessToken();

  const authReq = token
    ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } })
    : req;

  return next(authReq).pipe(
    catchError(error => {
      // Tenta renovar o token em caso de 401, exceto na própria rota de auth
      if (error.status === 401 && !req.url.includes('/api/auth/')) {
        return auth.refreshAccessToken().pipe(
          switchMap(() => {
            const newToken = auth.getAccessToken();
            const retried  = req.clone({
              setHeaders: { Authorization: `Bearer ${newToken}` },
            });
            return next(retried);
          }),
          catchError(() => {
            auth.logout();
            return throwError(() => error);
          })
        );
      }
      return throwError(() => error);
    })
  );
};
```

---

## Login Component (esqueleto)

```typescript
// features/auth/login/login.component.ts
@Component({
  selector: 'app-login',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [ReactiveFormsModule, RouterLink],
  templateUrl: './login.component.html',
})
export class LoginComponent {
  private readonly auth   = inject(AuthService);
  private readonly router = inject(Router);
  private readonly route  = inject(ActivatedRoute);
  private readonly fb     = inject(FormBuilder);

  readonly form = this.fb.group({
    email:    ['', [Validators.required, Validators.email]],
    password: ['', Validators.required],
  });

  readonly isSubmitting = signal(false);
  readonly errorMessage = signal<string | null>(null);

  submit(): void {
    if (this.form.invalid) return;
    this.isSubmitting.set(true);
    this.errorMessage.set(null);

    this.auth.login(this.form.getRawValue() as LoginCredentials).subscribe({
      next: () => {
        const returnUrl = this.route.snapshot.queryParamMap.get('returnUrl') ?? '/dashboard';
        this.router.navigateByUrl(returnUrl);
      },
      error: () => {
        this.errorMessage.set('E-mail ou senha inválidos.');
        this.isSubmitting.set(false);
      },
    });
  }
}
```

---

## Unauthorized Component

```typescript
// features/auth/unauthorized/unauthorized.component.ts
@Component({
  selector: 'app-unauthorized',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [RouterLink],
  template: `
    <div class="page page-center">
      <div class="container-tight py-4">
        <div class="empty">
          <p class="empty-title">Acesso Negado</p>
          <p class="empty-subtitle text-secondary">
            Você não tem permissão para acessar esta página.
          </p>
          <div class="empty-action">
            <a routerLink="/dashboard" class="btn btn-primary">Voltar ao início</a>
          </div>
        </div>
      </div>
    </div>
  `,
})
export class UnauthorizedComponent {}
```

Esta rota deve ser **pública** (sem `authGuard`).

---

## Navegação Condicional por Role (Sidebar)

```html
<!-- layout/sidebar/sidebar.component.html -->

<!-- Visível para todos os usuários autenticados -->
<li class="nav-item">
  <a class="nav-link" routerLink="/dashboard">Dashboard</a>
</li>

<!-- Staff e acima -->
@if (auth.hasMinimumRole('Staff')) {
  <li class="nav-item">
    <a class="nav-link" routerLink="/operacional">Operacional</a>
  </li>
}

<!-- Representative e acima -->
@if (auth.hasMinimumRole('Representative')) {
  <li class="nav-item">
    <a class="nav-link" routerLink="/relatorios">Relatórios</a>
  </li>
}

<!-- Somente Admin -->
@if (auth.hasMinimumRole('Admin')) {
  <li class="nav-item">
    <a class="nav-link" routerLink="/usuarios">Usuários</a>
  </li>
}
```

---

## Logout

O método `auth.logout()` executa, nesta ordem:

1. `POST /api/auth/logout` — invalida o refreshToken no servidor
2. Remove `access_token` e `refresh_token` do `localStorage`
3. Reseta o signal `_currentUser` para `null`
4. Navega para `/login`

O `POST /api/auth/logout` é feito com `subscribe()` sem aguardar resposta — o logout local ocorre independentemente da confirmação do servidor.

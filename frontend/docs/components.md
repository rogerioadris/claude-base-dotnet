# Padrão de Componentes Angular

## Tecnologias e Versões

| Tecnologia      | Versão   | Observação                        |
|-----------------|----------|-----------------------------------|
| Angular         | 21.x     | Standalone Components obrigatório |
| TypeScript      | 5.7+     | `strict: true` ativado            |
| Node.js         | 22.x LTS | Versão mínima requerida           |
| Tabler.io       | 1.x      | Via npm                           |
| Tabler Icons    | 3.x      | SVG sprite ou font                |
| RxJS            | 8.x      | Bundled com Angular 21            |
| Angular Signals | nativo   | Preferido sobre BehaviorSubject   |

---

## Componente Standalone — Template Base

```typescript
import { Component, signal, computed, inject, input, output, ChangeDetectionStrategy } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RouterLink } from '@angular/router';

@Component({
  selector: 'app-user-list',
  standalone: true,
  imports: [CommonModule, RouterLink],
  templateUrl: './user-list.component.html',
  styleUrl: './user-list.component.scss',
  changeDetection: ChangeDetectionStrategy.OnPush, // SEMPRE OnPush
})
export class UserListComponent {
  // Injeção via inject() — nunca via construtor com @Inject
  private readonly userService = inject(UserService);

  // Inputs via input() signal — não usar @Input()
  readonly titulo = input<string>('Usuários');
  readonly filtroAtivo = input<boolean>(false);

  // Outputs via output() — não usar @Output() EventEmitter
  readonly usuarioSelecionado = output<User>();

  // Estado local com signals
  readonly usuarios = signal<User[]>([]);
  readonly isLoading = signal(false);
  readonly erro = signal<string | null>(null);

  // Computed para derivações
  readonly usuariosFiltrados = computed(() =>
    this.filtroAtivo()
      ? this.usuarios().filter(u => u.isActive)
      : this.usuarios()
  );
  readonly totalRegistros = computed(() => this.usuariosFiltrados().length);
}
```

---

## Template — Control Flow e Tabler

```html
<!-- Usar @if, @for, @switch — NUNCA *ngIf, *ngFor -->
<div class="container-xl">
  <div class="page-header d-print-none">
    <div class="row align-items-center">
      <div class="col">
        <h2 class="page-title">{{ titulo() }}</h2>
        <div class="text-muted mt-1">{{ totalRegistros() }} registros</div>
      </div>
    </div>
  </div>

  @if (isLoading()) {
    <div class="d-flex justify-content-center py-5">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Carregando...</span>
      </div>
    </div>
  }

  @if (erro()) {
    <div class="alert alert-danger" role="alert">{{ erro() }}</div>
  }

  @if (!isLoading() && !erro()) {
    <div class="card">
      <div class="table-responsive">
        <table class="table table-vcenter card-table">
          <thead>
            <tr><th>Nome</th><th>E-mail</th><th>Status</th><th class="w-1"></th></tr>
          </thead>
          <tbody>
            @for (item of usuariosFiltrados(); track item.id) {
              <tr>
                <td>{{ item.name }}</td>
                <td>{{ item.email }}</td>
                <td>
                  <span class="badge" [class]="item.isActive ? 'bg-success-lt' : 'bg-danger-lt'">
                    {{ item.isActive ? 'Ativo' : 'Inativo' }}
                  </span>
                </td>
                <td>
                  <button class="btn btn-sm btn-ghost-secondary"
                          (click)="usuarioSelecionado.emit(item)">Detalhar</button>
                </td>
              </tr>
            } @empty {
              <tr>
                <td colspan="4" class="text-center text-muted py-5">Nenhum registro encontrado.</td>
              </tr>
            }
          </tbody>
        </table>
      </div>
    </div>
  }
</div>
```

---

## Formulários (Reactive Forms)

```typescript
@Component({ standalone: true, imports: [ReactiveFormsModule], ... })
export class UserFormComponent {
  private readonly fb = inject(FormBuilder);
  readonly isSubmitting = signal(false);

  readonly form = this.fb.group({
    name:  ['', Validators.required],
    email: ['', [Validators.required, Validators.email]],
    role:  ['Customer', Validators.required],
  });

  get email() { return this.form.controls.email; }
  get name()  { return this.form.controls.name; }

  onSubmit(): void {
    if (this.form.invalid) { this.form.markAllAsTouched(); return; }
    this.isSubmitting.set(true);
  }
}
```

```html
<form [formGroup]="form" (ngSubmit)="onSubmit()">
  <div class="mb-3">
    <label class="form-label required">E-mail</label>
    <input type="email" class="form-control"
           [class.is-invalid]="email.invalid && email.touched"
           formControlName="email">
    @if (email.invalid && email.touched) {
      <div class="invalid-feedback">
        @if (email.errors?.['required']) { Campo obrigatório. }
        @if (email.errors?.['email'])    { E-mail inválido. }
      </div>
    }
  </div>
  <div class="form-footer">
    <button type="submit" class="btn btn-primary w-100" [disabled]="isSubmitting()">
      @if (isSubmitting()) {
        <span class="spinner-border spinner-border-sm me-2"></span> Salvando...
      } @else { Salvar }
    </button>
  </div>
</form>
```

---

## Serviço com HttpClient

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  private readonly http = inject(HttpClient);
  private readonly baseUrl = `${environment.apiUrl}/users`;

  listar(pagina = 1, itensPorPagina = 20): Observable<UserPaginated> {
    const params = new HttpParams().set('page', pagina).set('limit', itensPorPagina);
    return this.http.get<UserPaginated>(this.baseUrl, { params });
  }

  buscarPorId(id: string): Observable<User> {
    return this.http.get<User>(`${this.baseUrl}/${id}`);
  }

  criar(dto: CreateUserDto): Observable<User> {
    return this.http.post<User>(this.baseUrl, dto);
  }

  atualizar(id: string, dto: Partial<CreateUserDto>): Observable<User> {
    return this.http.put<User>(`${this.baseUrl}/${id}`, dto);
  }
}
```

---

## Smart vs Dumb Components

| Tipo                      | Responsabilidade                                                    |
|---------------------------|---------------------------------------------------------------------|
| **Smart (Container)**     | Orquestra dados, chama serviços, gerencia estado                    |
| **Dumb (Presentational)** | Recebe via `input()`, emite via `output()`, sem injeção de serviços |

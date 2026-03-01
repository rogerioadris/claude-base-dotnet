# Criando um Novo Recurso — Frontend Angular

Ao adicionar qualquer nova feature (ex: `Conciliacao`, `Importacao`), siga **sempre** esta sequência.
Não pule etapas nem inverta a ordem.

## Sequência

1. **Model** — crie `src/app/features/{feature}/models/{feature}.model.ts`
   - Interfaces de domínio (sem prefixo "I")
   - Enums com valores SCREAMING_SNAKE_CASE
   - DTOs de criação/atualização

2. **Service** — crie `src/app/features/{feature}/services/{feature}.service.ts`
   - `@Injectable({ providedIn: 'root' })`
   - Apenas chamadas HTTP via `HttpClient`
   - Tipagem explícita em todos os retornos

3. **Store** (se necessário) — crie `src/app/features/{feature}/{feature}.store.ts`
   - Use quando o estado for compartilhado entre componentes da feature
   - Signals privados com getters readonly públicos

4. **Routes** — crie `src/app/features/{feature}/{feature}.routes.ts`
   - Todas as rotas com `loadComponent`
   - `title` definido em cada rota

5. **Componente Pai** — crie `src/app/features/{feature}/{feature}.component.ts`
   - Apenas `<router-outlet />` ou layout da feature

6. **List Component** — crie `src/app/features/{feature}/components/{feature}-list/`
   - `.component.ts`, `.component.html`, `.component.scss`, `.component.spec.ts`
   - Smart component: injeta service, gerencia estado

7. **Form/Detalhe Component** — crie `src/app/features/{feature}/components/{feature}-form/`
   - `.component.ts`, `.component.html`, `.component.scss`, `.component.spec.ts`
   - Reactive Forms com validação explícita

8. **Registrar rota lazy** — adicione em `src/app/app.routes.ts`
   ```typescript
   {
     path: '{feature}',
     loadChildren: () =>
       import('./features/{feature}/{feature}.routes').then(m => m.{feature}Routes),
     title: '{Feature}',
   }
   ```

---

## Checklist de Nova Feature

- [ ] Model criado com interfaces e enums tipados
- [ ] Service criado com todos os métodos HTTP necessários
- [ ] Store criado (se estado compartilhado entre componentes da feature)
- [ ] Routes com `loadComponent` e `title` em todas as rotas
- [ ] List component criado com `OnPush`, signals, tabela Tabler
- [ ] Form component criado com Reactive Forms e validação visual
- [ ] Rota lazy registrada em `app.routes.ts`
- [ ] Testes unitários do service com cobertura mínima de 80%
- [ ] Se a feature exige role específica: `data: { requiredRole: '...' }` + `roleGuard` na rota
- [ ] Navegação condicional no `SidebarComponent` atualizada (se nova entrada de menu)
- [ ] Acesso negado tratado: rota `/unauthorized` já disponível globalmente

---

## Checklist de Início de Projeto

- [ ] Projeto Angular criado (`ng new {nome} --routing --style=scss`)
- [ ] Tabler.io instalado (`npm install @tabler/core @tabler/icons`)
- [ ] `styles.scss` configurado importando Tabler após `_variables.scss`
- [ ] `_variables.scss` com cores e variáveis do projeto
- [ ] `environment.ts` com `apiUrl` apontando para o backend
- [ ] `app.config.ts` com `provideRouter(appRoutes, withViewTransitions())`
- [ ] Auth interceptor + error interceptor registrados em `app.config.ts`
- [ ] `authGuard` implementado e aplicado no layout principal
- [ ] Layout principal (`main-layout`) com sidebar e navbar criados
- [ ] Prefixo `app-` configurado em `angular.json`
- [ ] `tsconfig.json` com `strict: true`
- [ ] `.gitignore` configurado (node_modules, dist, .angular)

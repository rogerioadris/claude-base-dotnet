# CLAUDE.md

Este arquivo fornece orientações ao Claude Code (claude.ai/code) ao trabalhar com o código deste repositório.

## Idioma

Toda documentação, comentários e mensagens de commit devem ser escritos em **português do Brasil (pt-br)**. Código-fonte, nomes de variáveis, funções, classes e demais identificadores devem permanecer em **inglês**.

## Visão Geral do Projeto

Sistema de **autenticação e autorização** base, servindo como ponto de partida para novos projetos.

Já inclui usuários, roles, permissões, auditoria e o fluxo completo de JWT com refresh token.

- **Backend**: `backend/` — veja [`backend/CLAUDE.md`](backend/CLAUDE.md)
  - Arquitetura, stack, estrutura de pastas: [`backend/docs/architecture.md`](backend/docs/architecture.md)
  - Convenções, nomenclatura, NuGet: [`backend/docs/conventions.md`](backend/docs/conventions.md)
  - Templates de código (Command, Query, Controller): [`backend/docs/templates.md`](backend/docs/templates.md)
  - Configurações e infraestrutura: [`backend/docs/infra.md`](backend/docs/infra.md)
  - Sequência para novo recurso: [`backend/docs/new-feature.md`](backend/docs/new-feature.md)
  - Planejamento de desenvolvimento: [`backend/docs/planejamento.md`](backend/docs/planejamento.md)
- **Frontend**: `frontend/` — veja [`frontend/CLAUDE.md`](frontend/CLAUDE.md)
  - Padrão de componentes: [`frontend/docs/components.md`](frontend/docs/components.md)
  - Estado e roteamento: [`frontend/docs/state-routing.md`](frontend/docs/state-routing.md)
  - Integração Tabler.io: [`frontend/docs/tabler.md`](frontend/docs/tabler.md)
  - Sequência para novo recurso: [`frontend/docs/new-feature.md`](frontend/docs/new-feature.md)
- **Autenticação/Autorização**: papéis, hierarquia e modelo de segurança em [`docs/auth.md`](docs/auth.md)
- **Domínio**: entidades e regras do sistema em [`docs/domain.md`](docs/domain.md)


## Stack Tecnológica

| Camada | Tecnologia | Versão |
|--------|-----------|--------|
| Backend | .NET Core / ASP.NET Core | 8.x |
| Frontend | Angular (Standalone) | 21.x |
| Banco de Dados | MariaDB | — |



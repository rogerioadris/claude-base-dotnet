# Base Auth System

Sistema de **autenticação e autorização** base, construído para servir como ponto de partida sólido e padronizado para a construção de novos projetos. A arquitetura foi desenhada para ser limpa e escalável, já incluindo modelos completos de usuários, papéis (roles), permissões, auditoria e fluxo JWT (com refresh tokens).

Este repositório está subdividido em dois grandes pilares: a API (.NET) e a Interface (Angular). Ambos são totalmente desacoplados de lógicas de negócio específicas — não existem entidades com as quais um produto final se preocuparia nativamente (ex: vendas, clientes, relatórios financeiros), garantindo flexibilidade total para novas customizações.

---

## 🏗️ Stack Tecnológica

| Camada         | Tecnologia                                     |
|----------------|------------------------------------------------|
| **Backend**    | .NET Core / ASP.NET Core 8.x                 |
| **Frontend**   | Angular 21.x (Standalone Components)           |
| **Integração** | JWT Auth Provider, MariaDB                     |
| **UI Kit**     | Tabler.io 1.x (Dark Navbar Layout)             |

---

## 📂 Estrutura e Documentações

O projeto possui guias e documentações técnicas altamente detalhadas para auxiliar desenvolvedores a entenderem a arquitetura de decisões, os padrões de linting e o modelo estrutural de cada componente. 

### ⚙️ Domínio e Autenticação
- [Modelo de Segurança e Papéis](docs/auth.md) (Admin, Staff, Representative, Customer)
- [Regras Gerais de Domínio](docs/domain.md)

### 💻 Backend
A API RESTful é estruturada com base no padrão CQRS utilizando MediatR, arquitetura limpa e Identity customizado.
- Entenda a **[Arquitetura](backend/docs/architecture.md)**
- Leia sobre as **[Convenções](backend/docs/conventions.md)**
- Guias práticos sobre adição de **[Novos Recursos](backend/docs/new-feature.md)** e **[Templates](backend/docs/templates.md)**.
- **[Instruções do Claude](backend/CLAUDE.md)**

### 🎨 Frontend
A Aplicação SPA preza pelo uso de recursos nativos modernos (Signals, standalone components) e alta reatividade sem NgModules.
- Entenda os **[Padrões de Componentes](frontend/docs/components.md)** e o **[Estado/Roteamento](frontend/docs/state-routing.md)**
- Veja as orientações de **[Integração do Tabler UI](frontend/docs/tabler.md)**
- Guias sobre **[Convenções Adotadas](frontend/docs/conventions.md)** e adição de **[Novas Rotas/Recursos](frontend/docs/new-feature.md)**.
- **[Instruções do Claude](frontend/CLAUDE.md)**

---

## 🚀 Primeiros Passos

1. **Backend**: Execute as migrações no MariaDB utilizando as [referências de infraestrutura](backend/docs/infra.md) configuráveis no `appsettings.json` e inicie a API utilizando comando padrão do `.NET CLI`.
2. **Frontend**: Navegue até a pasta `frontend/`, instale as dependências executando `npm install` e inicie a interface de desenvolvimento através de `npm start`.

*Leia atentamente os arquivos `CLAUDE.md` em suas respectivas pastas para alinhamento total de estilo e práticas de codificação.*

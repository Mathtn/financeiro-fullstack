# Sistema de Gestão Financeira

Sistema de gestão financeira **Full Stack** para registro e acompanhamento de receitas, despesas e categorias, com dashboard financeiro. Projeto criado como roteiro prático de estudos de desenvolvimento web, do planejamento ao deploy.

## Descrição

A aplicação permite que um usuário:

- Cadastre-se, faça login e logout (autenticação com **JWT**);
- Gerencie **categorias** (Receita/Despesa);
- Registre **receitas** e **despesas**;
- Liste, edite e exclua seus **lançamentos**;
- Acompanhe **saldo**, total de receitas/despesas, gastos por categoria e últimos lançamentos no **dashboard**, com filtro por período.

Cada usuário tem acesso **somente aos seus próprios dados** (isolamento garantido no Back-end).

## Objetivo

Servir como projeto prático de aprendizado Full Stack, cobrindo: APIs REST, banco de dados relacional, autenticação/autorização, regras de negócio, testes automatizados, Docker e deploy.

## Stack

| Camada     | Tecnologias                                  |
| ---------- | -------------------------------------------- |
| Back-end   | Java 21, Spring Boot 4, Spring Web, Spring Data JPA, Bean Validation, Spring Security, JWT (jjwt) |
| Front-end  | Next.js 14, React, TypeScript, Axios     |
| Banco      | PostgreSQL 16                                 |
| Build      | Maven (Back-end), Next.js (Front-end)         |
| Infra      | Docker, Docker Compose, GitHub Actions        |
| Testes     | JUnit 5, Mockito, MockMvc, Vitest, Testing Library |

## Funcionalidades

- Cadastro, login, logout e sessão via JWT (acesso token de 1h);
- CRUD de categorias;
- CRUD de lançamentos (receitas e despesas);
- Regras de negócio no Back-end (isolamento por usuário, valor > 0, categoria compatível com o tipo);
- Dashboard com saldo, totais, gastos por categoria e últimos lançamentos;
- Filtro de período (mês atual, mês anterior, todo o período);
- Testes unitários, de camada e de integração (Back-end e Front-end);
- Containerização com Docker Compose e CI com GitHub Actions.

## Arquitetura

```text
Navegador
   │  HTTPS
   ▼
Front-end (Next.js + TypeScript, App Router)
   │  HTTP + JSON  (Authorization: Bearer <JWT>)
   ▼
Back-end (Java + Spring Boot)
   │  JPA / Hibernate
   ▼
PostgreSQL
```

Camadas do Back-end:

```text
Controller → Service → Repository → PostgreSQL
     │          │
   DTOs       regras de negócio
```

## Estrutura

```text
financeiro-fullstack/
├── backend/                    → API Spring Boot
│   ├── src/main/java/com/financeiro/
│   │   ├── controller/
│   │   ├── service/
│   │   ├── repository/
│   │   ├── entity/
│   │   ├── dto/
│   │   ├── exception/
│   │   ├── config/
│   │   └── security/
│   └── src/test/               → testes
├── frontend/                   → interface Next.js + TypeScript
│   └── src/
│       ├── app/                → rotas e layouts (App Router)
│       ├── components/
│       ├── services/
│       ├── hooks/
│       ├── context/
│       ├── types/
│       └── utils/
├── database/                   → scripts SQL
├── docs/                       → documentação das 12 fases
├── docker-compose.yml
└── .github/workflows/ci.yml
```

## Como executar

### Pré-requisitos

- JDK 21, Node 20+, PostgreSQL 16, Docker (opcional)

### Desenvolvimento (sem Docker)

1. Crie o banco e aplique os scripts (Fase 3):

```bash
psql -U postgres -h localhost -c "CREATE DATABASE gestao_financeira;"
psql -U postgres -h localhost -d gestao_financeira -f database/02-criar-tabelas.sql
psql -U postgres -h localhost -d gestao_financeira -f database/03-inserts.sql
```

2. Back-end:

```bash
export DB_PASSWORD=sua_senha
export JWT_SECRET="$(openssl rand -base64 64)"
cd backend && ./mvnw spring-boot:run     # http://localhost:8080
```

3. Front-end:

```bash
cd frontend
cp .env.example .env                     # ajuste NEXT_PUBLIC_API_URL
npm install
npm run dev                              # http://localhost:3000
```

### Com Docker (aplicação inteira)

```bash
cp .env.example .env                     # preencha DB_PASSWORD e JWT_SECRET
docker compose up -d --build
```

- Front-end: `http://localhost:3000`
- Back-end: `http://localhost:8080/api`

## Variáveis de ambiente

| Variável          | Onde é usada   | Descrição                          |
| ----------------- | -------------- | ---------------------------------- |
| `DB_HOST`         | Back-end       | Host do PostgreSQL (ex.: `db` no Docker) |
| `DB_PORT`         | Back-end       | Porta do PostgreSQL (`5432`)       |
| `DB_NAME`         | Back-end       | Nome do banco (`gestao_financeira`) |
| `DB_USER`         | Back-end/Docker | Usuário do banco                  |
| `DB_PASSWORD`     | Back-end/Docker | Senha do banco (nunca no Git)      |
| `JWT_SECRET`      | Back-end       | Segredo de assinatura do JWT (min. 32 bytes) |
| `NEXT_PUBLIC_API_URL` | Front-end | URL base da API (`http://localhost:8080/api` em dev; URL pública ou `/api` em produção) |

Exemplos em `backend/.env.example`, `frontend/.env.example` e `.env.example` (raiz).

## Banco de dados

Banco: `gestao_financeira` (PostgreSQL 16). Tabelas:

```text
usuario      → id, nome, email (único), senha (hash BCrypt), role, created_at, updated_at
categoria    → id, nome, tipo (RECEITA/DESPESA), created_at, updated_at
lancamento   → id, descricao, valor (>0), tipo (ENUM), data,
               usuario_id (FK), categoria_id (FK), created_at, updated_at
```

Relacionamentos: `USUARIO 1:N LANCAMENTO`, `CATEGORIA 1:N LANCAMENTO`.

## API

Base: `/api` — autenticada por `Authorization: Bearer <JWT>` (exceto `/api/auth/**`).

| Método | Endpoint                        | Descrição                          |
| ------ | ------------------------------- | ---------------------------------- |
| POST   | `/api/auth/registrar`           | Cria conta e retorna token         |
| POST   | `/api/auth/login`               | Login e retorna token              |
| GET    | `/api/categorias`               | Lista categorias                   |
| POST   | `/api/categorias`               | Cria categoria                     |
| GET    | `/api/categorias/{id}`          | Busca categoria                    |
| PUT    | `/api/categorias/{id}`          | Atualiza categoria                 |
| DELETE | `/api/categorias/{id}`          | Exclui categoria                   |
| GET    | `/api/lancamentos`              | Lista lançamentos do usuário       |
| POST   | `/api/lancamentos`              | Cria lançamento                    |
| GET    | `/api/lancamentos/{id}`         | Busca lançamento                   |
| PUT    | `/api/lancamentos/{id}`         | Atualiza lançamento                |
| DELETE | `/api/lancamentos/{id}`         | Exclui lançamento                  |
| GET    | `/api/dashboard/resumo`         | Resumo do dashboard (`?inicio=&fim=`) |

## Roadmap

O desenvolvimento é organizado em 12 fases documentadas em `docs/`:

```text
01 Planejamento → 02 Ambiente → 03 Banco de Dados → 04 Back-end → 05 CRUD
→ 06 Front-end → 07 Integração → 08 Autenticação → 09 Regras de Negócio
→ 10 Dashboard → 11 Testes → 12 Docker e Deploy
```

Acompanhe o progresso em `PROGRESSO.md`.

**Pós-MVP (ideias):** refresh token, relatórios, exportação PDF/Excel, gráficos avançados, contas bancárias, cartões de crédito, metas, notificações, integração bancária, aplicativo mobile.

## Status do projeto

- **Fase atual:** 12 — Docker e Deploy
- **MVP:** concluído (verificar itens em `PROGRESSO.md`)
- **Funcionalidades:** cadastro, login, categorias, lançamentos, dashboard, isolamento por usuário, testes, Docker/CI

## Como contribuir

1. Faça um *fork* do repositório;
2. Crie uma *branch* (`git checkout -b feat/minha-melhoria`);
3. Faça commits pequenos e descritivos;
4. Abra um *pull request*.

Mantenha os testes verdes (`./mvnw test` e `npm test`) antes de enviar.

## Licença

Este projeto foi criado para fins de estudo. Uso livre para aprendizado, com os devidos créditos.

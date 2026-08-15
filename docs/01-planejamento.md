# Fase 1 — Planejamento

> **Objetivo:** definir completamente o Sistema de Gestão Financeira antes de escrever qualquer linha de código. Nesta fase respondemos à pergunta: **o que vamos construir?**

---

## Objetivo

O **Sistema de Gestão Financeira** é uma aplicação web **Full Stack** que permite a um usuário registrar e acompanhar suas movimentações financeiras: **receitas** (dinheiro que entra) e **despesas** (dinheiro que sai), organizadas por **categorias**.

Além de registrar movimentações, o sistema apresenta um **dashboard** com o saldo atual, total de receitas, total de despesas e os últimos lançamentos.

## O que vamos aprender

- Fundamentos de **APIs REST** e comunicação Front-end ↔ Back-end;
- Back-end com **Java + Spring Boot** (Spring Web, Spring Data JPA, Bean Validation, Spring Security);
- Banco de dados relacional com **PostgreSQL** (modelagem, SQL, relacionamentos, constraints);
- Front-end com **Next.js + TypeScript** (componentes, rotas, estados);
- **Autenticação e autorização** com JWT;
- **Testes** no Back-end (JUnit/Mockito) e no Front-end (Vitest/Testing Library);
- **Docker** para containerização e **deploy** em produção;
- Boas práticas: versionamento com **Git/GitHub**, variáveis de ambiente, segurança e organização de código.

## Pré-requisitos

- Nenhum conhecimento avançado é necessário — as fases explicam cada conceito antes de usar;
- Conhecimento básico de lógica de programação ajuda, mas não é obrigatório;
- Um computador com acesso à internet para instalar as ferramentas (Fase 2);
- Vontade de praticar: **este guia só ensina de verdade se você digitar o código**, não se copiar e colar.

## Conceitos

Antes de planejar o sistema, precisamos entender alguns conceitos fundamentais.

### O que é uma aplicação Full Stack?

Uma aplicação Full Stack é dividida em camadas que conversam entre si:

```text
Usuário (navegador)
      │
      ▼
┌─────────────┐   HTTP / JSON   ┌─────────────┐   SQL   ┌─────────────┐
│  FRONT-END  │ ───────────────► │  BACK-END   │ ──────► │   BANCO     │
│ React + TS  │ ◄─────────────── │ Spring Boot │ ◄────── │ PostgreSQL  │
└─────────────┘                  └─────────────┘         └─────────────┘
```

- **Front-end:** a interface que o usuário vê e interage (React + TypeScript).
- **Back-end:** a lógica do sistema, regras de negócio e validações (Java + Spring Boot).
- **Banco de dados:** onde os dados são persistidos (PostgreSQL).

O Front-end e o Back-end se comunicam através de uma **API REST** — um conjunto de rotas que recebem e respondem dados no formato **JSON**.

### O que é uma API REST?

REST é um estilo de arquitetura para criar APIs. Em REST, cada operação usa um **método HTTP** e um **recurso**:

```text
GET    /lancamentos      → lista todos os lançamentos
GET    /lancamentos/1    → busca o lançamento de id 1
POST   /lancamentos      → cria um lançamento
PUT    /lancamentos/1    → atualiza o lançamento de id 1
DELETE /lancamentos/1    → exclui o lançamento de id 1
```

Os dados trafegam em **JSON**:

```json
{
  "id": 1,
  "descricao": "Salário",
  "valor": 3000.0,
  "tipo": "RECEITA",
  "data": "2026-01-05"
}
```

### O que é uma entidade?

Uma **entidade** é um objeto do mundo real que precisa ser representado e armazenado no sistema. Neste projeto temos três entidades:

- `USUARIO` — a pessoa que usa o sistema;
- `CATEGORIA` — um rótulo para organizar lançamentos (ex.: Alimentação, Transporte);
- `LANCAMENTO` — uma movimentação financeira (receita ou despesa).

### O que é um relacionamento?

Relacionamento é como as entidades se conectam. Neste sistema:

- Um usuário possui **vários** lançamentos, mas cada lançamento pertence a **um único** usuário.
- Uma categoria pode estar em **vários** lançamentos, mas cada lançamento pertence a **uma única** categoria.

Representamos isso como:

```text
USUARIO    1 ──────── N  LANCAMENTO
CATEGORIA  1 ──────── N  LANCAMENTO
```

---

## Estrutura

Nesta fase não criamos código — criamos o **contrato** do sistema. A estrutura desta documentação é:

```text
financeiro-fullstack/
├── backend/
├── frontend/
├── docs/
│   ├── 01-planejamento.md        ← você está aqui
│   ├── 02-configuracao-ambiente.md
│   ├── 03-banco-de-dados.md
│   ├── 04-backend.md
│   ├── 05-crud.md
│   ├── 06-frontend.md
│   ├── 07-integracao.md
│   ├── 08-autenticacao.md
│   ├── 09-regras-de-negocio.md
│   ├── 10-dashboard.md
│   ├── 11-testes.md
│   └── 12-docker-deploy.md
├── README.md
└── PROGRESSO.md
```

## Passo a passo

### Passo 1 — Definir o problema

**Problema:** muitas pessoas não sabem para onde vai seu dinheiro. Controlar receitas e despesas em planilhas ou na memória é trabalhoso e propenso a erros.

**Solução:** um sistema web simples onde o usuário cadastra receitas e despesas, organiza por categorias e visualiza seu saldo em um dashboard.

### Passo 2 — Definir o público-alvo

- Pessoas físicas que desejam controlar finanças pessoais;
- Estudantes de programação que querem aprender Full Stack na prática;
- O sistema é **multi-usuário**: cada usuário enxerga **apenas seus próprios dados**.

### Passo 3 — Definir as funcionalidades

**MVP (Minimum Viable Product)** — o mínimo que torna o sistema utilizável:

| Área       | Funcionalidade                                                                        |
| ---------- | ------------------------------------------------------------------------------------- |
| Usuário    | Cadastro, login, logout                                                               |
| Categoria  | Criar, listar, editar, excluir                                                        |
| Lançamento | Criar, listar, editar, excluir                                                        |
| Dashboard  | Saldo, total receitas, total despesas, quantidade de lançamentos, últimos lançamentos |

**Fora do MVP** (versões futuras): relatórios, exportação PDF/Excel, gráficos avançados, contas bancárias, cartões de crédito, parcelamento, metas, notificações, integração bancária, aplicativo mobile.

### Passo 4 — Definir as tecnologias

| Camada     | Tecnologia                             | Por quê?                                                     |
| ---------- | -------------------------------------- | ------------------------------------------------------------ |
| Back-end   | Java 21 (LTS) + Spring Boot 4.1      | Padrão de mercado, robusto, ampla documentação               |
| Front-end  | Next.js 14 + TypeScript                | React com rotas e build integrados, ecossistema profissional |
| Banco      | PostgreSQL 16                          | Banco relacional gratuito e profissional                     |
| Build      | Maven (Back-end) / Next.js (Front-end) | Gerenciamento de dependências e build                        |
| Versionar  | Git + GitHub                           | Controle de versão e hospedagem do código                    |
| Containers | Docker + Docker Compose                | Ambiente consistente entre dev e produção                    |

### Passo 5 — Definir as entidades e campos

Tabelas e campos que serão criados no banco (detalhados na Fase 3):

**USUARIO**

```text
id           BIGSERIAL  (PK)
nome         VARCHAR
email        VARCHAR (único)
senha        VARCHAR (hash, nunca texto puro)
created_at   TIMESTAMP
updated_at   TIMESTAMP
```

**CATEGORIA**

```text
id           BIGSERIAL  (PK)
nome         VARCHAR
tipo         ENUM('RECEITA','DESPESA')
created_at   TIMESTAMP
updated_at   TIMESTAMP
```

**LANCAMENTO**

```text
id           BIGSERIAL  (PK)
descricao    VARCHAR
valor        NUMERIC(12,2)
tipo         ENUM('RECEITA','DESPESA')
data         DATE
usuario_id   BIGINT (FK → usuario.id)
categoria_id BIGINT (FK → categoria.id)
created_at   TIMESTAMP
updated_at   TIMESTAMP
```

**Relacionamentos:**

```text
USUARIO 1 ──────── N LANCAMENTO
CATEGORIA 1 ────── N LANCAMENTO
```

### Passo 6 — Definir as regras iniciais (resumo)

As regras são detalhadas e implementadas na Fase 9, mas já ficam definidas no planejamento:

| Regra                   | Descrição                                              |
| ----------------------- | ------------------------------------------------------ |
| E-mail único            | Não existem dois usuários com o mesmo e-mail           |
| Senha com hash          | Senha nunca é armazenada em texto puro                 |
| Isolamento de dados     | Usuário só acessa seus próprios lançamentos            |
| Valor positivo          | Lançamento deve ter valor maior que zero               |
| Tipo obrigatório        | Todo lançamento tem tipo `RECEITA` ou `DESPESA`        |
| Categoria obrigatória   | Todo lançamento pertence a uma categoria               |
| Categoria compatível    | Categoria deve ser compatível com o tipo do lançamento |
| Receita aumenta saldo   | Saldo = receitas − despesas                            |
| Despesa diminui saldo   | Despesas reduzem o saldo                               |
| Editar/excluir próprios | Usuário só edita e exclui lançamentos seus             |

### Passo 7 — Definir autenticação e autorização

- **Autenticação:** o usuário faz login com e-mail e senha; o sistema verifica a senha (hash) e emite um **JWT** (token). Esse token acompanha as requisições seguintes.
- **Autorização:** o Back-end verifica o token em cada rota protegida e garante que o usuário só manipule seus próprios dados.
- Detalhes de implementação na **Fase 8**.

### Passo 8 — Definir a estrutura do projeto

Organização geral (detalhada na Fase 2):

```text
financeiro-fullstack/
├── backend/                  → API Java + Spring Boot
├── frontend/                 → interface React + TypeScript
├── docs/                     → esta documentação
├── database/                 → scripts SQL (Fase 3)
├── .gitignore
├── README.md
└── PROGRESSO.md
```

### Passo 9 — Definir o roadmap das 12 fases

```text
01 Planejamento
      ▼
02 Configuração do Ambiente
      ▼
03 Banco de Dados
      ▼
04 Back-end
      ▼
05 CRUD
      ▼
06 Front-end
      ▼
07 Integração
      ▼
08 Autenticação
      ▼
09 Regras de Negócio
      ▼
10 Dashboard
      ▼
11 Testes
      ▼
12 Docker e Deploy
```

Cada fase termina com **critérios de conclusão**: você só avança quando marcar todos.

### Passo 10 — Definir critérios de conclusão da fase

Antes de seguir para a Fase 2, confirme que você **entende** (não apenas leu) os itens abaixo.

## Como testar

Nesta fase não há código para testar. O "teste" é responder mentalmente a estas perguntas:

1. O que o sistema faz? → Gerencia receitas, despesas e categorias de um usuário.
2. Quais entidades existem? → `USUARIO`, `CATEGORIA`, `LANCAMENTO`.
3. Quais relacionamentos? → `USUARIO 1:N LANCAMENTO` e `CATEGORIA 1:N LANCAMENTO`.
4. Qual a fórmula do saldo? → `Saldo = Receitas − Despesas`.
5. O que é MVP e o que fica para depois? → Ver Passo 3.

Se você consegue responder sem olhar o arquivo, a fase está compreendida.

## Erros comuns

| Erro                                                 | Como evitar                                             |
| ---------------------------------------------------- | ------------------------------------------------------- |
| Começar a programar antes do planejamento            | Sempre finalizar a fase antes de avançar                |
| Não separar MVP de funcionalidades futuras           | Manter o escopo do MVP fixo para não perder o foco      |
| Nomear entidades/campos de forma inconsistente       | Seguir as tabelas deste documento em **todas** as fases |
| Esquecer as regras de isolamento de dados            | Lembrar: cada usuário enxerga apenas seus dados         |
| Avançar de fase sem marcar os critérios de conclusão | Usar o `PROGRESSO.md` para acompanhar                   |

## Boas práticas

- **Pense antes de codar:** 30 minutos de planejamento economizam horas de retrabalho;
- **Mantenha nomes consistentes:** `USUARIO`, `CATEGORIA`, `LANCAMENTO` serão usados em todas as fases;
- **Separe responsabilidades:** Controller (recebe requisições), Service (regras), Repository (banco);
- **Nunca coloque senhas reais ou secrets** no código ou no Git;
- **Registre dúvidas no `PROGRESSO.md`** — anotar é parte do aprendizado.

## Critérios de conclusão

Ao finalizar esta fase, eu devo conseguir:

- [X ] Explicar o problema que o sistema resolve;
- [X ] Listar as funcionalidades do MVP;
- [X ] Diferenciar MVP de funcionalidades futuras;
- [X ] Explicar o papel do Front-end, Back-end e Banco de dados;
- [X ] Citar as três entidades e seus campos;
- [X ] Explicar os relacionamentos `1:N` entre as entidades;
- [X ] Explicar os tipos `RECEITA` e `DESPESA`;
- [X ] Citar as regras de negócio iniciais;
- [X ] Explicar a fórmula do saldo (`receitas − despesas`);
- [X ] Explicar por que autenticação é necessária;
- [X ] Explicar a ordem das 12 fases;
- [X ] Saber onde cada arquivo da documentação está.

## Checklist

- [X ] Objetivo do sistema definido;
- [X ] Problema que o sistema resolve definido;
- [X ] Público-alvo definido;
- [X ] Funcionalidades do MVP definidas;
- [X ] Tecnologias definidas;
- [X ] Arquitetura geral compreendida;
- [X ] Entidades definidas (`USUARIO`, `CATEGORIA`, `LANCAMENTO`);
- [X ] Relacionamentos definidos;
- [X ] Regras iniciais definidas;
- [X ] CRUDs necessários mapeados;
- [X ] Dashboard mapeado;
- [X ] Autenticação e autorização planejadas;
- [X ] Estrutura do projeto definida;
- [X ] Roadmap das 12 fases definido;
- [X ] Critérios de conclusão preenchidos no `PROGRESSO.md`.

---

**Próxima fase:** [02-configuracao-ambiente.md](02-configuracao-ambiente.md) — vamos preparar o computador para desenvolver.

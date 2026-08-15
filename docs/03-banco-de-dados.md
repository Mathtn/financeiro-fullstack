# Fase 3 — Banco de Dados

> **Objetivo:** modelar e criar o banco de dados PostgreSQL do sistema: tabelas `usuario`, `categoria` e `lancamento`, com chaves, restrições, índices e dados iniciais.

---

## Objetivo

Nesta fase criamos a **estrutura onde os dados serão persistidos**. Vamos escrever o SQL que cria as três tabelas definidas na Fase 1, entendendo cada detalhe: tipos, chaves primárias, chaves estrangeiras, constraints, enums e índices.

## O que vamos aprender

- O que é modelagem de banco de dados (conceitual, lógico e físico);
- Tipos de dados do PostgreSQL e quando usá-los;
- Chave primária (PK), chave estrangeira (FK) e `UNIQUE`;
- `ENUM` para valores fixos (`RECEITA`, `DESPESA`);
- `CHECK` e `NOT NULL` para garantir dados válidos;
- Índices para acelerar consultas;
- Como criar o banco, executar scripts e testar com SQL;
- Como este modelo será consumido pelo Spring Data JPA na Fase 4.

## Pré-requisitos

- Fase 2 concluída (PostgreSQL instalado, banco `gestao_financeira` criado);
- Saber usar o `psql` ou o pgAdmin.

## Conceitos

### Modelagem de banco de dados

A modelagem acontece em três níveis:

```text
Conceitual  →  Lógico  →  Físico
   │             │           │
 entidades     tabelas     CREATE TABLE
 e regras     + campos     + tipos
 (Fase 1)     + chaves     (este arquivo)
```

- **Conceitual:** o que existe no mundo real (USUARIO, CATEGORIA, LANCAMENTO).
- **Lógico:** como isso vira tabelas e colunas, com chaves e relacionamentos.
- **Físico:** o SQL concreto, com tipos de dados específicos do PostgreSQL.

### Chave primária (PK)

A PK identifica **cada linha de forma única**. Nenhuma linha pode ter PK repetida ou nula. Usaremos `BIGSERIAL` (um contador automático que gera `1, 2, 3...`).

### Chave estrangeira (FK)

A FK cria o **relacionamento entre tabelas**. Na tabela `lancamento`, o campo `usuario_id` aponta para `usuario.id`. A FK garante que **não é possível** gravar um `usuario_id` que não exista em `usuario`.

### ENUM

`ENUM` é um tipo que aceita **apenas valores pré-definidos**. Para o tipo de lançamento:

```sql
CREATE TYPE tipo_lancamento AS ENUM ('RECEITA', 'DESPESA');
```

Isso impede gravar valores inválidos como `"ganho"` ou `"saida"` diretamente no banco — uma **segunda camada de proteção** além da validação do Back-end.

### CHECK

`CHECK` valida o conteúdo de uma linha. Exemplo: garantir que o valor de um lançamento seja **maior que zero**:

```sql
valor NUMERIC(12,2) CHECK (valor > 0)
```

### Índice

Índice é uma estrutura que acelera buscas. Vamos criar um índice em `lancamento.usuario_id`, porque quase todas as consultas filtrarão os lançamentos **por usuário**.

---

## Estrutura

Os scripts ficarão na pasta:

```text
database/
├── 01-criar-banco.sql        → CREATE DATABASE (opcional)
├── 02-criar-tabelas.sql      → tipos, tabelas, índices
└── 03-inserts.sql            → dados iniciais
```

> O banco `gestao_financeira` já foi criado na Fase 2. Se quiser recriar, use o script `01-criar-banco.sql`.

## Passo a passo

### Passo 1 — Criar a pasta de scripts

```bash
mkdir -p database
```

### Passo 2 — Entender o diagrama

Diagrama textual das tabelas e relacionamentos:

```text
┌──────────────────────────┐      ┌─────────────────┐
│        usuario           │      │    categoria    │
├──────────────────────────┤      ├─────────────────┤
│ id      BIGSER.          │      │ id      BIGSER. │
│ nome    VARCHAR          │      │ nome    VARCHAR │
│ email   VARCHAR          │      │ tipo    ENUM    │
│ senha   VARCHAR          │      │ created_at      │
│ role    VARCHAR (USER)   │      │ updated_at      │
│ created_at               │      └────────┬────────┘
│ updated_at               │               │
└────────┬─────────────────┘               │
         │ 1                               │ 1
         │                                 │
         │ N                               │ N
         ▼                                 ▼
┌─────────────────────────────────────────────┐
│                  lancamento                  │
├─────────────────────────────────────────────┤
│ id           BIGSERIAL  (PK)                │
│ descricao    VARCHAR                         │
│ valor        NUMERIC(12,2) CHECK (valor > 0) │
│ tipo         tipo_lancamento (ENUM)          │
│ data         DATE                            │
│ usuario_id   BIGINT  (FK → usuario.id)       │
│ categoria_id BIGINT  (FK → categoria.id)     │
│ created_at   TIMESTAMP                       │
│ updated_at   TIMESTAMP                       │
└─────────────────────────────────────────────┘
```

> A coluna `role` (padrão `USER`) foi adicionada na **Fase 8** para autorização. Se você já executou o script anterior, aplique a alteração no banco existente com:
>
> ```sql
> ALTER TABLE usuario ADD COLUMN role VARCHAR(20) NOT NULL DEFAULT 'USER';
> ```

Relacionamentos:

```text
USUARIO    1 ──────── N  LANCAMENTO
CATEGORIA  1 ──────── N  LANCAMENTO
```

### Passo 3 — Criar o script das tabelas

Crie o arquivo `database/02-criar-tabelas.sql`:

```sql
-- =============================================
-- Sistema de Gestão Financeira
-- Script: criação das tabelas
-- Banco: gestao_financeira
-- =============================================

-- ENUM dos tipos de lançamento e de categoria
CREATE TYPE tipo_lancamento AS ENUM ('RECEITA', 'DESPESA');

-- -----------------------------------------------------
-- Tabela USUARIO
-- -----------------------------------------------------
CREATE TABLE usuario (
    id         BIGSERIAL PRIMARY KEY,
    nome       VARCHAR(100)        NOT NULL,
    email      VARCHAR(150)        NOT NULL UNIQUE,
    senha      VARCHAR(255)        NOT NULL,
    role       VARCHAR(20)         NOT NULL DEFAULT 'USER',
    created_at TIMESTAMP           NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP           NOT NULL DEFAULT NOW()
);

-- -----------------------------------------------------
-- Tabela CATEGORIA
-- -----------------------------------------------------
CREATE TABLE categoria (
    id         BIGSERIAL PRIMARY KEY,
    nome       VARCHAR(100)        NOT NULL,
    tipo       tipo_lancamento     NOT NULL,
    created_at TIMESTAMP           NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP           NOT NULL DEFAULT NOW()
);

-- -----------------------------------------------------
-- Tabela LANCAMENTO
-- -----------------------------------------------------
CREATE TABLE lancamento (
    id           BIGSERIAL       PRIMARY KEY,
    descricao    VARCHAR(150)    NOT NULL,
    valor        NUMERIC(12,2)   NOT NULL CHECK (valor > 0),
    tipo         tipo_lancamento NOT NULL,
    data         DATE            NOT NULL,
    usuario_id   BIGINT          NOT NULL,
    categoria_id BIGINT          NOT NULL,
    created_at   TIMESTAMP       NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMP       NOT NULL DEFAULT NOW(),
    CONSTRAINT fk_lancamento_usuario
        FOREIGN KEY (usuario_id)
        REFERENCES usuario(id)
        ON DELETE CASCADE,
    CONSTRAINT fk_lancamento_categoria
        FOREIGN KEY (categoria_id)
        REFERENCES categoria(id)
        ON DELETE RESTRICT
);

-- Índice: acelera as consultas de lançamentos por usuário
CREATE INDEX idx_lancamento_usuario ON lancamento (usuario_id);

-- Índice: acelera filtros por data
CREATE INDEX idx_lancamento_data ON lancamento (data);
```

**Explicando cada parte:**

- `BIGSERIAL PRIMARY KEY` → PK autoincrementável;
- `VARCHAR(n)` → texto com tamanho máximo de `n` caracteres;
- `NUMERIC(12,2)` → número com até 10 dígitos antes da vírgula e 2 casas decimais (ideal para dinheiro);
- `DATE` → apenas data (sem hora) — usada para a data do lançamento;
- `TIMESTAMP` → data e hora — usada para `created_at`/`updated_at`;
- `DEFAULT NOW()` → preenche automaticamente com a data/hora atual;
- `CHECK (valor > 0)` → impede valor zero ou negativo (regra RN06 da Fase 1);
- `UNIQUE` no email → impede e-mails repetidos (regra RN02);
- `ON DELETE CASCADE` no `usuario_id` → ao excluir um usuário, seus lançamentos são excluídos junto;
- `ON DELETE RESTRICT` no `categoria_id` → não é possível excluir uma categoria que ainda possua lançamentos.

### Passo 4 — Executar o script

Pelo terminal:

```bash
psql -U postgres -h localhost -d gestao_financeira -f database/02-criar-tabelas.sql
```

Ou cole o conteúdo no **Query Tool** do pgAdmin e execute.

### Passo 5 — Verificar as tabelas

```bash
psql -U postgres -h localhost -d gestao_financeira
```

```sql
\dt
```

Deve listar:

```text
categoria
lancamento
usuario
```

Para ver a estrutura de uma tabela:

```sql
\d lancamento
```

### Passo 6 — Criar os dados iniciais (inserts)

Crie o arquivo `database/03-inserts.sql`:

```sql
-- =============================================
-- Sistema de Gestão Financeira
-- Script: dados iniciais (desenvolvimento)
-- =============================================

-- Usuário de teste (a senha abaixo é um HASH de "123456",
-- gerado com BCrypt — Fase 8; em produção NUNCA use senha assim)
INSERT INTO usuario (nome, email, senha) VALUES
('Usuário Teste', 'teste@email.com', '$2a$10$seu_hash_aqui');

-- Categorias
INSERT INTO categoria (nome, tipo) VALUES
('Salário',       'RECEITA'),
('Freelance',     'RECEITA'),
('Investimentos', 'RECEITA'),
('Alimentação',   'DESPESA'),
('Transporte',    'DESPESA'),
('Moradia',       'DESPESA'),
('Lazer',         'DESPESA');

-- Lançamentos do usuário 1
INSERT INTO lancamento (descricao, valor, tipo, data, usuario_id, categoria_id) VALUES
('Salário de janeiro',   3000.00, 'RECEITA', '2026-01-05', 1, 1),
('Freelance site',        500.00, 'RECEITA', '2026-01-10', 1, 2),
('Mercado',               350.00, 'DESPESA', '2026-01-08', 1, 4),
('Combustível',           150.00, 'DESPESA', '2026-01-12', 1, 5),
('Aluguel',              1200.00, 'DESPESA', '2026-01-02', 1, 6);
```

> **Importante:** na Fase 8 substituiremos o hash de senha por um valor real gerado pelo BCrypt. Este script é apenas para desenvolvimento.

Execute:

```bash
psql -U postgres -h localhost -d gestao_financeira -f database/03-inserts.sql
```

### Passo 7 — Consultas de teste

Agora testamos os relacionamentos com `JOIN`:

```sql
-- Lançamentos com nome da categoria
SELECT l.id, l.descricao, l.valor, l.tipo, l.data, c.nome AS categoria
FROM lancamento l
JOIN categoria c ON c.id = l.categoria_id
WHERE l.usuario_id = 1
ORDER BY l.data DESC;

-- Saldo: receitas menos despesas
SELECT
    (SELECT COALESCE(SUM(valor), 0) FROM lancamento WHERE tipo = 'RECEITA' AND usuario_id = 1) AS receitas,
    (SELECT COALESCE(SUM(valor), 0) FROM lancamento WHERE tipo = 'DESPESA'  AND usuario_id = 1) AS despesas;

-- Total por categoria (base do dashboard da Fase 10)
SELECT c.nome, SUM(l.valor) AS total
FROM lancamento l
JOIN categoria c ON c.id = l.categoria_id
WHERE l.usuario_id = 1 AND l.tipo = 'DESPESA'
GROUP BY c.nome
ORDER BY total DESC;
```

### Passo 8 — Testar as constraints (o que NÃO deve funcionar)

Vamos comprovar que as regras do banco funcionam:

```sql
-- Deve FALHAR: valor negativo (viola CHECK valor > 0)
INSERT INTO lancamento (descricao, valor, tipo, data, usuario_id, categoria_id)
VALUES ('Teste', -10.00, 'DESPESA', '2026-02-01', 1, 4);

-- Deve FALHAR: tipo inválido (viola ENUM)
INSERT INTO lancamento (descricao, valor, tipo, data, usuario_id, categoria_id)
VALUES ('Teste', 10.00, 'GANHO', '2026-02-01', 1, 4);

-- Deve FALHAR: usuário inexistente (viola FK)
INSERT INTO lancamento (descricao, valor, tipo, data, usuario_id, categoria_id)
VALUES ('Teste', 10.00, 'DESPESA', '2026-02-01', 999, 4);

-- Deve FALHAR: e-mail duplicado (viola UNIQUE)
INSERT INTO usuario (nome, email, senha) VALUES ('Outro', 'teste@email.com', 'x');
```

Cada comando acima deve gerar um erro com a mensagem da constraint violada.

## Código

Todos os arquivos SQL desta fase:

```text
database/
├── 01-criar-banco.sql        → CREATE DATABASE gestao_financeira;
├── 02-criar-tabelas.sql      → tabelas, enums, índices (Passo 3)
└── 03-inserts.sql            → dados iniciais (Passo 6)
```

`database/01-criar-banco.sql`:

```sql
CREATE DATABASE gestao_financeira;
```

## Como testar

1. Execute `02-criar-tabelas.sql` e depois `03-inserts.sql`;
2. Rode as consultas do Passo 7 e confira os resultados;
3. Rode os `INSERT` inválidos do Passo 8 e confira que **todos falham**;
4. Se quiser recomeçar:

```sql
DROP TABLE lancamento, categoria, usuario CASCADE;
DROP TYPE tipo_lancamento;
```

e execute os scripts novamente.

## Erros comuns

| Erro                                                 | Causa e solução                                                       |
| ---------------------------------------------------- | --------------------------------------------------------------------- |
| `type "tipo_lancamento" already exists`              | O ENUM já foi criado; rode `DROP TYPE tipo_lancamento CASCADE;` antes |
| `ERROR: insert or update on table "usuario" violates foreign key` | FK aponta para id inexistente; verifique o `usuario_id`            |
| `duplicate key value violates unique constraint`      | E-mail já cadastrado (UNIQUE)                                          |
| `violates check constraint`                           | Valor `<= 0` em um lançamento                                         |
| `value "GANHO" is not of type tipo_lancamento`        | Valor fora do ENUM                                                    |
| `relation "usuario" does not exist`                   | Script executado em outro banco ou na ordem errada                   |

## Boas práticas

- **Sempre crie a FK** nos relacionamentos — ela garante integridade dos dados;
- Use `ON DELETE` **consciente**: `CASCADE` para dados dependentes (lançamentos de um usuário), `RESTRICT` quando a exclusão não deve acontecer (categoria com lançamentos);
- Use `ENUM` para valores fixos e `CHECK` para regras simples — o Back-end valida, mas o banco é a **última linha de defesa**;
- **Nunca** coloque senha em texto puro; só hashes (Fase 8);
- Nomeie tabelas no **singular** (`usuario`, `categoria`, `lancamento`) e use **snake_case** nas colunas;
- Crie **índices** para colunas usadas em `WHERE`/`JOIN` frequentes (como `usuario_id`).

## Critérios de conclusão

Ao finalizar esta fase, eu devo conseguir:

- [ ] Explicar o que são PK, FK, `UNIQUE`, `ENUM` e `CHECK`;
- [ ] Explicar o motivo de cada tipo de dado escolhido;
- [ ] Criar as três tabelas a partir do zero;
- [ ] Criar índices e explicar para que servem;
- [ ] Fazer `INSERT` e consultas com `JOIN`;
- [ ] Provar que constraints inválidas falham;
- [ ] Explicar a integração futura com Spring Data JPA.

## Checklist

- [ ] Pasta `database/` criada com os três scripts;
- [ ] `02-criar-tabelas.sql` executado sem erros;
- [ ] ENUM `tipo_lancamento` criado;
- [ ] Tabelas `usuario`, `categoria`, `lancamento` criadas;
- [ ] FK e índices criados;
- [ ] `03-inserts.sql` executado;
- [ ] Consultas de teste executadas com sucesso;
- [ ] Constraints testadas (inserções inválidas falham);
- [ ] Checklist marcado no `PROGRESSO.md`.

---

**Próxima fase:** [04-backend.md](04-backend.md) — vamos criar a API Spring Boot que conversa com este banco.

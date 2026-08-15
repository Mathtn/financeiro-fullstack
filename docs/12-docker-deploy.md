# Fase 12 — Docker e Deploy

> **Objetivo:** containerizar o Back-end, o Front-end e o PostgreSQL com Docker e Docker Compose, preparar a configuração de produção, configurar CI/CD com GitHub Actions e entender a arquitetura de deploy.

---

## Objetivo

Até aqui a aplicação roda na sua máquina, cada serviço iniciado separadamente. Nesta fase:

1. Criamos **imagens Docker** para cada parte do sistema;
2. Orquestramos tudo com **Docker Compose** (um comando sobe o sistema inteiro);
3. Configuramos a **produção** (variáveis de ambiente, health checks, rede e volumes);
4. Automatizamos **CI/CD** com GitHub Actions (testes a cada push);
5. Entendemos as opções de **deploy** (VPS, Render, Vercel, HTTPS, domínio).

## O que vamos aprender

- O que é Docker, imagem, container, volume e network;
- Como escrever um `Dockerfile` multi-estágio para o Back-end (Maven) e para o Front-end (Nginx);
- Como escrever um `docker-compose.yml` com banco, Back-end e Front-end;
- Por que o PostgreSQL usa **volume** (dados persistem) e as outras camadas não;
- Como usar **health checks** para garantir a ordem de inicialização;
- Como acessar **logs** e gerenciar containers;
- Como configurar **CI/CD** com GitHub Actions;
- Como escolher uma arquitetura de **produção** (VPS vs plataformas) com HTTPS e domínio.

## Pré-requisitos

- Fases 1 a 11 concluídas;
- Docker Desktop instalado (Fase 2).

## Conceitos

### Imagem e container

- **Imagem:** um "pacote" imutável com o sistema operacional, código e dependências (receita de bolo);
- **Container:** uma instância **em execução** da imagem (o bolo pronto). Cada container é isolado.

Com Docker, "funciona na minha máquina" deixa de existir: a imagem roda igual em qualquer lugar.

### Dockerfile

O `Dockerfile` é o arquivo que **define a imagem**, passo a passo. Usaremos **build multi-estágio**: um estágio compila, o outro só copia o resultado — imagem final pequena e sem ferramentas de build.

### Docker Compose

O Compose usa um arquivo YAML para definir **vários serviços** (db, backend, frontend) que sobem juntos com `docker compose up`. É o "orquestrador" do ambiente.

### Volume

Volume é um espaço de armazenamento **fora** do container. Se o container cair, os dados do volume **permanecem**. É por isso que o banco usa volume; o Back-end e o Front-end são sem estado (não guardam nada).

### Network

O Compose cria uma **rede interna** onde os serviços se encontram pelo **nome do serviço** (ex.: o Back-end acessa o banco pelo host `db`). O que é publicado para fora é controlado por `ports`.

### Health check

O health check pergunta "você está vivo?" a cada X segundos. Usamos para que o Back-end **só inicie depois** que o banco estiver pronto (`service_healthy`).

---

## Estrutura

Arquivos criados nesta fase:

```text
financeiro-fullstack/
├── backend/
│   └── Dockerfile                          ← novo
├── frontend/
│   ├── Dockerfile                          ← novo
│   └── next.config.mjs                     ← modificado (output: standalone)
├── docker-compose.yml                      ← novo
├── .env.example                            ← novo (raiz, para o compose)
└── .github/
    └── workflows/
        └── ci.yml                          ← novo (GitHub Actions)
```

## Passo a passo

### Passo 1 — Criar o Dockerfile do Back-end

**`backend/Dockerfile`**:

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /app

COPY pom.xml .
RUN mvn dependency:go-offline

COPY src ./src
RUN mvn clean package -DskipTests

# --- segundo estágio: imagem final, sem o Maven ---
FROM eclipse-temurin:21-jre

WORKDIR /app
COPY --from=build /app/target/financeiro-backend-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

- **Estágio 1 (`build`):** usa uma imagem com Maven, baixa as dependências e compila o `.jar`;
- **Estágio 2:** usa **apenas** a JRE (runtime) e copia o `.jar` — muito menor e sem ferramentas de build;
- `-DskipTests` → não roda os testes na imagem (rodaremos os testes no CI, Fase do CI);
- `ENTRYPOINT` → o comando executado quando o container inicia.

> O nome do `.jar` depende do `artifactId`/`version` do `pom.xml`. Confirme o nome real em `target/`.

### Passo 2 — Criar o Dockerfile do Front-end

O Next.js suporta o modo **standalone**: o build gera uma pasta com apenas o necessário para rodar com Node, sem node_modules inteira. Primeiro, habilite o modo no arquivo de configuração.

Adicione em **`frontend/next.config.mjs`**:

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'standalone'
};

export default nextConfig;
```

**`frontend/Dockerfile`**:

```dockerfile
FROM node:20-alpine AS build

WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY . .
ARG NEXT_PUBLIC_API_URL=/api
ENV NEXT_PUBLIC_API_URL=$NEXT_PUBLIC_API_URL
RUN npm run build

# --- segundo estágio: somente o runtime ---
FROM node:20-alpine AS run

WORKDIR /app
ENV NODE_ENV=production

COPY --from=build /app/.next/standalone ./
COPY --from=build /app/.next/static ./.next/static
COPY --from=build /app/public ./public

EXPOSE 3000
CMD ["node", "server.js"]
```

- `npm ci` instala exatamente as dependências do `package-lock.json` (reprodutível);
- `NEXT_PUBLIC_API_URL` é uma variável de **build**: o valor é gravado no código no momento do `npm run build`. Em produção usamos `/api` se o Front-end e a API ficarem na **mesma origem** (via proxy reverso), ou a URL completa da API se ficarem em origens diferentes;
- `output: 'standalone'` gera o `server.js` que executa o Next sem precisar das dependências de desenvolvimento;
- A imagem final é pequena e roda com `node server.js` na porta **3000**.

### Passo 3 — Criar o docker-compose.yml

**`docker-compose.yml`** (na raiz do projeto):

```yaml
services:
  db:
    image: postgres:16-alpine
    container_name: financeiro-db
    environment:
      POSTGRES_DB: gestao_financeira
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - db-data:/var/lib/postgresql/data
      - ./database/02-criar-tabelas.sql:/docker-entrypoint-initdb.d/02-criar-tabelas.sql:ro
      - ./database/03-inserts.sql:/docker-entrypoint-initdb.d/03-inserts.sql:ro
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d gestao_financeira"]
      interval: 10s
      timeout: 5s
      retries: 5

  backend:
    build: ./backend
    container_name: financeiro-backend
    depends_on:
      db:
        condition: service_healthy
    environment:
      SPRING_PROFILES_ACTIVE: prod
      DB_HOST: db
      DB_PORT: 5432
      DB_NAME: gestao_financeira
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
      JWT_SECRET: ${JWT_SECRET}
    ports:
      - "8080:8080"

  frontend:
    build:
      context: ./frontend
      args:
        NEXT_PUBLIC_API_URL: http://localhost:8080/api
    container_name: financeiro-frontend
    depends_on:
      - backend
    ports:
      - "3000:3000"

volumes:
  db-data:
```

Explicações:

- **`db`:** imagem oficial do PostgreSQL 16; os scripts SQL da Fase 3 entram na pasta `docker-entrypoint-initdb.d` e **rodam automaticamente na primeira subida** (criam tabelas + inserts). O volume `db-data` garante que os dados **sobrevivam** a `docker compose down`;
- **`backend`:** usa o perfil `prod` (Fase 4) e recebe as configurações por **variáveis de ambiente** (do `.env`); `DB_HOST: db` = nome do serviço na rede do Compose;
- **`frontend`:** publica a porta 3000 e o `NEXT_PUBLIC_API_URL` é definido no build. Como o Back-end também expõe a porta 8080, o Front-end o acessa via CORS (que configuramos na Fase 4 e vamos parametrizar no Passo 8);
- **`depends_on ... service_healthy`:** o Back-end espera o health check do banco passar antes de iniciar;
- **`ports`:** é o "furo" para fora da rede interna (navegador → Front-end/Back-end).

### Passo 4 — Criar o .env do Compose

Crie **`.env.example`** (na raiz) com placeholders:

```text
DB_USER=postgres
DB_PASSWORD=troque_esta_senha
JWT_SECRET=troque_este_segredo
```

Copie para `.env` (está no `.gitignore`):

```bash
cp .env.example .env
```

Preencha com valores reais:

```bash
export DB_PASSWORD="$(openssl rand -base64 32)"
```

> **Regra de ouro:** o `.env` **nunca** vai para o GitHub. O `.env.example` com placeholders sim.

### Passo 5 — Subir a aplicação completa

```bash
docker compose build
docker compose up -d
```

- `build` → cria as imagens;
- `up -d` → inicia os containers em segundo plano (`-d` = detached).

Verifique os serviços:

```bash
docker compose ps
```

Acesse:

```text
Front-end: http://localhost:3000
Back-end:  http://localhost:8080/api/lancamentos
```

### Passo 6 — Logs e gerenciamento

```bash
# Logs de um serviço
docker compose logs backend
docker compose logs -f backend          # segue os logs em tempo real

# Derrubar tudo (sem apagar o volume do banco)
docker compose down

# Derrubar E apagar os dados do volume
docker compose down -v

# Recriar após mudar código
docker compose up -d --build
```

### Passo 7 — Production: perfil e segredos

O Back-end usa o perfil `prod` (`application-prod.properties` da Fase 4), que **exige** as variáveis:

```text
DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD, JWT_SECRET
```

Em produção:

- `JWT_SECRET` forte e **único** (`openssl rand -base64 64`);
- `DB_PASSWORD` forte;
- **Nunca** exponha o banco na internet: no Compose de produção, remova `ports` do `db` (só o Back-end, pela rede interna, deve acessá-lo);
- Banco de produção não deve usar os `inserts` de desenvolvimento — remova o `03-inserts.sql` do compose de produção.

### Passo 8 — Segurança e CORS em produção

**HTTPS e domínio:**

- Compre/aponte um **domínio** (ex.: `minhasfinancas.com.br`) para o IP do servidor;
- Use um proxy reverso com TLS na frente dos containers (Nginx ou **Caddy**, que gera HTTPS automaticamente com Let's Encrypt);
- Se o Front-end e a API ficarem na **mesma origem** (proxy reverso encaminhando `/` para o Next em 3000 e `/api` para o Back-end), o CORS deixa de ser um problema. Se ficarem em origens separadas, parametrize o `CorsConfig` da Fase 4 por variável de ambiente:

```java
@Value("${app.cors.allowed-origins:http://localhost:3000}")
private String allowedOrigins;
...
.allowedOrigins(allowedOrigins.split(","))
```

E no `application-prod.properties`:

```properties
app.cors.allowed-origins=${CORS_ALLOWED_ORIGINS:http://localhost:3000}
```

**Cuidados de segurança:**

- Só libere a porta 80/443 para fora; `8080` e `5432` ficam internos;
- `JWT_SECRET` e `DB_PASSWORD` **somente** no `.env` do servidor;
- `NEXT_PUBLIC_API_URL` em produção deve apontar para o domínio **público** da API (ou `/api` se houver proxy reverso na mesma origem);
- Faça **backup** do volume do banco (`docker compose exec db pg_dump ...`);
- Mantenha as imagens atualizadas.

### Passo 9 — Arquitetura de produção

Uma arquitetura possível (VPS única):

```text
Internet (porta 80/443)
      │
      ▼
┌───────────────────────────┐
│   Servidor (VPS)          │
│   Nginx/Caddy (proxy)     │  → /    → Next.js (3000)
│                           │  → /api → Back-end (8080)
│        │                  │
│        ▼                  │
│   Next.js (standalone)    │  → porta 3000 (interna)
│        │                  │
│        ▼                  │
│   Back-end Spring Boot    │  → porta 8080 (interna)
│        │                  │
│        ▼                  │
│   PostgreSQL              │  → porta 5432 (interna, com volume)
└───────────────────────────┘
```

Alternativa de plataformas (menos manutenção de servidor):

- **Front-end:** Vercel ou Netlify (build `npm run build`, aponta `NEXT_PUBLIC_API_URL` para o domínio do Back-end);
- **Back-end:** Render, Railway ou Fly.io (rodam a imagem Docker do Back-end);
- **Banco:** serviço gerenciado (Render Postgres, Railway Postgres, Neon, Supabase);
- Nesse cenário Front-end e Back-end ficam em **origens diferentes** → configure o `CORS` e o domínio corretamente.

### Passo 10 — CI/CD com GitHub Actions

Crie **`.github/workflows/ci.yml`**:

```yaml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  backend:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_DB: gestao_financeira_test
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
        ports: ['5432:5432']
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'

      - name: Aplicar schema no banco de teste
        run: |
          PGPASSWORD=postgres psql -h localhost -U postgres -d gestao_financeira_test \
            -f database/02-criar-tabelas.sql
          PGPASSWORD=postgres psql -h localhost -U postgres -d gestao_financeira_test \
            -f database/03-inserts.sql

      - name: Rodar testes do Back-end
        run: cd backend && mvn test
        env:
          DB_HOST: localhost
          DB_PORT: 5432
          DB_NAME: gestao_financeira_test
          DB_USER: postgres
          DB_PASSWORD: postgres
          JWT_SECRET: segredo_de_ci_com_pelo_menos_32_caracteres

  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Instalar dependências
        run: cd frontend && npm ci

      - name: Rodar testes do Front-end
        run: cd frontend && npm test

      - name: Build de produção
        run: cd frontend && npm run build
```

- O job `backend` sobe um **PostgreSQL de teste** como serviço do GitHub Actions, aplica o schema e roda `mvn test`;
- O job `frontend` instala, testa e gera o build;
- A cada `push` ou `pull request` para `main`, o CI roda automaticamente.

> **Deploy contínuo (CD):** você pode adicionar um passo de deploy (ex.: `docker compose up -d --build` via SSH, ou envio da imagem para um registry + deploy em Render/Railway). Isso exige **segredos** do GitHub (`Settings → Secrets and variables → Actions`), como a chave SSH do servidor.

## Como testar

```bash
# 1. Valide a sintaxe do compose
docker compose config

# 2. Suba tudo
docker compose up -d --build

# 3. Confirme que os 3 serviços estão saudáveis
docker compose ps

# 4. Teste a aplicação
curl http://localhost:3000/                                # Front-end (login)
curl http://localhost:8080/api/auth/login -X POST \        # fluxo completo
  -H "Content-Type: application/json" \
  -d '{"email":"teste@email.com","senha":"123456"}'

# 5. Veja os logs
docker compose logs -f backend
```

Se o banco já tinha dados de outra execução, limpe para recomeçar:

```bash
docker compose down -v
docker compose up -d --build
```

## Erros comuns

| Erro                                                         | Causa e solução                                                  |
| ------------------------------------------------------------ | ---------------------------------------------------------------- |
| `Bind for 0.0.0.0:3000 failed: port is already allocated` | Porta 3000 ocupada; pare o serviço ou troque a porta do frontend |
| `Connection refused` entre serviços                           | Confira os nomes de serviço no Compose (`db`, `backend`)         |
| `type "tipo_lancamento" does not exist`                       | O script `02-criar-tabelas.sql` não foi montado no initdb; verifique o `volumes` do `db` |
| `Unable to find image ... locally`                            | O Docker baixa a imagem na primeira vez — aguarde                |
| Build do backend falha por nome do `.jar`                     | Confira o nome real em `target/` e ajuste o `COPY`               |
| `localhost` não conecta da máquina host                       | No macOS, `localhost` funciona; em WSL use o IP do host          |
| Front-end 404 ao navegar para `/categorias`                   | No Next.js as rotas são por pasta; se estiver usando `output: 'standalone'`, verifique se `.next/static` e `public` foram copiados no segundo estágio |
| Health check marcando banco como `unhealthy`                  | Senha/usuário do `.env` diferente do esperado                    |

## Boas práticas

- **Multi-estágio** mantém as imagens pequenas (JRE em vez de JDK, Nginx em vez de Node);
- **Variáveis de ambiente** para tudo que muda por ambiente; `.env.example` com placeholders;
- **Volume apenas onde há estado** (banco); serviços sem estado sobem/destroem sem perda;
- **Health checks** para ordenar a inicialização;
- Em produção, banco **não exposto** na internet e **sem dados de exemplo**;
- Use **HTTPS** sempre (certificado válido, não autossinado) para proteger senhas e tokens;
- **CI verde antes de merge**; segredos de deploy guardados nos Secrets do GitHub;
- Backups periódicos do banco de produção.

## Critérios de conclusão

Ao finalizar esta fase, eu devo conseguir:

- [ ] Explicar imagem, container, volume e network;
- [ ] Explicar por que o Dockerfile do backend tem dois estágios;
- [ ] Explicar por que o Front-end Next.js usa o modo `standalone`;
- [ ] Escrever um `docker-compose.yml` com os 3 serviços;
- [ ] Explicar o papel do volume do banco e do health check;
- [ ] Subir a aplicação inteira com um comando;
- [ ] Ler logs e gerenciar containers;
- [ ] Explicar como o CI roda os testes em cada push;
- [ ] Descrever uma arquitetura de produção com HTTPS e domínio;
- [ ] Explicar os cuidados de segurança em produção.

## Checklist

- [ ] `backend/Dockerfile` criado;
- [ ] `frontend/Dockerfile` criado e `next.config.mjs` com `output: 'standalone'`;
- [ ] `docker-compose.yml` criado (db, backend, frontend);
- [ ] `.env.example` na raiz criado e `.env` preenchido;
- [ ] `docker compose up -d --build` sobe os 3 serviços;
- [ ] Aplicação acessível em `http://localhost:3000`;
- [ ] `docker compose ps` mostra serviços saudáveis;
- [ ] Logs verificados (`docker compose logs backend`);
- [ ] `.github/workflows/ci.yml` criado e CI verde no GitHub;
- [ ] Estratégia de deploy (VPS ou plataforma) escolhida e documentada no README;
- [ ] Checklist marcado no `PROGRESSO.md`.

---

## Fim das 12 fases

Parabéns! Você percorreu o desenvolvimento completo de um sistema Full Stack:

```text
Planejamento → Ambiente → Banco → Back-end → CRUD → Front-end
→ Integração → Autenticação → Regras de Negócio → Dashboard
→ Testes → Docker e Deploy
```

Atualize o `README.md` e o `PROGRESSO.md` com o resultado final e as próximas melhorias (refresh token, relatórios, gráficos avançados, etc.).

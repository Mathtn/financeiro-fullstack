# Fase 2 — Configuração do Ambiente

> **Objetivo:** instalar e configurar todas as ferramentas necessárias para desenvolver o Sistema de Gestão Financeira, e verificar que tudo funciona antes de escrever código.

---

## Objetivo

Ao final desta fase seu computador estará pronto para desenvolver o Back-end (Java + Spring Boot), o Front-end (React + TypeScript) e trabalhar com o banco de dados (PostgreSQL) e versionamento (Git/GitHub). Faremos tudo passo a passo, com os comandos no terminal.

## O que vamos aprender

- O que é JDK, Node.js, npm, Maven e por que usamos cada um;
- Como instalar e **verificar** cada ferramenta;
- Como criar o projeto Spring Boot com o Spring Initializr;
- Como criar o projeto Next.js;
- Como configurar Git e conectar ao GitHub;
- Como usar variáveis de ambiente para guardar segredos com segurança.

## Pré-requisitos

- Fase 1 concluída (entender o objetivo do projeto);
- Acesso de administrador ao computador para instalar programas;
- Conta no [GitHub](https://github.com).

## Conceitos

### O que é JDK?

JDK (**Java Development Kit**) é o conjunto de ferramentas para **desenvolver** e **executar** programas Java. Ele inclui:

- `javac` — o compilador (transforma código `.java` em `.class`);
- `java` — a máquina virtual (executa o programa);
- bibliotecas padrão da linguagem.

Vamos usar o **JDK 21 (LTS)** — versão de suporte de longo prazo, compatível com Spring Boot 4.

### O que é Node.js e npm?

- **Node.js** é um ambiente que executa JavaScript fora do navegador. Ele roda o servidor de desenvolvimento e o build do Next.js.
- **npm** (Node Package Manager) é o gerenciador de pacotes do Node: instala bibliotecas JavaScript a partir do comando `npm install`.

### O que é Maven?

Maven é uma ferramenta de build e gerenciamento de dependências para Java. O arquivo `pom.xml` declara quais bibliotecas o projeto usa, e o Maven baixa, compila e empacota tudo. Também usamos o **Maven Wrapper** (`mvnw`), que permite rodar o Maven sem instalá-lo globalmente.

### O que é o Spring Initializr?

É um site ([start.spring.io](https://start.spring.io)) que gera a estrutura inicial de um projeto Spring Boot. Você escolhe as dependências (Spring Web, JPA, PostgreSQL, etc.) e baixa um `.zip` pronto.

### O que são variáveis de ambiente?

São valores externos ao código (senha do banco, chave de API) injetados na aplicação em tempo de execução. Usá-las evita **commitar segredos no Git**. No Front-end, variáveis que começam com `NEXT_PUBLIC_` (ex.: `NEXT_PUBLIC_API_URL`) ficam em um arquivo `.env` e são acessíveis no código.

---

## Estrutura

Criaremos esta organização:

```text
financeiro-fullstack/
├── backend/                  → projeto Spring Boot (Fase 2, 4, 5)
├── frontend/                 → projeto React (Fase 2, 6)
├── database/                 → scripts SQL (Fase 3)
├── docs/                     → esta documentação
├── .gitignore
└── README.md
```

## Passo a passo

### Passo 1 — Instalar o JDK (Java 21)

**macOS (Homebrew):**

```bash
brew install openjdk@21
```

Para o sistema reconhecer o Java, configure o `JAVA_HOME` adicionando no `~/.zshrc` (ou `~/.bash_profile`):

```bash
export JAVA_HOME=/usr/local/opt/openjdk@21
export PATH="$JAVA_HOME/bin:$PATH"
```

Depois recarregue:

```bash
source ~/.zshrc
```

**Windows:** baixe o instalador do [Adoptium (Temurin 21)](https://adoptium.net) e marque a opção *"Set JAVA_HOME variable"* durante a instalação.

**Linux (Debian/Ubuntu):**

```bash
sudo apt update
sudo apt install openjdk-21-jdk
```

### Passo 2 — Verificar o Java

```bash
java -version
javac -version
echo $JAVA_HOME
```

Saída esperada:

```text
openjdk version "21.0.x" ...
javac 21.0.x ...
/.../openjdk@21 (seu caminho do JDK)
```

> **Erro comum:** `command not found: java` → o Java não está no `PATH`. Verifique a configuração do `JAVA_HOME` no Passo 1 e recarregue o terminal.

### Passo 3 — Instalar o Node.js e npm

Instale a versão **LTS** (recomendada para estabilidade):

- **Site oficial:** https://nodejs.org (versão LTS);
- **macOS/Linux:** `brew install node` (ou o instalador do site);
- **Windows:** instalador `.msi` do site oficial.

Verifique:

```bash
node -v
npm -v
```

Saída esperada (versões podem variar):

```text
v20.x.x
10.x.x
```

### Passo 4 — Instalar o PostgreSQL e o pgAdmin

**macOS (Homebrew):**

```bash
brew install postgresql@16
brew install --cask pgadmin4
brew services start postgresql@16
```

**Windows/Linux:** use o instalador do site oficial: https://www.postgresql.org/download/

O instalador pedirá a **senha do usuário `postgres`** — guarde-a, vamos usá-la neste projeto (somente em arquivos locais).

Verifique:

```bash
psql --version
```

Acesse o servidor com a senha definida na instalação:

```bash
psql -U postgres -h localhost
```

> No macOS com Homebrew, o usuário padrão pode ser o nome do seu usuário do sistema; se `psql -U postgres` falhar, tente apenas `psql`.

### Passo 5 — Instalar o Git e conectar ao GitHub

Verifique:

```bash
git --version
```

Configure seu nome e e-mail (o e-mail deve ser o mesmo da conta GitHub):

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
```

Crie o repositório em [github.com/new](https://github.com/new) com o nome `financeiro-fullstack` (público ou privado). Depois conecte o projeto local (executado dentro da pasta do projeto):

```bash
git init
git remote add origin https://github.com/SEU_USUARIO/financeiro-fullstack.git
git remote -v
```

> **Erro comum:** `git push` pedindo senha → no GitHub, autentique via **token** (Settings → Developer settings → Personal access tokens) ou via **GitHub CLI** (`brew install gh` e `gh auth login`).

### Passo 6 — Instalar o Docker (opcional nesta fase)

O Docker será usado a fundo na Fase 12, mas pode ser instalado já:

- Baixe o **Docker Desktop**: https://www.docker.com/products/docker-desktop/

Verifique:

```bash
docker --version
docker compose version
```

### Passo 7 — Instalar o VS Code e extensões

Baixe o [VS Code](https://code.visualstudio.com).

Extensões recomendadas (Menu lateral → Extensões):

| Extensão                     | Para quê                             |
| ---------------------------- | ------------------------------------ |
| Extension Pack for Java      | Desenvolver Java no VS Code          |
| Spring Boot Extension Pack   | Suporte a projetos Spring Boot       |
| Prettier                     | Formatação de código                 |
| ESLint                       | Padrões de código no Front-end       |
| Thunder Client (opcional)    | Testar a API sem sair do VS Code     |
| Docker                       | Gerenciar containers                 |
| Portuguese (BR)              | Interface em português (opcional)    |

> Para Java, o **IntelliJ IDEA Community** também é excelente (alternativa ao VS Code). Use o que preferir.

### Passo 8 — Instalar o Postman (opcional)

O Postman serve para testar a API manualmente (métodos GET/POST/PUT/DELETE). Baixe em https://www.postman.com/downloads/. Também usaremos o Thunder Client (VS Code) nesta documentação.

### Passo 9 — Criar o banco de dados

O banco do projeto se chama `gestao_financeira`. Crie-o agora (as tabelas serão criadas na Fase 3):

```bash
psql -U postgres -h localhost
```

Dentro do `psql`:

```sql
CREATE DATABASE gestao_financeira;
```

Verifique e saia:

```sql
\l
\q
```

O comando `\l` lista os bancos; `gestao_financeira` deve aparecer.

### Passo 10 — Criar o projeto Spring Boot

1. Acesse https://start.spring.io;
2. Preencha:

```text
Project: Maven
Language: Java
Spring Boot: 4.1.0 (estável)
Group: com.financeiro
Artifact: financeiro-backend
Name: FinanceiroApplication
Packaging: Jar
Java: 21
```

3. Dependências (por enquanto):

```text
Spring Web
Spring Data JPA
PostgreSQL Driver
Validation
```

> **Atenção:** **não** inclua `Spring Security` agora. Quando adicionada sem configuração, ela protege todas as rotas e exige uma senha gerada automaticamente, o que atrapalharia os testes das Fases 4 a 7. Adicionaremos `spring-boot-starter-security` manualmente no `pom.xml` na **Fase 8**.

4. Clique em **GENERATE** e extraia o `.zip` para a pasta `backend/` do projeto.

5. Verifique a estrutura gerada:

```text
backend/
├── src/main/java/com/financeiro/
│   ├── FinanceiroApplication.java
│   └── ...
├── src/main/resources/
│   └── application.properties
├── src/test/java/...
└── pom.xml
```

6. Rode para testar:

```bash
cd backend
./mvnw spring-boot:run
```

O console deve terminar com `Started FinanceiroApplication`. Para parar: `Ctrl + C`.

> Como ainda não há configuração de banco, o app pode iniciar mas falhar ao conectar no PostgreSQL. Isso será resolvido na Fase 4. Para este teste, basta o Maven baixar as dependências e compilar.

### Passo 11 — Criar o projeto Next.js

**Next.js** é o framework React mais usado para aplicações web: ele já inclui **rotas** (por pastas), build otimizado e servidor de desenvolvimento. Execute dentro da pasta do projeto:

```bash
npx create-next-app@latest frontend --typescript --eslint --app --src-dir --import-alias "@/*" --no-tailwind --use-npm
```

Cada flag tem um papel:

- `--typescript` → projeto com TypeScript;
- `--eslint` → padrões de código;
- `--app` → usa o **App Router** (roteamento por pastas);
- `--src-dir` → código dentro de `src/`;
- `--import-alias "@/*"` → importações curtas tipo `@/components/...`;
- `--no-tailwind` → vamos usar CSS próprio;
- `--use-npm` → usa o npm (não pnpm/yarn).

Depois:

```bash
cd frontend
npm install
npm run dev
```

O terminal mostrará algo como:

```text
Local: http://localhost:3000
```

Abra `http://localhost:3000` no navegador — você verá a página inicial do Next.js.

> **Erro comum:** se o `create-next-app` perguntar "Ok to proceed?" → confirme com `y`. Se já existir a pasta `frontend/` vazia, crie o projeto **dentro** dela (no caso, de um subdiretório ou removendo a pasta vazia primeiro).

### Passo 12 — Criar o `.gitignore` e variáveis de ambiente

Crie o arquivo `.gitignore` na raiz do projeto:

```text
node_modules/
dist/
target/
.env
.env.local
.idea/
.vscode/
.DS_Store
```

**No Back-end**, crie `backend/.env.example` com as variáveis que usaremos (nunca commite valores reais):

```text
DB_HOST=localhost
DB_PORT=5432
DB_NAME=gestao_financeira
DB_USER=postgres
DB_PASSWORD=troque_esta_senha
JWT_SECRET=troque_este_segredo
```

**No Front-end**, crie `frontend/.env.example`:

```text
NEXT_PUBLIC_API_URL=http://localhost:8080/api
```

Na Fase 4 aprenderemos a ler essas variáveis no Spring Boot; na Fase 7, no Next.js.

### Passo 13 — Primeiro commit

Dentro da raiz do projeto:

```bash
git status
git add .
git commit -m "chore: prepara estrutura inicial do projeto"
git push -u origin main
```

O código estará agora no GitHub.

## Como testar

Rode este "checklist vivo" no terminal e confirme que todos retornam versões:

```bash
java -version
javac -version
mvn -version        # ou ./mvnw -version dentro de backend/
node -v
npm -v
psql --version
git --version
docker --version
docker compose version
```

Teste funcional final:

```bash
cd backend && ./mvnw spring-boot:run     # inicia a API (Ctrl+C para parar)
cd frontend && npm run dev               # inicia a interface em :3000
```

## Erros comuns

| Erro                                      | Causa e solução                                                    |
| ----------------------------------------- | ------------------------------------------------------------------ |
| `command not found: java`                 | Java não está no `PATH`; ajuste `JAVA_HOME` (Passo 1)              |
| `java.lang.UnsupportedClassVersionError`  | Versão do JDK incompatível com o Spring Boot; use Java 21          |
| `Port 5432 already in use`                | Outro PostgreSQL em execução; pare o antigo ou mude a porta        |
| `port already in use` (3000)              | Feche o servidor antigo ou rode `npm run dev -- -p 3001`          |
| `git push` pedindo senha/token            | Autentique com token pessoal ou GitHub CLI                         |
| `npm install` com erros de rede           | Verifique conexão; rode `npm install` novamente                   |
| `Failed to determine a suitable driver`   | Falta a dependência `postgresql` no `pom.xml`                      |
| `create: command not found` (npm)         | npm desatualizado; rode `npm install -g npm`                       |

## Boas práticas

- **Nunca commite `.env` nem senhas reais** — sempre use `.env.example` com placeholders;
- Prefira **versões LTS** (Java 21, Node LTS) para estabilidade;
- Mantenha **commits pequenos** com mensagens descritivas (`feat:`, `fix:`, `chore:`);
- Teste cada ferramenta assim que instalar, em vez de deixar tudo para o final;
- Use **o mesmo e-mail** no Git e no GitHub para o histórico ficar correto;
- Atualize o `PROGRESSO.md` ao terminar a fase.

## Critérios de conclusão

Ao finalizar esta fase, eu devo conseguir:

- [ ] Explicar o que é JDK, Node.js, npm e Maven;
- [ ] Verificar a versão de cada ferramenta com um comando;
- [ ] Criar um banco PostgreSQL chamado `gestao_financeira`;
- [ ] Criar um projeto Spring Boot pelo Spring Initializr;
- [ ] Rodar o Spring Boot localmente;
- [ ] Criar um projeto Next.js + TypeScript;
- [ ] Rodar o Front-end localmente em `http://localhost:3000`;
- [ ] Inicializar o Git e conectar ao GitHub;
- [ ] Criar `.env.example` no Back-end e no Front-end;
- [ ] Explicar por que segredos não podem ir para o GitHub.

## Checklist

- [ ] JDK 21 instalado e verificado (`java -version`);
- [ ] `JAVA_HOME` configurado;
- [ ] Node.js LTS instalado e verificado (`node -v`);
- [ ] npm instalado e verificado (`npm -v`);
- [ ] PostgreSQL instalado e verificado (`psql --version`);
- [ ] pgAdmin instalado;
- [ ] Banco `gestao_financeira` criado;
- [ ] Git instalado e configurado (nome + e-mail);
- [ ] Repositório GitHub criado e conectado;
- [ ] Docker instalado (opcional nesta fase);
- [ ] VS Code instalado com extensões;
- [ ] Postman ou Thunder Client instalado;
- [ ] Projeto Spring Boot criado em `backend/`;
- [ ] Projeto Next.js criado em `frontend/`;
- [ ] `.gitignore` criado;
- [ ] `.env.example` criado no Back-end e no Front-end;
- [ ] Primeiro commit enviado ao GitHub;
- [ ] Checklist marcado no `PROGRESSO.md`.

---

**Próxima fase:** [03-banco-de-dados.md](03-banco-de-dados.md) — vamos modelar e criar as tabelas do PostgreSQL.

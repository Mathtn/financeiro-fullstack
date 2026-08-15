# Fase 11 — Testes

> **Objetivo:** garantir a qualidade do sistema escrevendo testes automatizados no Back-end (JUnit, Mockito, MockMvc) e no Front-end (Vitest, Testing Library).

---

## Objetivo

Até aqui testamos tudo manualmente (curl, navegador). Nesta fase automatizamos isso: testes que rodam com um comando e **comprovam** que o sistema se comporta como esperado — e que continuarão funcionando quando fizermos mudanças. Vamos escrever testes **unitários**, de **camadas** (Controller) e de **integração** no Back-end, e testes de **componentes** e **formulários** no Front-end.

## O que vamos aprender

- O que são testes unitários, de integração e a "pirâmide de testes";
- JUnit 5 (framework de testes Java) e **Mockito** (criação de mocks);
- Testar **Services** com dependências mockadas;
- Testar **Controllers** com **MockMvc** (simula requisições HTTP);
- Testar o **fluxo completo** (registro → login → CRUD) com integração;
- Vitest + **React Testing Library** para componentes e formulários;
- **O que** testar e **por quê** (prioridade nos testes que dão mais retorno).

## Pré-requisitos

- Fases 4 a 10 concluídas;
- Back-end com PostgreSQL rodando (os testes de integração usam banco real).

## Conceitos

### A pirâmide de testes

```text
          ▲   Testes de integração
        ▲ ▲ ▲   (fluxo completo, mais lentos, poucos)
      ▲ ▲ ▲ ▲ ▲
    ▲ ▲ ▲ ▲ ▲ ▲ ▲   Testes unitários
  ▲ ▲ ▲ ▲ ▲ ▲ ▲ ▲ ▲  (rápidos, muitos)
```

- **Unitário:** testa uma **unidade** isolada (uma classe), com dependências **mockadas** (falsas). Rápido e barato;
- **Integração:** testa várias partes **juntas** (API + banco, componentes + serviços). Mais lentos, menos numerosos;
- Regra prática: **muitos unitários, poucos de integração**.

### O que testar com prioridade?

1. **Regras de negócio** (Service) — são onde os bugs custam mais caro;
2. **Validação** (Controller/DTO) — 400 para entradas inválidas;
3. **Isolamento de dados** — usuário B não acessa dados de A;
4. **Fluxos críticos** — registro/login/CRUD ponta a ponta;
5. **Componentes** com interação (formulários).

Não precisamos testar tudo: testar `getters/setters` ou a página inicial de exemplo do framework tem retorno quase nulo.

### O que é Mockito?

Mockito cria **mocks**: objetos falsos de dependências que respondem como você programar. Assim testamos o `LancamentoService` **sem** precisar de banco — o `LancamentoRepository` mockado devolve o que definimos.

---

## Estrutura

**Back-end:**

```text
backend/src/test/java/com/financeiro/
├── service/LancamentoServiceTest.java     ← unitário (Service + Mockito)
├── controller/LancamentoControllerTest.java ← camada (MockMvc)
└── integration/FluxoIntegracaoTest.java   ← integração (API + banco + security)

backend/src/test/resources/application-test.properties  ← banco de teste
backend/pom.xml                            ← + spring-security-test
```

**Front-end:**

```text
frontend/
├── vitest.config.ts                       ← configurar o Vitest
└── src/
    ├── test/setup.ts                      ← configuração do Vitest
    ├── utils/format.test.ts
    ├── components/CategoriaForm.test.tsx
    ├── components/LancamentoForm.test.tsx
    └── components/CategoriaTable.test.tsx
```

## Passo a passo

## PARTE A — Back-end

### Passo 1 — Dependências de teste

O `spring-boot-starter-test` já vem com o projeto (JUnit 5, Mockito, AssertJ, MockMvc). Para testar segurança (usar `@WithMockUser`), adicione no **`backend/pom.xml`**:

```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>
```

### Passo 2 — Banco de teste

Nossos testes de integração usam o PostgreSQL (o enum `tipo_lancamento` é específico do PostgreSQL — H2 não funcionaria). Crie o banco de teste e aplique os scripts da Fase 3 (com a coluna `role`):

```bash
psql -U postgres -h localhost -c "CREATE DATABASE gestao_financeira_test;"
psql -U postgres -h localhost -d gestao_financeira_test -f database/02-criar-tabelas.sql
```

Crie **`backend/src/test/resources/application-test.properties`**:

```properties
spring.datasource.url=jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/gestao_financeira_test
spring.datasource.username=${DB_USER:postgres}
spring.datasource.password=${DB_PASSWORD:postgres}
spring.jpa.hibernate.ddl-auto=none
spring.jpa.show-sql=false
app.jwt.secret=${JWT_SECRET:segredo_de_teste_com_pelo_menos_32_caracteres!}
app.jwt.expiration=3600000
```

### Passo 3 — Teste unitário do Service (regras de negócio)

**`backend/src/test/java/com/financeiro/service/LancamentoServiceTest.java`**:

```java
package com.financeiro.service;

import com.financeiro.dto.LancamentoRequestDTO;
import com.financeiro.entity.Categoria;
import com.financeiro.entity.Lancamento;
import com.financeiro.entity.TipoLancamento;
import com.financeiro.entity.Usuario;
import com.financeiro.exception.RegraDeNegocioException;
import com.financeiro.exception.ResourceNotFoundException;
import com.financeiro.repository.CategoriaRepository;
import com.financeiro.repository.LancamentoRepository;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.context.SecurityContextHolder;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.List;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class LancamentoServiceTest {

    @Mock
    private LancamentoRepository lancamentoRepository;

    @Mock
    private CategoriaRepository categoriaRepository;

    private LancamentoService service;

    private Usuario usuario;

    @BeforeEach
    void setUp() {
        service = new LancamentoService(lancamentoRepository, categoriaRepository);

        usuario = new Usuario("Ana", "ana@email.com", "hash");
        usuario.setId(1L);

        var authentication = new UsernamePasswordAuthenticationToken(
                usuario,
                null,
                List.of(new SimpleGrantedAuthority("ROLE_USER"))
        );
        SecurityContextHolder.getContext().setAuthentication(authentication);
    }

    @AfterEach
    void tearDown() {
        SecurityContextHolder.clearContext();
    }

    @Test
    void deveListarApenasOsLancamentosDoUsuarioAutenticado() {
        when(lancamentoRepository.findByUsuarioIdOrderByDataDesc(1L))
                .thenReturn(List.of(new Lancamento()));

        assertEquals(1, service.listar().size());

        verify(lancamentoRepository).findByUsuarioIdOrderByDataDesc(1L);
        verify(lancamentoRepository, never()).findAll();
    }

    @Test
    void deveLancar404QuandoLancamentoNaoPertenceAoUsuario() {
        when(lancamentoRepository.findByIdAndUsuarioId(99L, 1L)).thenReturn(Optional.empty());

        assertThrows(ResourceNotFoundException.class, () -> service.buscar(99L));
    }

    @Test
    void deveRejeitarCategoriaIncompativelComOTipo() {
        Categoria categoriaReceita = new Categoria("Salário", TipoLancamento.RECEITA);
        when(categoriaRepository.findById(1L)).thenReturn(Optional.of(categoriaReceita));

        LancamentoRequestDTO dto = new LancamentoRequestDTO();
        dto.setDescricao("Teste");
        dto.setValor(BigDecimal.TEN);
        dto.setTipo(TipoLancamento.DESPESA);   // categoria é RECEITA
        dto.setData(LocalDate.of(2026, 2, 1));
        dto.setCategoriaId(1L);

        assertThrows(RegraDeNegocioException.class, () -> service.criar(dto));
    }

    @Test
    void deveRejeitarValorMenorOuIgualAZero() {
        Categoria categoriaDespesa = new Categoria("Alimentação", TipoLancamento.DESPESA);
        when(categoriaRepository.findById(1L)).thenReturn(Optional.of(categoriaDespesa));

        LancamentoRequestDTO dto = new LancamentoRequestDTO();
        dto.setDescricao("Mercado");
        dto.setValor(BigDecimal.ZERO);          // inválido
        dto.setTipo(TipoLancamento.DESPESA);
        dto.setData(LocalDate.of(2026, 2, 1));
        dto.setCategoriaId(1L);

        assertThrows(RegraDeNegocioException.class, () -> service.criar(dto));
    }
}
```

O que está sendo testado (e por quê):

- **`@Mock`** → cria as dependências falsas; **`@ExtendWith(MockitoExtension.class)`** ativa o Mockito no JUnit 5;
- **`setUp`** → coloca um usuário autenticado no `SecurityContext`, porque o Service lê o usuário via `SecurityUtils` (Fase 9);
- **`verify`** → confirma que o método certo do repository foi chamado (e que `findAll()` **não** foi);
- **`assertThrows`** → prova que as regras de negócio falham quando devem.

### Passo 4 — Teste do Controller (camada HTTP)

**`backend/src/test/java/com/financeiro/controller/LancamentoControllerTest.java`**:

```java
package com.financeiro.controller;

import com.financeiro.dto.LancamentoRequestDTO;
import com.financeiro.entity.Lancamento;
import com.financeiro.exception.ResourceNotFoundException;
import com.financeiro.service.LancamentoService;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

import java.math.BigDecimal;
import java.time.LocalDate;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@WebMvcTest(LancamentoController.class)
@AutoConfigureMockMvc(addFilters = false)
class LancamentoControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @MockitoBean
    private LancamentoService service;

    @Test
    void deveRetornar201AoCriarLancamentoValido() throws Exception {
        when(service.criar(any(LancamentoRequestDTO.class))).thenReturn(new Lancamento());

        mockMvc.perform(post("/api/lancamentos")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(lancamentoValido())))
                .andExpect(status().isCreated());
    }

    @Test
    void deveRetornar400QuandoValorForInvalido() throws Exception {
        String corpo = """
                {
                  "descricao": "Mercado",
                  "valor": 0,
                  "tipo": "DESPESA",
                  "data": "2026-02-01",
                  "categoriaId": 1
                }
                """;

        mockMvc.perform(post("/api/lancamentos")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(corpo))
                .andExpect(status().isBadRequest());
    }

    @Test
    void deveRetornar404QuandoLancamentoNaoExiste() throws Exception {
        when(service.buscar(999L))
                .thenThrow(new ResourceNotFoundException("Lançamento não encontrado"));

        mockMvc.perform(org.springframework.test.web.servlet.request.MockMvcRequestBuilders
                        .get("/api/lancamentos/999"))
                .andExpect(status().isNotFound());
    }

    private LancamentoRequestDTO lancamentoValido() {
        LancamentoRequestDTO dto = new LancamentoRequestDTO();
        dto.setDescricao("Mercado");
        dto.setValor(BigDecimal.valueOf(350));
        dto.setTipo(com.financeiro.entity.TipoLancamento.DESPESA);
        dto.setData(LocalDate.of(2026, 2, 1));
        dto.setCategoriaId(1L);
        return dto;
    }
}
```

- **`@WebMvcTest(LancamentoController.class)`** → carrega **apenas** o Controller (rápido), com o Service **mockado** (`@MockitoBean`);
- **`addFilters = false`** → desativa o filtro JWT: testamos o mapeamento/validação do Controller em isolamento (a segurança é testada no passo 5);
- `status().isCreated()` / `isBadRequest()` / `isNotFound()` → verificam os status HTTP.

### Passo 5 — Teste de integração (fluxo completo)

**`backend/src/test/java/com/financeiro/integration/FluxoIntegracaoTest.java`**:

```java
package com.financeiro.integration;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.MvcResult;

import static org.assertj.core.api.Assertions.assertThat;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
class FluxoIntegracaoTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @Test
    void usuarioSohAcessaSeusPropriosLancamentos() throws Exception {
        String tokenA = registrarElogar("Ana", "ana@email.com");
        String tokenB = registrarElogar("Bruno", "bruno@email.com");

        // Ana cria um lançamento (o corpo NÃO tem usuarioId)
        MvcResult criado = mockMvc.perform(post("/api/lancamentos")
                        .header("Authorization", "Bearer " + tokenA)
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {
                                  "descricao": "Salário Ana",
                                  "valor": 3000,
                                  "tipo": "RECEITA",
                                  "data": "2026-01-05",
                                  "categoriaId": 1
                                }
                                """))
                .andExpect(status().isCreated())
                .andReturn();

        JsonNode body = objectMapper.readTree(criado.getResponse().getContentAsString());
        long idLancamento = body.get("id").asLong();

        // Bruno NÃO vê o lançamento de Ana
        mockMvc.perform(get("/api/lancamentos/" + idLancamento)
                        .header("Authorization", "Bearer " + tokenB))
                .andExpect(status().isNotFound());

        // Bruno não consegue excluir o lançamento de Ana
        mockMvc.perform(delete("/api/lancamentos/" + idLancamento)
                        .header("Authorization", "Bearer " + tokenB))
                .andExpect(status().isNotFound());

        // Sem token, a rota é protegida
        mockMvc.perform(get("/api/lancamentos"))
                .andExpect(status().isUnauthorized());
    }

    private String registrarElogar(String nome, String email) throws Exception {
        mockMvc.perform(post("/api/auth/registrar")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                { "nome": "%s", "email": "%s", "senha": "123456" }
                                """.formatted(nome, email)))
                .andExpect(status().isCreated());

        MvcResult login = mockMvc.perform(post("/api/auth/login")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                { "email": "%s", "senha": "123456" }
                                """.formatted(email)))
                .andExpect(status().isOk())
                .andReturn();

        JsonNode body = objectMapper.readTree(login.getResponse().getContentAsString());
        assertThat(body.has("token")).isTrue();
        return body.get("token").asText();
    }
}
```

Este é o teste **mais valioso**: exercita o sistema real (Spring Boot + Security + JWT + PostgreSQL) de ponta a ponta, provando a regra de isolamento da Fase 9.

> **Atenção:** o teste grava dados no banco `gestao_financeira_test`. Rode no banco de teste (perfil `test`), nunca no de desenvolvimento sem necessidade.

### Passo 6 — Rodar os testes do Back-end

```bash
cd backend
export JWT_SECRET="$(openssl rand -base64 64)"
./mvnw test
```

Resultado esperado: `BUILD SUCCESS` com todos os testes verdes.

---

## PARTE B — Front-end

### Passo 7 — Instalar as ferramentas de teste

```bash
cd frontend
npm install -D vitest @testing-library/react @testing-library/user-event @testing-library/jest-dom jsdom
```

- **Vitest** → runner de testes (mesma linguagem do ecossistema React/Next);
- **Testing Library** → renderiza componentes e interage como um usuário;
- **user-event** → simula cliques/digitação de forma realista;
- **jest-dom** → matchers como `toBeInTheDocument()`;
- **jsdom** → simula um navegador no Node (necessário para DOM).

### Passo 8 — Configurar o Vitest

O Vitest precisa de um arquivo de configuração separado (não mexemos no `next.config`). Crie **`frontend/vitest.config.ts`**:

```ts
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts'
  }
});
```

- O `@vitejs/plugin-react` aqui é usado **só pelos testes** (para transformar JSX); o build de produção continua sendo do Next.js;
- Testamos **componentes cliente** (com `'use client'` e hooks) — recurso de servidor do Next.js não entra nesses testes.

Crie **`frontend/src/test/setup.ts`**:

```ts
import '@testing-library/jest-dom';
```

Adicione o script no **`frontend/package.json`**:

```json
"scripts": {
  "test": "vitest",
  "test:watch": "vitest --watch"
}
```

### Passo 9 — Teste de utilitário (unitário)

**`frontend/src/utils/format.test.ts`**:

```ts
import { describe, expect, it } from 'vitest';
import { formatCurrency, formatDate } from './format';

describe('formatCurrency', () => {
  it('formata número como moeda brasileira', () => {
    expect(formatCurrency(1000.5)).toBe('R$ 1.000,50');
  });
});

describe('formatDate', () => {
  it('converte ISO para dd/mm/aaaa', () => {
    expect(formatDate('2026-02-01')).toBe('01/02/2026');
  });
});
```

### Passo 10 — Teste de formulário (componente)

**`frontend/src/components/CategoriaForm.test.tsx`**:

```tsx
import { describe, expect, it, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { CategoriaForm } from './CategoriaForm';

describe('CategoriaForm', () => {
  it('envia nome e tipo ao submeter o formulário', async () => {
    const user = userEvent.setup();
    const onSubmit = vi.fn();

    render(<CategoriaForm onSubmit={onSubmit} />);

    await user.type(screen.getByLabelText('Nome'), 'Saúde');
    await user.click(screen.getByRole('button', { name: 'Criar' }));

    expect(onSubmit).toHaveBeenCalledWith({ nome: 'Saúde', tipo: 'DESPESA' });
  });
});
```

O teste usa a tela **como um usuário**: digita no campo, clica no botão e confirma os dados enviados (`vi.fn()` captura o que foi chamado).

### Passo 11 — Teste de filtro no formulário de lançamentos

**`frontend/src/components/LancamentoForm.test.tsx`**:

```tsx
import { describe, expect, it, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import { LancamentoForm } from './LancamentoForm';
import type { Categoria } from '../types/categoria';

const categorias: Categoria[] = [
  { id: 1, nome: 'Salário', tipo: 'RECEITA' },
  { id: 2, nome: 'Alimentação', tipo: 'DESPESA' }
];

describe('LancamentoForm', () => {
  it('mostra apenas categorias do tipo selecionado (DESPESA)', () => {
    render(<LancamentoForm categorias={categorias} onSubmit={vi.fn()} />);

    expect(screen.getByText('Alimentação')).toBeInTheDocument();
    expect(screen.queryByText('Salário')).not.toBeInTheDocument();
  });
});
```

Este teste garante que a regra "categoria compatível" já aparece na **UX** (Fase 9).

### Passo 12 — Teste de tabela (interação)

**`frontend/src/components/CategoriaTable.test.tsx`**:

```tsx
import { describe, expect, it, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { CategoriaTable } from './CategoriaTable';
import type { Categoria } from '../types/categoria';

describe('CategoriaTable', () => {
  it('chama onDelete ao clicar em excluir', async () => {
    const user = userEvent.setup();
    const onDelete = vi.fn();
    const categorias: Categoria[] = [{ id: 1, nome: 'Salário', tipo: 'RECEITA' }];

    render(<CategoriaTable categorias={categorias} onEdit={vi.fn()} onDelete={onDelete} />);

    await user.click(screen.getByRole('button', { name: 'Excluir' }));

    expect(onDelete).toHaveBeenCalledWith(categorias[0]);
  });
});
```

### Passo 13 — Rodar os testes do Front-end

```bash
cd frontend
npm test
```

Resultado esperado: todos os testes passando, com resumo verde no terminal.

## Como testar (resumo do comando)

```bash
# Back-end
cd backend && ./mvnw test

# Front-end
cd frontend && npm test
```

## Erros comuns

| Erro                                                              | Causa e solução                                                        |
| ----------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `No qualifying bean ...` em `@WebMvcTest`                          | O Controller usa um bean real; use `@MockitoBean` para **todos** os Services |
| `401` em todos os testes de Controller                            | `@AutoConfigureMockMvc(addFilters = false)` faltando ou security ativo |
| `LazyInitializationException` no teste                             | Relacionamento lazy acessado fora da transação; no teste, use os dados já carregados |
| `H2 ... type "tipo_lancamento"`                                   | O enum é do PostgreSQL; **não** use H2 — use `gestao_financeira_test` |
| `TestingLibraryElementError: Unable to find label`                | Falta o `htmlFor`/`id` no `label`; confira o componente               |
| `Text not found: "Salário"`                                       | O item está no DOM? Use `queryByText` quando espera **ausência**       |
| Testes de integração deixam dados no banco                        | Use o banco de teste e limpe quando necessário (`TRUNCATE` em `@BeforeEach` nos casos sensíveis) |

## Boas práticas

- **Priorize as regras de negócio** (Service) e o isolamento de dados;
- **Nunca** dependa de um banco real em testes unitários — use mocks;
- Um teste deve verificar **uma** coisa e ter **nome descritivo** (`deveLancar404QuandoLancamentoNaoPertenceAoUsuario`);
- Mantenha os testes de integração **poucos** e focados nos fluxos críticos;
- No Front-end, interaja como usuário (Testing Library), não por seletores internos;
- Rode os testes **antes** de cada commit;
- Alimente o `PROGRESSO.md` com a cobertura que você atingiu.

## Critérios de conclusão

Ao finalizar esta fase, eu devo conseguir:

- [ ] Explicar a pirâmide de testes (unitário vs integração);
- [ ] Explicar o que é um mock e por que usamos Mockito;
- [ ] Testar um Service com regras de negócio;
- [ ] Testar um Controller com MockMvc e status HTTP;
- [ ] Escrever um teste de integração de ponta a ponta (registro → login → isolamento);
- [ ] Configurar Vitest + Testing Library;
- [ ] Testar formulários e interações de componentes;
- [ ] Explicar por que NÃO usamos H2 (enum do PostgreSQL);
- [ ] Rodar a suíte completa do Back-end e do Front-end.

## Checklist

- [ ] `spring-security-test` adicionado no Back-end;
- [ ] Banco `gestao_financeira_test` criado com os scripts;
- [ ] `application-test.properties` criado;
- [ ] `LancamentoServiceTest` (unitário) criado e verde;
- [ ] `LancamentoControllerTest` (camada) criado e verde;
- [ ] `FluxoIntegracaoTest` (integração) criado e verde;
- [ ] Vitest + Testing Library instalados e configurados;
- [ ] Testes de `format`, `CategoriaForm`, `LancamentoForm` e `CategoriaTable` criados;
- [ ] `./mvnw test` passa no Back-end;
- [ ] `npm test` passa no Front-end;
- [ ] Checklist marcado no `PROGRESSO.md`.

---

**Próxima fase:** [12-docker-deploy.md](12-docker-deploy.md) — vamos containerizar a aplicação com Docker e preparar o deploy.

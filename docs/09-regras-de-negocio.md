# Fase 9 — Regras de Negócio

> **Objetivo:** implementar no Back-end as regras que definem o comportamento correto do sistema — principalmente o **isolamento de dados por usuário** — e explicar onde cada regra deve viver.

---

## Objetivo

As regras de negócio são o que torna o sistema **confiável** e **seguro**. Nesta fase vamos garantir, no Back-end (a autoridade final), que:

- Cada usuário só vê, edita e exclui **seus próprios** lançamentos;
- O `usuarioId` não pode mais ser informado pelo cliente — ele vem do **token**;
- A categoria é **compatível** com o tipo do lançamento;
- Valor é sempre **maior que zero**;
- Datas e tipos são **válidos**.

Vamos entender também **onde** cada regra deve ser implementada (Controller, Service, Repository, Banco ou Front-end).

## O que vamos aprender

- O que é uma regra de negócio e por que ela não pode ficar só no Front-end;
- O conceito de **defesa em profundidade** (validação em várias camadas);
- Como obter o **usuário autenticado** dentro dos Services;
- Como centralizar regras no **Service** e consultas no **Repository**;
- Como **ocultar a existência** de dados alheios (retornar 404, não 403/200);
- Como o Front-end deve refletir essas regras (UX), sem ser responsável por elas.

## Pré-requisitos

- Fase 8 concluída (autenticação JWT funcionando);
- Fases 4 e 5 (estrutura do Back-end).

## Conceitos

### O que é uma regra de negócio?

É uma afirmação sobre **como o sistema deve se comportar**. Exemplos:

- "Um lançamento pertence a um usuário e só ele pode alterá-lo";
- "O valor de um lançamento deve ser maior que zero";
- "Saldo = receitas − despesas".

Regras de negócio devem ser verdadeiras **independentemente de quem está chamando a API** (navegador, Postman, script malicioso...). Por isso, elas ficam no **Back-end**.

### Defesa em profundidade

Nenhuma camada sozinha é suficiente. Usamos várias:

```text
DTO (Bean Validation)   → formato e presença dos dados  (400)
Service                 → regras de negócio            (400/404)
Repository              → consultas filtradas          (dados certos)
Banco (FK, CHECK)       → integridade final             (409)

Front-end               → apenas experiência de uso (UX)
```

A regra **principal** (isolamento de dados) não pode depender do Front-end: se alguém chamar a API direto, o Back-end precisa impedir.

### Por que "404" em vez de "403" para dados alheios?

Se você tentar `GET /api/lancamentos/50` e o lançamento 50 for de outro usuário, devolver **404 "não encontrado"** é mais seguro que **403 "proibido"**: o 403 confirma que o registro **existe** (só não é seu), dando pistas ao atacante. Com 404, não revelamos nada.

---

## Estrutura

Arquivos **Back-end** (novos/modificados):

```text
backend/src/main/java/com/financeiro/
├── security/SecurityUtils.java               ← novo
├── exception/RegraDeNegocioException.java    ← novo
├── exception/GlobalExceptionHandler.java     ← modificado (handler da nova exceção)
├── repository/LancamentoRepository.java      ← modificado (consultas por usuário)
├── dto/LancamentoRequestDTO.java             ← modificado (remove usuarioId)
└── service/LancamentoService.java            ← modificado (regras + isolamento)

backend/src/main/resources/...                ← sem mudanças
```

Arquivos **Front-end**:

```text
frontend/src/
├── services/lancamentoService.ts             ← modificado (remove usuarioId)
└── app/(app)/lancamentos/page.tsx                     ← modificado (remove usuarioId do payload)
```

## Passo a passo

### Passo 1 — Mapa de regras e onde implementar

| Regra                                              | Controller | Service | Repository | Banco | Front-end |
| -------------------------------------------------- | :--------: | :-----: | :--------: | :---: | :-------: |
| Usuário só vê seus lançamentos                     |            |  ✔️(*)  |     ✔️     |       |  ✔️ (UX)  |
| Usuário não altera lançamento de outro             |            |   ✔️    |     ✔️     |       |           |
| Usuário não exclui lançamento de outro             |            |   ✔️    |     ✔️     |       |           |
| Valor maior que zero                                |   ✔️(400)  |   ✔️    |            |  ✔️   |   ✔️(UX)  |
| Tipo obrigatório/válido (`RECEITA`/`DESPESA`)       |   ✔️(400)  |         |            |  ✔️   |   ✔️(UX)  |
| Categoria obrigatória e existente                  |   ✔️(400)  |   ✔️    |     ✔️     |  ✔️   |   ✔️(UX)  |
| Categoria compatível com o tipo do lançamento      |            |   ✔️    |            |  ✔️(*) |   ✔️(UX)  |
| Data obrigatória                                   |   ✔️(400)  |   ✔️    |            |  ✔️   |   ✔️(UX)  |
| E-mail único                                        |            |   ✔️    |            |  ✔️   |   ✔️(UX)  |
| Senha sempre com hash                              |            |   ✔️    |            |       |           |
| Receita aumenta / despesa diminui o saldo           |            |   ✔️(*) |     ✔️     |       |   ✔️(UX)  |

- ✔️(*) → implementado nesta fase ou na Fase 10 (saldo é calculado, não armazenado);
- O **Front-end** só melhora a experiência (mensagens e filtros); a **garantia** é do Back-end.

### Passo 2 — Criar o utilitário do usuário autenticado

O `JwtAuthenticationFilter` (Fase 8) já coloca a entidade `Usuario` no contexto da requisição. Vamos criar um helper para lê-la com segurança.

**`security/SecurityUtils.java`**:

```java
package com.financeiro.security;

import com.financeiro.entity.Usuario;
import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;

public class SecurityUtils {

    public static Usuario getUsuarioAutenticado() {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();

        if (auth == null || !(auth.getPrincipal() instanceof Usuario usuario)) {
            throw new BadCredentialsException("Usuário não autenticado");
        }
        return usuario;
    }
}
```

Assim, qualquer Service pode obter o usuário logado **sem depender de parâmetro vindo do cliente** — é o ponto central da regra de isolamento.

### Passo 3 — Criar a exceção de regra de negócio

**`exception/RegraDeNegocioException.java`**:

```java
package com.financeiro.exception;

public class RegraDeNegocioException extends RuntimeException {
    public RegraDeNegocioException(String message) {
        super(message);
    }
}
```

Adicione o handler no **`exception/GlobalExceptionHandler.java`**:

```java
@ExceptionHandler(RegraDeNegocioException.class)
public ResponseEntity<ErrorResponse> handleRegraDeNegocio(RegraDeNegocioException ex, WebRequest request) {
    return build(HttpStatus.BAD_REQUEST, ex.getMessage(), request);
}
```

### Passo 4 — Filtros no Repository

Atualize **`repository/LancamentoRepository.java`**:

```java
package com.financeiro.repository;

import com.financeiro.entity.Lancamento;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;
import java.util.Optional;

public interface LancamentoRepository extends JpaRepository<Lancamento, Long> {

    List<Lancamento> findByUsuarioIdOrderByDataDesc(Long usuarioId);

    Optional<Lancamento> findByIdAndUsuarioId(Long id, Long usuarioId);
}
```

- `findByUsuarioIdOrderByDataDesc` → lista apenas os lançamentos do usuário, do mais recente para o mais antigo;
- `findByIdAndUsuarioId` → busca um lançamento **somente se pertencer àquele usuário**. Essa é a consulta que garante o isolamento em busca/edição/exclusão.

### Passo 5 — Remover o `usuarioId` do request

O cliente **não escolhe mais** de quem é o lançamento. Atualize **`dto/LancamentoRequestDTO.java`** (remova o campo `usuarioId` e seus getter/setter; mantenha `categoriaId`):

```java
    @NotNull(message = "A categoria é obrigatória")
    private Long categoriaId;
```

### Passo 6 — Reescrever o LancamentoService com as regras

**`service/LancamentoService.java`** (versão completa desta fase):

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
import com.financeiro.security.SecurityUtils;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.util.List;

@Service
public class LancamentoService {

    private final LancamentoRepository repository;
    private final CategoriaRepository categoriaRepository;

    public LancamentoService(LancamentoRepository repository, CategoriaRepository categoriaRepository) {
        this.repository = repository;
        this.categoriaRepository = categoriaRepository;
    }

    public List<Lancamento> listar() {
        Usuario usuario = SecurityUtils.getUsuarioAutenticado();
        return repository.findByUsuarioIdOrderByDataDesc(usuario.getId());
    }

    public Lancamento buscar(Long id) {
        Usuario usuario = SecurityUtils.getUsuarioAutenticado();
        return getLancamentoDoUsuario(id, usuario.getId());
    }

    public Lancamento criar(LancamentoRequestDTO dto) {
        Usuario usuario = SecurityUtils.getUsuarioAutenticado();
        Categoria categoria = buscarCategoria(dto.getCategoriaId());

        validarCategoriaCompativel(categoria, dto.getTipo());
        validarValor(dto.getValor());

        Lancamento lancamento = new Lancamento();
        lancamento.setDescricao(dto.getDescricao());
        lancamento.setValor(dto.getValor());
        lancamento.setTipo(dto.getTipo());
        lancamento.setData(dto.getData());
        lancamento.setUsuario(usuario);
        lancamento.setCategoria(categoria);
        return repository.save(lancamento);
    }

    public Lancamento atualizar(Long id, LancamentoRequestDTO dto) {
        Usuario usuario = SecurityUtils.getUsuarioAutenticado();
        Lancamento lancamento = getLancamentoDoUsuario(id, usuario.getId());
        Categoria categoria = buscarCategoria(dto.getCategoriaId());

        validarCategoriaCompativel(categoria, dto.getTipo());
        validarValor(dto.getValor());

        lancamento.setDescricao(dto.getDescricao());
        lancamento.setValor(dto.getValor());
        lancamento.setTipo(dto.getTipo());
        lancamento.setData(dto.getData());
        lancamento.setCategoria(categoria);
        return repository.save(lancamento);
    }

    public void excluir(Long id) {
        Usuario usuario = SecurityUtils.getUsuarioAutenticado();
        Lancamento lancamento = getLancamentoDoUsuario(id, usuario.getId());
        repository.delete(lancamento);
    }

    private Lancamento getLancamentoDoUsuario(Long id, Long usuarioId) {
        return repository.findByIdAndUsuarioId(id, usuarioId)
                .orElseThrow(() -> new ResourceNotFoundException("Lançamento não encontrado"));
    }

    private Categoria buscarCategoria(Long categoriaId) {
        return categoriaRepository.findById(categoriaId)
                .orElseThrow(() -> new ResourceNotFoundException("Categoria não encontrada"));
    }

    private void validarCategoriaCompativel(Categoria categoria, TipoLancamento tipo) {
        if (categoria.getTipo() != tipo) {
            throw new RegraDeNegocioException(
                "A categoria \"" + categoria.getNome() + "\" é do tipo " + categoria.getTipo() +
                " e não pode ser usada em um lançamento do tipo " + tipo);
        }
    }

    private void validarValor(BigDecimal valor) {
        if (valor == null || valor.compareTo(BigDecimal.ZERO) <= 0) {
            throw new RegraDeNegocioException("O valor deve ser maior que zero");
        }
    }
}
```

**Onde cada regra foi aplicada:**

- **Isolamento (ver/editar/excluir):** `findByIdAndUsuarioId` + `SecurityUtils` → um lançamento de outro usuário simplesmente "não existe" (404);
- **Criar:** o `usuario` vem do **token**, nunca do body;
- **Categoria compatível:** `validarCategoriaCompativel` compara o `tipo` da categoria com o `tipo` do lançamento;
- **Valor > 0:** `validarValor` (defesa extra; o DTO já tem `@DecimalMin` e o banco tem `CHECK`);
- **Data obrigatória:** garantida pelo `@NotNull` do DTO (nenhuma data nula chega aqui).

### Passo 7 — A regra do saldo (receita aumenta, despesa diminui)

O saldo **não é armazenado** — é **calculado** a partir do `tipo`:

```text
SALDO = Σ(receitas) − Σ(despesas)
```

Como cada lançamento já tem `tipo` e `valor` (sempre positivo), o sinal é derivado na consulta. A implementação real fica no **Dashboard** (Fase 10), mas a regra de negócio já está definida:

- `RECEITA` → soma ao saldo;
- `DESPESA` → subtrai do saldo.

### Passo 8 — Atualizar o Front-end

No **`frontend/src/services/lancamentoService.ts`**, remova `usuarioId` do tipo de entrada:

```ts
export interface LancamentoInput {
  descricao: string;
  valor: number;
  tipo: TipoLancamento;
  data: string;
  categoriaId: number;
}
```

Na **`frontend/src/app/(app)/lancamentos/page.tsx`**, remova o `usuarioId` do payload (e a importação de `useAuth`, se não for mais usada):

```ts
const payload = { ...dados };
```

> O `LancamentoForm` já filtra as categorias pelo tipo (Fase 6) — isso alinha a **UX** com a regra "categoria compatível", mas a garantia continua sendo do Back-end.

## Código

Resumo dos arquivos da fase:

```text
backend/src/main/java/com/financeiro/
├── security/SecurityUtils.java
├── exception/RegraDeNegocioException.java
├── exception/GlobalExceptionHandler.java        (adicionado handler)
├── repository/LancamentoRepository.java         (2 métodos novos)
├── dto/LancamentoRequestDTO.java                (removido usuarioId)
└── service/LancamentoService.java               (regras + isolamento)

frontend/src/
├── services/lancamentoService.ts                (removido usuarioId)
└── app/(app)/lancamentos/page.tsx                        (payload sem usuarioId)
```

## Como testar

**Cenário de isolamento** — crie dois usuários e prove que não há vazamento de dados:

```bash
# 1. Crie o usuário A e guarde o token A
curl -X POST http://localhost:8080/api/auth/registrar \
  -H "Content-Type: application/json" \
  -d '{"nome":"Usuário A","email":"a@email.com","senha":"123456"}'

# 2. Crie o usuário B e guarde o token B
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"b@email.com","senha":"123456"}'

# 3. Como A, crie um lançamento (sem usuarioId no corpo!)
curl -X POST http://localhost:8080/api/lancamentos \
  -H "Authorization: Bearer TOKEN_A" \
  -H "Content-Type: application/json" \
  -d '{"descricao":"Meu salário","valor":3000,"tipo":"RECEITA","data":"2026-01-05","categoriaId":1}'
```

Repare que **o corpo não tem mais `usuarioId`** — ele vem do token.

```bash
# 4. Como B, tente ver os lançamentos de A → lista vazia (e não os de A)
curl http://localhost:8080/api/lancamentos -H "Authorization: Bearer TOKEN_B"

# 5. Como B, tente buscar o lançamento de A → 404 (não revela que existe)
curl http://localhost:8080/api/lancamentos/ID_DO_A -H "Authorization: Bearer TOKEN_B"

# 6. Como B, tente editar/excluir o lançamento de A → 404
curl -X DELETE http://localhost:8080/api/lancamentos/ID_DO_A -H "Authorization: Bearer TOKEN_B"
```

**Testes das demais regras:**

```bash
# Categoria incompatível → 400 (categoria 4 é DESPESA, lançamento é RECEITA)
curl -X POST http://localhost:8080/api/lancamentos \
  -H "Authorization: Bearer TOKEN_A" \
  -H "Content-Type: application/json" \
  -d '{"descricao":"Teste","valor":10,"tipo":"RECEITA","data":"2026-02-01","categoriaId":4}'

# Sem token → 401
curl http://localhost:8080/api/lancamentos
```

Confirme no banco que o lançamento criado ficou com o `usuario_id` correto (do token):

```sql
SELECT id, descricao, usuario_id, categoria_id FROM lancamento;
```

## Erros comuns

| Erro                                                        | Causa e solução                                                        |
| ----------------------------------------------------------- | ---------------------------------------------------------------------- |
| Lançamento de outro usuário aparece na lista                | O `listar` não filtra por usuário; use `findByUsuarioIdOrderByDataDesc` |
| Consigo editar lançamento alheio                            | O `atualizar` não usa `findByIdAndUsuarioId`                            |
| `401` após remover `usuarioId` do body                      | Correto e esperado: agora o corpo não tem quem criar; o token define    |
| `400` "categoria ... não pode ser usada"                    | Você tentou usar categoria de tipo diferente; regra funcionando         |
| Regra validada no Front-end e mesmo assim aceita           | A garantia está no Back-end; teste direto na API                        |
| `findByIdAndUsuarioId` retorna vazio mesmo com dados        | Confira os ids: a consulta exige **mesmo** id E **mesmo** usuário       |

## Boas práticas

- **Regras no Service**, consultas no Repository, validação de formato no DTO;
- **Isolamento no Back-end sempre** — Front-end só melhora a experiência;
- Retorne **404** para recursos alheios (não confirme a existência);
- **Nunca** confie em dados de identificação vindos do cliente (use o token);
- Divida a lógica em métodos privados (`validarValor`, `validarCategoriaCompativel`) para legibilidade e teste;
- Uma regra de negócio que só funciona "na tela" **não é uma regra de negócio**.

## Critérios de conclusão

Ao finalizar esta fase, eu devo conseguir:

- [ ] Explicar o que é regra de negócio e por que ela pertence ao Back-end;
- [ ] Explicar "defesa em profundidade";
- [ ] Explicar por que usar 404 em vez de 403 para dados alheios;
- [ ] Obter o usuário autenticado sem recebê-lo do cliente;
- [ ] Implementar isolamento de dados em listar/buscar/editar/excluir;
- [ ] Implementar a regra de categoria compatível;
- [ ] Reforçar a regra de valor positivo no Service;
- [ ] Explicar por que o saldo é calculado e não armazenado;
- [ ] Provar com dois usuários que não há vazamento de dados.

## Checklist

- [ ] `SecurityUtils` criado;
- [ ] `RegraDeNegocioException` criada e tratada no handler;
- [ ] `LancamentoRepository` com `findByUsuarioIdOrderByDataDesc` e `findByIdAndUsuarioId`;
- [ ] `usuarioId` removido do `LancamentoRequestDTO`;
- [ ] `LancamentoService` com todas as regras da fase;
- [ ] Front-end atualizado (payload sem `usuarioId`);
- [ ] Teste de isolamento com 2 usuários realizado;
- [ ] Teste de categoria incompatível (400) realizado;
- [ ] Checklist marcado no `PROGRESSO.md`.

---

**Próxima fase:** [10-dashboard.md](10-dashboard.md) — vamos criar o dashboard com saldo, totais e gastos por categoria.

# Fase 5 — CRUD

> **Objetivo:** completar as operações CRUD de `Usuario` e `Lancamento` (somando à `Categoria` da Fase 4), entender os métodos HTTP, status codes e como cada requisição e resposta funciona na prática.

---

## Objetivo

Na Fase 4 criamos a base do Back-end e o CRUD de `Categoria`. Nesta fase completamos o CRUD de **`Usuario`** e de **`Lancamento`**, e montamos o catálogo completo de endpoints da API. Ao final, as três entidades terão criação, listagem, busca, edição e exclusão funcionando.

## O que vamos aprender

- O que são e quando usar `GET`, `POST`, `PUT`, `DELETE`;
- A diferença entre **request** (o que o cliente envia) e **response** (o que o servidor devolve);
- Os principais **códigos de status HTTP** (200, 201, 204, 400, 404, 409, 500);
- DTOs de entrada vs. DTOs de saída;
- Como proteger a senha com **hash BCrypt** mesmo sem o Spring Security completo;
- Como construir endpoints que usam relacionamentos (lançamento ↔ usuário/categoria).

## Pré-requisitos

- Fase 4 concluída (Base do Back-end + CRUD de `Categoria`);
- Banco `gestao_financeira` com as tabelas da Fase 3.

## Conceitos

### Métodos HTTP

Uma API REST usa os métodos HTTP para representar ações:

| Método | Ação        | Exemplo                |
| ------ | ----------- | ---------------------- |
| GET    | Consultar   | `GET /api/lancamentos` |
| POST   | Criar       | `POST /api/lancamentos`|
| PUT    | Atualizar   | `PUT /api/lancamentos/5` |
| DELETE | Excluir     | `DELETE /api/lancamentos/5` |

> **PATCH** atualiza apenas parte do registro. Usamos `PUT` (substitui o registro completo), que é mais simples para começar.

### Request e Response

- **Request:** o que o cliente envia. Pode incluir: método, URL, **path variables** (`/lancamentos/{id}`), **query params** (`?tipo=DESPESA`) e **body** (JSON).
- **Response:** o que o servidor responde. Pode incluir: **status code**, **headers** e **body** (JSON).

Exemplo de request (POST):

```json
{
  "descricao": "Mercado",
  "valor": 350.00,
  "tipo": "DESPESA",
  "data": "2026-02-01",
  "usuarioId": 1,
  "categoriaId": 4
}
```

### Status codes (os que usaremos)

| Código | Significado                  | Quando usar                                        |
| ------ | ---------------------------- | -------------------------------------------------- |
| 200    | OK                           | Buscar/listar/atualizar com sucesso                |
| 201    | Created                      | Registro criado com sucesso                        |
| 204    | No Content                   | Exclusão com sucesso (sem corpo)                   |
| 400    | Bad Request                  | Validação falhou / JSON inválido                   |
| 404    | Not Found                    | Recurso não encontrado                             |
| 409    | Conflict                     | Conflito (ex.: e-mail já cadastrado)               |
| 500    | Internal Server Error        | Erro inesperado (nunca exponha detalhes internos)  |

### CRUD

```text
C → Create  → POST
R → Read    → GET
U → Update  → PUT
D → Delete  → DELETE
```

### Por que o Service devolve a entity e o Controller monta o DTO?

Padrão usado no projeto (consistente com a Fase 4): o **Service** trabalha com entidades (regras e banco), o **Controller** converte para DTO. Assim a resposta da API nunca expõe campos sensíveis (a senha, por exemplo).

---

## Estrutura

Arquivos que serão criados nesta fase:

```text
backend/src/main/java/com/financeiro/
├── config/PasswordConfig.java            ← novo
├── dto/
│   ├── UsuarioCreateDTO.java             ← novo
│   ├── UsuarioUpdateDTO.java             ← novo
│   ├── UsuarioDTO.java                   ← novo
│   ├── LancamentoRequestDTO.java         ← novo
│   └── LancamentoDTO.java                ← novo
├── service/
│   ├── UsuarioService.java               ← novo
│   └── LancamentoService.java            ← novo
└── controller/
    ├── UsuarioController.java            ← novo
    └── LancamentoController.java         ← novo
```

## Passo a passo

### Passo 1 — Adicionar o hash de senha (BCrypt)

A senha nunca pode ser guardada em texto puro (regra RN03 da Fase 1). Vamos adicionar **apenas** o módulo de criptografia do Spring Security. Ele fornece o `BCryptPasswordEncoder` **sem** proteger as rotas — a proteção completa fica para a Fase 8.

Adicione em `backend/pom.xml`:

```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-crypto</artifactId>
</dependency>
```

Crie `backend/src/main/java/com/financeiro/config/PasswordConfig.java`:

```java
package com.financeiro.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

@Configuration
public class PasswordConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

- `@Bean` → cria um objeto gerenciado pelo Spring que pode ser injetado em qualquer Service;
- `PasswordEncoder` é a interface; `BCryptPasswordEncoder` é a implementação. O BCrypt gera um hash **diferente** a cada chamada, mesmo para a mesma senha, e verifica a senha com `matches(senha, hash)`.

> **O que é BCrypt?** É um algoritmo de hash projetado para senhas: lento de propósito (dificulta ataques de força bruta) e adiciona um "sal" aleatório. O resultado parece `$2a$10$...` — que é o formato que usamos no insert da Fase 3.

### Passo 2 — Criar os DTOs de Usuario

**`dto/UsuarioCreateDTO.java`** (entrada — criar):

```java
package com.financeiro.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public class UsuarioCreateDTO {

    @NotBlank(message = "O nome é obrigatório")
    @Size(max = 100, message = "O nome deve ter no máximo 100 caracteres")
    private String nome;

    @NotBlank(message = "O e-mail é obrigatório")
    @Email(message = "E-mail inválido")
    @Size(max = 150, message = "O e-mail deve ter no máximo 150 caracteres")
    private String email;

    @NotBlank(message = "A senha é obrigatória")
    @Size(min = 6, message = "A senha deve ter no mínimo 6 caracteres")
    private String senha;

    public String getNome() { return nome; }
    public void setNome(String nome) { this.nome = nome; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public String getSenha() { return senha; }
    public void setSenha(String senha) { this.senha = senha; }
}
```

**`dto/UsuarioUpdateDTO.java`** (entrada — atualizar):

```java
package com.financeiro.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public class UsuarioUpdateDTO {

    @NotBlank(message = "O nome é obrigatório")
    @Size(max = 100, message = "O nome deve ter no máximo 100 caracteres")
    private String nome;

    @NotBlank(message = "O e-mail é obrigatório")
    @Email(message = "E-mail inválido")
    @Size(max = 150, message = "O e-mail deve ter no máximo 150 caracteres")
    private String email;

    @Size(min = 6, message = "A senha deve ter no mínimo 6 caracteres")
    private String senha;

    public String getNome() { return nome; }
    public void setNome(String nome) { this.nome = nome; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public String getSenha() { return senha; }
    public void setSenha(String senha) { this.senha = senha; }
}
```

**`dto/UsuarioDTO.java`** (saída — nunca inclui a senha):

```java
package com.financeiro.dto;

import com.financeiro.entity.Usuario;

import java.time.LocalDateTime;

public class UsuarioDTO {

    private Long id;
    private String nome;
    private String email;
    private LocalDateTime createdAt;

    public static UsuarioDTO fromEntity(Usuario usuario) {
        UsuarioDTO dto = new UsuarioDTO();
        dto.id = usuario.getId();
        dto.nome = usuario.getNome();
        dto.email = usuario.getEmail();
        dto.createdAt = usuario.getCreatedAt();
        return dto;
    }

    public Long getId() { return id; }
    public String getNome() { return nome; }
    public String getEmail() { return email; }
    public LocalDateTime getCreatedAt() { return createdAt; }
}
```

Repare: `fromEntity` não copia `senha` — o campo simplesmente **não existe** no DTO de saída.

### Passo 3 — Criar o Service e o Controller de Usuario

**`service/UsuarioService.java`**:

```java
package com.financeiro.service;

import com.financeiro.dto.UsuarioCreateDTO;
import com.financeiro.dto.UsuarioUpdateDTO;
import com.financeiro.entity.Usuario;
import com.financeiro.exception.DuplicateResourceException;
import com.financeiro.exception.ResourceNotFoundException;
import com.financeiro.repository.UsuarioRepository;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class UsuarioService {

    private final UsuarioRepository repository;
    private final PasswordEncoder passwordEncoder;

    public UsuarioService(UsuarioRepository repository, PasswordEncoder passwordEncoder) {
        this.repository = repository;
        this.passwordEncoder = passwordEncoder;
    }

    public List<Usuario> listar() {
        return repository.findAll();
    }

    public Usuario buscar(Long id) {
        return getUsuario(id);
    }

    public Usuario criar(UsuarioCreateDTO dto) {
        if (repository.existsByEmail(dto.getEmail())) {
            throw new DuplicateResourceException("Já existe um usuário com este e-mail");
        }
        Usuario usuario = new Usuario(dto.getNome(), dto.getEmail(), passwordEncoder.encode(dto.getSenha()));
        return repository.save(usuario);
    }

    public Usuario atualizar(Long id, UsuarioUpdateDTO dto) {
        Usuario usuario = getUsuario(id);

        if (!usuario.getEmail().equals(dto.getEmail()) && repository.existsByEmail(dto.getEmail())) {
            throw new DuplicateResourceException("Já existe um usuário com este e-mail");
        }

        usuario.setNome(dto.getNome());
        usuario.setEmail(dto.getEmail());

        if (dto.getSenha() != null && !dto.getSenha().isBlank()) {
            usuario.setSenha(passwordEncoder.encode(dto.getSenha()));
        }

        return repository.save(usuario);
    }

    public void excluir(Long id) {
        repository.delete(getUsuario(id));
    }

    private Usuario getUsuario(Long id) {
        return repository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Usuário não encontrado"));
    }
}
```

Pontos importantes:

- **E-mail duplicado** (RN02) → lançamos `DuplicateResourceException`, que o `GlobalExceptionHandler` converte em **409 Conflict**. O `existsByEmail` foi criado na Fase 4;
- `passwordEncoder.encode(...)` transforma a senha em hash **antes** de salvar;
- Na atualização, se a senha vier vazia, a atual é mantida (evita "tocar" na senha a cada edição).

**`controller/UsuarioController.java`**:

```java
package com.financeiro.controller;

import com.financeiro.dto.UsuarioCreateDTO;
import com.financeiro.dto.UsuarioDTO;
import com.financeiro.dto.UsuarioUpdateDTO;
import com.financeiro.service.UsuarioService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/usuarios")
public class UsuarioController {

    private final UsuarioService service;

    public UsuarioController(UsuarioService service) {
        this.service = service;
    }

    @GetMapping
    public ResponseEntity<List<UsuarioDTO>> listar() {
        List<UsuarioDTO> usuarios = service.listar().stream().map(UsuarioDTO::fromEntity).toList();
        return ResponseEntity.ok(usuarios);
    }

    @GetMapping("/{id}")
    public ResponseEntity<UsuarioDTO> buscar(@PathVariable Long id) {
        return ResponseEntity.ok(UsuarioDTO.fromEntity(service.buscar(id)));
    }

    @PostMapping
    public ResponseEntity<UsuarioDTO> criar(@Valid @RequestBody UsuarioCreateDTO dto) {
        return ResponseEntity.status(HttpStatus.CREATED).body(UsuarioDTO.fromEntity(service.criar(dto)));
    }

    @PutMapping("/{id}")
    public ResponseEntity<UsuarioDTO> atualizar(@PathVariable Long id, @Valid @RequestBody UsuarioUpdateDTO dto) {
        return ResponseEntity.ok(UsuarioDTO.fromEntity(service.atualizar(id, dto)));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> excluir(@PathVariable Long id) {
        service.excluir(id);
        return ResponseEntity.noContent().build();
    }
}
```

### Passo 4 — Criar os DTOs de Lancamento

**`dto/LancamentoRequestDTO.java`** (entrada — criar e atualizar):

```java
package com.financeiro.dto;

import com.financeiro.entity.TipoLancamento;
import jakarta.validation.constraints.DecimalMin;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;

import java.math.BigDecimal;
import java.time.LocalDate;

public class LancamentoRequestDTO {

    @NotBlank(message = "A descrição é obrigatória")
    @Size(max = 150, message = "A descrição deve ter no máximo 150 caracteres")
    private String descricao;

    @NotNull(message = "O valor é obrigatório")
    @DecimalMin(value = "0.01", message = "O valor deve ser maior que zero")
    private BigDecimal valor;

    @NotNull(message = "O tipo é obrigatório")
    private TipoLancamento tipo;

    @NotNull(message = "A data é obrigatória")
    private LocalDate data;

    @NotNull(message = "O usuário é obrigatório")
    private Long usuarioId;

    @NotNull(message = "A categoria é obrigatória")
    private Long categoriaId;

    public String getDescricao() { return descricao; }
    public void setDescricao(String descricao) { this.descricao = descricao; }
    public BigDecimal getValor() { return valor; }
    public void setValor(BigDecimal valor) { this.valor = valor; }
    public TipoLancamento getTipo() { return tipo; }
    public void setTipo(TipoLancamento tipo) { this.tipo = tipo; }
    public LocalDate getData() { return data; }
    public void setData(LocalDate data) { this.data = data; }
    public Long getUsuarioId() { return usuarioId; }
    public void setUsuarioId(Long usuarioId) { this.usuarioId = usuarioId; }
    public Long getCategoriaId() { return categoriaId; }
    public void setCategoriaId(Long categoriaId) { this.categoriaId = categoriaId; }
}
```

> **Nota para o futuro:** o `usuarioId` virá do **token** de autenticação na Fase 8 (o cliente não vai mais poder escolher de quem é o lançamento). Por enquanto ele é informado na requisição.

**`dto/LancamentoDTO.java`** (saída):

```java
package com.financeiro.dto;

import com.financeiro.entity.Lancamento;
import com.financeiro.entity.TipoLancamento;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalDateTime;

public class LancamentoDTO {

    private Long id;
    private String descricao;
    private BigDecimal valor;
    private TipoLancamento tipo;
    private LocalDate data;
    private Long usuarioId;
    private Long categoriaId;
    private String categoriaNome;
    private LocalDateTime createdAt;

    public static LancamentoDTO fromEntity(Lancamento lancamento) {
        LancamentoDTO dto = new LancamentoDTO();
        dto.id = lancamento.getId();
        dto.descricao = lancamento.getDescricao();
        dto.valor = lancamento.getValor();
        dto.tipo = lancamento.getTipo();
        dto.data = lancamento.getData();
        dto.usuarioId = lancamento.getUsuario().getId();
        dto.categoriaId = lancamento.getCategoria().getId();
        dto.categoriaNome = lancamento.getCategoria().getNome();
        dto.createdAt = lancamento.getCreatedAt();
        return dto;
    }

    public Long getId() { return id; }
    public String getDescricao() { return descricao; }
    public BigDecimal getValor() { return valor; }
    public TipoLancamento getTipo() { return tipo; }
    public LocalDate getData() { return data; }
    public Long getUsuarioId() { return usuarioId; }
    public Long getCategoriaId() { return categoriaId; }
    public String getCategoriaNome() { return categoriaNome; }
    public LocalDateTime getCreatedAt() { return createdAt; }
}
```

O `LancamentoDTO` **enriquece** a resposta: além do `categoriaId`, traz o `categoriaNome` — o Front-end não precisará fazer outra requisição para saber o nome da categoria.

### Passo 5 — Criar o Service e o Controller de Lancamento

**`service/LancamentoService.java`**:

```java
package com.financeiro.service;

import com.financeiro.dto.LancamentoRequestDTO;
import com.financeiro.entity.Categoria;
import com.financeiro.entity.Lancamento;
import com.financeiro.entity.Usuario;
import com.financeiro.exception.ResourceNotFoundException;
import com.financeiro.repository.CategoriaRepository;
import com.financeiro.repository.LancamentoRepository;
import com.financeiro.repository.UsuarioRepository;
import org.springframework.data.domain.Sort;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class LancamentoService {

    private final LancamentoRepository repository;
    private final UsuarioRepository usuarioRepository;
    private final CategoriaRepository categoriaRepository;

    public LancamentoService(LancamentoRepository repository,
                             UsuarioRepository usuarioRepository,
                             CategoriaRepository categoriaRepository) {
        this.repository = repository;
        this.usuarioRepository = usuarioRepository;
        this.categoriaRepository = categoriaRepository;
    }

    public List<Lancamento> listar() {
        return repository.findAll(Sort.by(Sort.Direction.DESC, "data"));
    }

    public Lancamento buscar(Long id) {
        return repository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Lançamento não encontrado"));
    }

    public Lancamento criar(LancamentoRequestDTO dto) {
        Usuario usuario = usuarioRepository.findById(dto.getUsuarioId())
                .orElseThrow(() -> new ResourceNotFoundException("Usuário não encontrado"));
        Categoria categoria = categoriaRepository.findById(dto.getCategoriaId())
                .orElseThrow(() -> new ResourceNotFoundException("Categoria não encontrada"));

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
        Lancamento lancamento = buscar(id);

        Categoria categoria = categoriaRepository.findById(dto.getCategoriaId())
                .orElseThrow(() -> new ResourceNotFoundException("Categoria não encontrada"));

        lancamento.setDescricao(dto.getDescricao());
        lancamento.setValor(dto.getValor());
        lancamento.setTipo(dto.getTipo());
        lancamento.setData(dto.getData());
        lancamento.setCategoria(categoria);
        return repository.save(lancamento);
    }

    public void excluir(Long id) {
        Lancamento lancamento = buscar(id);
        repository.delete(lancamento);
    }
}
```

Explicações:

- No `criar`, validamos que o `usuarioId` e o `categoriaId` **existem** antes de salvar (senão a FK do banco falharia);
- `Sort.by(Sort.Direction.DESC, "data")` → lista do mais recente para o mais antigo;
- A atualização **não** permite trocar o dono do lançamento — regra que será reforçada na Fase 9.

**`controller/LancamentoController.java`**:

```java
package com.financeiro.controller;

import com.financeiro.dto.LancamentoDTO;
import com.financeiro.dto.LancamentoRequestDTO;
import com.financeiro.service.LancamentoService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/lancamentos")
public class LancamentoController {

    private final LancamentoService service;

    public LancamentoController(LancamentoService service) {
        this.service = service;
    }

    @GetMapping
    public ResponseEntity<List<LancamentoDTO>> listar() {
        List<LancamentoDTO> lancamentos = service.listar().stream().map(LancamentoDTO::fromEntity).toList();
        return ResponseEntity.ok(lancamentos);
    }

    @GetMapping("/{id}")
    public ResponseEntity<LancamentoDTO> buscar(@PathVariable Long id) {
        return ResponseEntity.ok(LancamentoDTO.fromEntity(service.buscar(id)));
    }

    @PostMapping
    public ResponseEntity<LancamentoDTO> criar(@Valid @RequestBody LancamentoRequestDTO dto) {
        return ResponseEntity.status(HttpStatus.CREATED).body(LancamentoDTO.fromEntity(service.criar(dto)));
    }

    @PutMapping("/{id}")
    public ResponseEntity<LancamentoDTO> atualizar(@PathVariable Long id, @Valid @RequestBody LancamentoRequestDTO dto) {
        return ResponseEntity.ok(LancamentoDTO.fromEntity(service.atualizar(id, dto)));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> excluir(@PathVariable Long id) {
        service.excluir(id);
        return ResponseEntity.noContent().build();
    }
}
```

### Passo 6 — Catálogo completo de endpoints

| Método | URL                      | Ação                          | Status de sucesso |
| ------ | ------------------------ | ----------------------------- | ----------------- |
| GET    | `/api/usuarios`          | Lista usuários                | 200               |
| GET    | `/api/usuarios/{id}`     | Busca usuário por id          | 200               |
| POST   | `/api/usuarios`          | Cria usuário                  | 201               |
| PUT    | `/api/usuarios/{id}`     | Atualiza usuário              | 200               |
| DELETE | `/api/usuarios/{id}`     | Exclui usuário                | 204               |
| GET    | `/api/categorias`        | Lista categorias              | 200               |
| GET    | `/api/categorias/{id}`   | Busca categoria por id        | 200               |
| POST   | `/api/categorias`        | Cria categoria                | 201               |
| PUT    | `/api/categorias/{id}`   | Atualiza categoria            | 200               |
| DELETE | `/api/categorias/{id}`   | Exclui categoria              | 204               |
| GET    | `/api/lancamentos`       | Lista lançamentos             | 200               |
| GET    | `/api/lancamentos/{id}`  | Busca lançamento por id       | 200               |
| POST   | `/api/lancamentos`       | Cria lançamento               | 201               |
| PUT    | `/api/lancamentos/{id}`  | Atualiza lançamento           | 200               |
| DELETE | `/api/lancamentos/{id}`  | Exclui lançamento             | 204               |

## Código

Arquivos criados nesta fase:

```text
backend/src/main/java/com/financeiro/
├── config/PasswordConfig.java
├── dto/UsuarioCreateDTO.java
├── dto/UsuarioUpdateDTO.java
├── dto/UsuarioDTO.java
├── dto/LancamentoRequestDTO.java
├── dto/LancamentoDTO.java
├── service/UsuarioService.java
├── service/LancamentoService.java
├── controller/UsuarioController.java
└── controller/LancamentoController.java
```

## Como testar

Reinicie o Back-end (`./mvnw spring-boot:run`) e teste cada operação:

```bash
# CRUD de Usuario
curl -X POST http://localhost:8080/api/usuarios \
  -H "Content-Type: application/json" \
  -d '{"nome":"Ana","email":"ana@email.com","senha":"123456"}'

curl http://localhost:8080/api/usuarios

curl http://localhost:8080/api/usuarios/1

curl -X PUT http://localhost:8080/api/usuarios/1 \
  -H "Content-Type: application/json" \
  -d '{"nome":"Ana Silva","email":"ana@email.com","senha":""}'

curl -X DELETE http://localhost:8080/api/usuarios/1

# CRUD de Lancamento (usando usuário 1 e categorias da Fase 3)
curl -X POST http://localhost:8080/api/lancamentos \
  -H "Content-Type: application/json" \
  -d '{"descricao":"Mercado","valor":350.00,"tipo":"DESPESA","data":"2026-02-01","usuarioId":1,"categoriaId":4}'

curl http://localhost:8080/api/lancamentos

curl http://localhost:8080/api/lancamentos/6

curl -X PUT http://localhost:8080/api/lancamentos/6 \
  -H "Content-Type: application/json" \
  -d '{"descricao":"Mercado do mês","valor":380.00,"tipo":"DESPESA","data":"2026-02-01","usuarioId":1,"categoriaId":4}'

curl -X DELETE http://localhost:8080/api/lancamentos/6
```

Testes de erro:

```bash
# 400 — valor inválido (validação do DTO)
curl -X POST http://localhost:8080/api/lancamentos \
  -H "Content-Type: application/json" \
  -d '{"descricao":"Mercado","valor":0,"tipo":"DESPESA","data":"2026-02-01","usuarioId":1,"categoriaId":4}'

# 404 — id inexistente
curl http://localhost:8080/api/lancamentos/9999

# 409 — e-mail duplicado
curl -X POST http://localhost:8080/api/usuarios \
  -H "Content-Type: application/json" \
  -d '{"nome":"Ana","email":"ana@email.com","senha":"123456"}'
curl -X POST http://localhost:8080/api/usuarios \
  -H "Content-Type: application/json" \
  -d '{"nome":"Outra","email":"ana@email.com","senha":"123456"}'
```

Exemplo de resposta de um GET em `/api/lancamentos`:

```json
[
  {
    "id": 6,
    "descricao": "Mercado do mês",
    "valor": 380.00,
    "tipo": "DESPESA",
    "data": "2026-02-01",
    "usuarioId": 1,
    "categoriaId": 4,
    "categoriaNome": "Alimentação",
    "createdAt": "2026-08-15T14:30:00"
  }
]
```

## Erros comuns

| Erro                                                        | Causa e solução                                                            |
| ----------------------------------------------------------- | -------------------------------------------------------------------------- |
| `Failed to convert value of type 'java.lang.String'`        | `data` enviada como `"01/02/2026"`; use o padrão ISO `"2026-02-01"`        |
| `400` com "JSON parse error"                                | `tipo` enviado diferente de `RECEITA`/`DESPESA` ou número no lugar do texto|
| `500` em vez de `400`                                       | Exceção não tratada; verifique se existe o handler no `GlobalExceptionHandler` |
| `error: duplicate key value violates unique constraint`     | E-mail duplicado passou pela validação; confira o `existsByEmail` no criar  |
| `LazyInitializationException`                               | Ocorreu se você trocou para `FetchType.LAZY`; volte ao padrão EAGER do `@ManyToOne` (Fase 4) ou converta para DTO dentro de uma transação |
| DELETE de categoria com lançamentos falha                   | Correto! É o `ON DELETE RESTRICT` da Fase 3 protegendo os dados            |

## Boas práticas

- **Status codes corretos** (201 para criação, 204 para exclusão);
- **DTO de saída nunca expõe a senha**;
- Valide **entrada** nos DTOs, **existência** e **regras** no Service;
- Faça `encode` da senha sempre antes de persistir;
- Endpoints no **plural** e com substantivos (`/api/lancamentos`), nunca verbos;
- Use `usuarioId` no request apenas **enquanto não há autenticação** (Fase 8 corrige isso);
- Teste cada operação antes de seguir para o Front-end.

## Critérios de conclusão

Ao finalizar esta fase, eu devo conseguir:

- [ ] Explicar os métodos `GET`, `POST`, `PUT`, `DELETE`;
- [ ] Explicar a diferença entre request e response;
- [ ] Explicar quando usar 200, 201, 204, 400, 404 e 409;
- [ ] Explicar por que DTOs de saída são diferentes de DTOs de entrada;
- [ ] Implementar CRUD completo de `Usuario`, `Categoria` e `Lancamento`;
- [ ] Explicar como o BCrypt protege a senha;
- [ ] Criar um lançamento informando usuário e categoria válidos;
- [ ] Interpretar as respostas JSON da API;
- [ ] Reproduzir os erros 400, 404 e 409 com os testes.

## Checklist

- [ ] `spring-security-crypto` adicionado ao `pom.xml`;
- [ ] `PasswordConfig` com `BCryptPasswordEncoder` criado;
- [ ] DTOs de `Usuario` criados (create/update/response);
- [ ] DTOs de `Lancamento` criados (request/response);
- [ ] `UsuarioService` e `UsuarioController` criados;
- [ ] `LancamentoService` e `LancamentoController` criados;
- [ ] Todos os endpoints do catálogo funcionando;
- [ ] Testes de erro (400/404/409) realizados;
- [ ] Senha nunca aparece nas respostas;
- [ ] Checklist marcado no `PROGRESSO.md`.

---

**Próxima fase:** [06-frontend.md](06-frontend.md) — agora vamos criar a interface com React e TypeScript.

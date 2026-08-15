# Fase 4 — Back-end

> **Objetivo:** criar a base da API com Spring Boot: entidades, repositórios, DTOs, tratamento de erros, configuração do banco, profiles e CORS — usando a entidade `Categoria` como exemplo completo de todas as camadas.

---

## Objetivo

Nesta fase construímos a **fundação do Back-end**. Você vai entender o papel de cada camada (Controller, Service, Repository, Entity, DTO) e ver, na prática, como o Spring Boot se conecta ao PostgreSQL criado na Fase 3. Ao final, a API será capaz de responder sobre categorias.

## O que vamos aprender

- Como o Spring Boot organiza o código em pacotes;
- O que é e como criar `Entity`, `Repository`, `Service`, `Controller` e `DTO`;
- Como mapear as tabelas do banco (Fase 3) para classes Java com JPA;
- Como configurar o banco com `application.properties` e **profiles**;
- Como configurar **CORS** para o Front-end;
- Como padronizar **tratamento de erros** e códigos HTTP.

## Pré-requisitos

- Fase 2 (projeto Spring Boot criado em `backend/`);
- Fase 3 (banco `gestao_financeira` com tabelas e dados);
- Entender a tabela `categoria` criada na Fase 3.

## Conceitos

### A arquitetura em camadas

Cada requisição percorre um caminho bem definido:

```text
HTTP
 │
 ▼
Controller   →  recebe a requisição, valida, decide o que fazer
Service      →  regras de negócio e orquestração
Repository   →  fala com o banco (Spring Data JPA)
Entity       →  classe Java que representa uma tabela
 │
 ▼
PostgreSQL
```

- **Entity:** classe Java que espelha uma tabela. Uma instância = uma linha.
- **Repository:** interface que o Spring implementa sozinho, fornecendo métodos como `findById`, `save`, `delete`.
- **Service:** camada onde ficam as regras de negócio (ex.: "categoria não pode ser excluída se tiver lançamentos").
- **Controller:** expõe os endpoints HTTP e traduz requisição ↔ resposta.
- **DTO (Data Transfer Object):** objeto usado para trafegar dados. Evita expor a entity inteira (ex.: nunca devolver a senha do usuário).

### Por que DTO?

Se devolvêssemos a entity `Usuario` na resposta, a senha poderia vazar. Com DTO controlamos exatamente o que sai da API. DTOs também permitem juntar dados de várias entidades (ex.: lançamento + nome da categoria).

### O que é JPA?

**JPA (Jakarta Persistence API)** é a especificação de persistência do Java. O **Hibernate** é a implementação mais usada. Com anotações (`@Entity`, `@Id`, `@Column`) dizemos como cada campo da classe se relaciona com colunas da tabela — sem escrever SQL na mão para operações básicas.

---

## Estrutura

Estrutura de pacotes que criaremos (pacote base: `com.financeiro`):

```text
backend/src/main/java/com/financeiro/
├── FinanceiroApplication.java          ← classe principal (já criada)
├── entity/
│   ├── TipoLancamento.java             ← enum RECEITA / DESPESA
│   ├── Usuario.java
│   ├── Categoria.java
│   └── Lancamento.java
├── repository/
│   ├── UsuarioRepository.java
│   ├── CategoriaRepository.java
│   └── LancamentoRepository.java
├── dto/
│   ├── CategoriaDTO.java
│   ├── ErrorResponse.java
│   └── ... (outros DTOs na Fase 5)
├── exception/
│   ├── ResourceNotFoundException.java
│   ├── DuplicateResourceException.java
│   └── GlobalExceptionHandler.java
├── config/
│   └── CorsConfig.java
├── service/
│   └── CategoriaService.java           (Services completos na Fase 5)
└── controller/
    └── CategoriaController.java        (Controllers completos na Fase 5)
```

## Passo a passo

### Passo 1 — Conferir o `pom.xml`

O arquivo `backend/pom.xml` deve ter estas dependências:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

Cada uma tem uma função:

- `starter-web` → cria controllers REST e o servidor embutido (Tomcat);
- `starter-data-jpa` → JPA/Hibernate e repositories;
- `starter-validation` → anotações de validação (`@NotBlank`, `@Email`...);
- `postgresql` → driver para conectar no banco.

### Passo 2 — Configurar o banco com profiles

Crie `backend/src/main/resources/application.properties`:

```properties
spring.application.name=financeiro-backend
server.port=8080
spring.profiles.active=dev

spring.jpa.hibernate.ddl-auto=none
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

- `spring.profiles.active=dev` → ativa o perfil de desenvolvimento;
- `spring.jpa.hibernate.ddl-auto=none` → o Hibernate **não altera** as tabelas (elas já foram criadas na Fase 3). Isso evita que o JPA crie tabelas diferentes das nossas;
- `show-sql=true` → exibe o SQL gerado no console (ótimo para aprender).

Crie `backend/src/main/resources/application-dev.properties`:

```properties
spring.datasource.url=jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:gestao_financeira}
spring.datasource.username=${DB_USER:postgres}
spring.datasource.password=${DB_PASSWORD:postgres}
```

Repare na sintaxe `${VARIAVEL:valor_padrao}`: o Spring lê a variável de ambiente; se não existir, usa o padrão. Assim o mesmo código funciona em qualquer máquina.

Defina a senha real no seu terminal (não no Git):

```bash
export DB_PASSWORD=sua_senha_postgres
```

Crie `backend/src/main/resources/application-prod.properties` (usado na Fase 12):

```properties
spring.datasource.url=jdbc:postgresql://${DB_HOST}:${DB_PORT}/${DB_NAME}
spring.datasource.username=${DB_USER}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false
```

Perfil de produção **exige** as variáveis (sem padrão) e usa `validate` (o Hibernate confere se o banco bate com as entidades, sem alterar nada).

### Passo 3 — Criar o enum

Crie `backend/src/main/java/com/financeiro/entity/TipoLancamento.java`:

```java
package com.financeiro.entity;

public enum TipoLancamento {
    RECEITA,
    DESPESA
}
```

### Passo 4 — Criar as entidades

**Categoria** — `backend/src/main/java/com/financeiro/entity/Categoria.java`:

```java
package com.financeiro.entity;

import jakarta.persistence.*;
import org.hibernate.annotations.JdbcTypeCode;
import org.hibernate.type.SqlTypes;

import java.time.LocalDateTime;

@Entity
@Table(name = "categoria")
public class Categoria {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String nome;

    @Enumerated(EnumType.STRING)
    @JdbcTypeCode(SqlTypes.NAMED_ENUM)
    @Column(nullable = false, columnDefinition = "tipo_lancamento")
    private TipoLancamento tipo;

    @Column(name = "created_at", nullable = false, updatable = false)
    private LocalDateTime createdAt;

    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;

    @PrePersist
    void prePersist() {
        createdAt = LocalDateTime.now();
        updatedAt = createdAt;
    }

    @PreUpdate
    void preUpdate() {
        updatedAt = LocalDateTime.now();
    }

    public Categoria() {}

    public Categoria(String nome, TipoLancamento tipo) {
        this.nome = nome;
        this.tipo = tipo;
    }

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getNome() { return nome; }
    public void setNome(String nome) { this.nome = nome; }
    public TipoLancamento getTipo() { return tipo; }
    public void setTipo(TipoLancamento tipo) { this.tipo = tipo; }
    public LocalDateTime getCreatedAt() { return createdAt; }
    public LocalDateTime getUpdatedAt() { return updatedAt; }
}
```

Explicações:

- `@Entity` → diz ao JPA que a classe é uma tabela;
- `@Table(name = "categoria")` → mapeia para a tabela `categoria` (Fase 3);
- `@Id` + `@GeneratedValue(strategy = GenerationType.IDENTITY)` → chave primária autoincrementada (igual ao `BIGSERIAL`);
- `@Column(nullable = false, length = 100)` → traduz `NOT NULL` e `VARCHAR(100)`;
- `@Enumerated(EnumType.STRING)` + `@JdbcTypeCode(SqlTypes.NAMED_ENUM)` → grava o enum como o tipo `tipo_lancamento` do PostgreSQL (mesmo nome do ENUM criado na Fase 3);
- `@PrePersist` / `@PreUpdate` → preenchem `created_at` e `updated_at` automaticamente, como o `DEFAULT NOW()` do banco;
- Construtor padrão é **obrigatório** para o JPA.

**Usuario** — `backend/src/main/java/com/financeiro/entity/Usuario.java`:

```java
package com.financeiro.entity;

import jakarta.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "usuario")
public class Usuario {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String nome;

    @Column(nullable = false, unique = true, length = 150)
    private String email;

    @Column(nullable = false)
    private String senha;

    @Column(name = "created_at", nullable = false, updatable = false)
    private LocalDateTime createdAt;

    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;

    @PrePersist
    void prePersist() {
        createdAt = LocalDateTime.now();
        updatedAt = createdAt;
    }

    @PreUpdate
    void preUpdate() {
        updatedAt = LocalDateTime.now();
    }

    public Usuario() {}

    public Usuario(String nome, String email, String senha) {
        this.nome = nome;
        this.email = email;
        this.senha = senha;
    }

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getNome() { return nome; }
    public void setNome(String nome) { this.nome = nome; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public String getSenha() { return senha; }
    public void setSenha(String senha) { this.senha = senha; }
    public LocalDateTime getCreatedAt() { return createdAt; }
    public LocalDateTime getUpdatedAt() { return updatedAt; }
}
```

Novidades em relação à `Categoria`: `unique = true` traduz o `UNIQUE` do e-mail.

**Lancamento** — `backend/src/main/java/com/financeiro/entity/Lancamento.java`:

```java
package com.financeiro.entity;

import jakarta.persistence.*;
import org.hibernate.annotations.JdbcTypeCode;
import org.hibernate.type.SqlTypes;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalDateTime;

@Entity
@Table(name = "lancamento")
public class Lancamento {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 150)
    private String descricao;

    @Column(nullable = false, precision = 12, scale = 2)
    private BigDecimal valor;

    @Enumerated(EnumType.STRING)
    @JdbcTypeCode(SqlTypes.NAMED_ENUM)
    @Column(nullable = false, columnDefinition = "tipo_lancamento")
    private TipoLancamento tipo;

    @Column(nullable = false)
    private LocalDate data;

    @ManyToOne(optional = false)
    @JoinColumn(name = "usuario_id", nullable = false)
    private Usuario usuario;

    @ManyToOne(optional = false)
    @JoinColumn(name = "categoria_id", nullable = false)
    private Categoria categoria;

    @Column(name = "created_at", nullable = false, updatable = false)
    private LocalDateTime createdAt;

    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;

    @PrePersist
    void prePersist() {
        createdAt = LocalDateTime.now();
        updatedAt = createdAt;
    }

    @PreUpdate
    void preUpdate() {
        updatedAt = LocalDateTime.now();
    }

    public Lancamento() {}

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getDescricao() { return descricao; }
    public void setDescricao(String descricao) { this.descricao = descricao; }
    public BigDecimal getValor() { return valor; }
    public void setValor(BigDecimal valor) { this.valor = valor; }
    public TipoLancamento getTipo() { return tipo; }
    public void setTipo(TipoLancamento tipo) { this.tipo = tipo; }
    public LocalDate getData() { return data; }
    public void setData(LocalDate data) { this.data = data; }
    public Usuario getUsuario() { return usuario; }
    public void setUsuario(Usuario usuario) { this.usuario = usuario; }
    public Categoria getCategoria() { return categoria; }
    public void setCategoria(Categoria categoria) { this.categoria = categoria; }
    public LocalDateTime getCreatedAt() { return createdAt; }
    public LocalDateTime getUpdatedAt() { return updatedAt; }
}
```

Novidades:

- `BigDecimal` → mapeia `NUMERIC(12,2)` (ideal para dinheiro, nunca use `double`);
- `LocalDate` → mapeia `DATE`;
- `@ManyToOne` → cria o relacionamento N:1. `@JoinColumn(name = "usuario_id")` aponta para a coluna FK. O relacionamento é **unidirecional**: o lançamento conhece o usuário, mas o usuário não precisa conhecer seus lançamentos — isso evita problemas de serialização;
- O padrão de `@ManyToOne` carrega a entidade relacionada **junto** com a consulta (EAGER). Para este projeto, isso simplifica o código (podemos montar o DTO no Controller com segurança). Em sistemas com listas enormes, usaríamos `FetchType.LAZY` + `fetch join` (tema avançado, ver Fase 11).

### Passo 5 — Criar os repositories

`backend/src/main/java/com/financeiro/repository/CategoriaRepository.java`:

```java
package com.financeiro.repository;

import com.financeiro.entity.Categoria;
import org.springframework.data.jpa.repository.JpaRepository;

public interface CategoriaRepository extends JpaRepository<Categoria, Long> {
}
```

`UsuarioRepository.java`:

```java
package com.financeiro.repository;

import com.financeiro.entity.Usuario;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface UsuarioRepository extends JpaRepository<Usuario, Long> {

    Optional<Usuario> findByEmail(String email);

    boolean existsByEmail(String email);
}
```

`LancamentoRepository.java`:

```java
package com.financeiro.repository;

import com.financeiro.entity.Lancamento;
import org.springframework.data.jpa.repository.JpaRepository;

public interface LancamentoRepository extends JpaRepository<Lancamento, Long> {
}
```

**Explicação:** não escrevemos `save`, `findById`, `delete` — o `JpaRepository` já os fornece. Métodos como `findByEmail` são criados apenas **declarando o nome**: o Spring Data JPA interpreta `findBy` + campo e monta a consulta sozinho.

> Na Fase 9 e Fase 10 criaremos consultas mais específicas (`findByUsuarioId`, somas por período, etc.).

### Passo 6 — Criar o DTO de Categoria

`backend/src/main/java/com/financeiro/dto/CategoriaDTO.java`:

```java
package com.financeiro.dto;

import com.financeiro.entity.Categoria;
import com.financeiro.entity.TipoLancamento;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;

public class CategoriaDTO {

    private Long id;

    @NotBlank(message = "O nome é obrigatório")
    @Size(max = 100, message = "O nome deve ter no máximo 100 caracteres")
    private String nome;

    @NotNull(message = "O tipo é obrigatório")
    private TipoLancamento tipo;

    public CategoriaDTO() {}

    public static CategoriaDTO fromEntity(Categoria categoria) {
        CategoriaDTO dto = new CategoriaDTO();
        dto.id = categoria.getId();
        dto.nome = categoria.getNome();
        dto.tipo = categoria.getTipo();
        return dto;
    }

    public Categoria toEntity() {
        return new Categoria(nome, tipo);
    }

    // getters e setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getNome() { return nome; }
    public void setNome(String nome) { this.nome = nome; }
    public TipoLancamento getTipo() { return tipo; }
    public void setTipo(TipoLancamento tipo) { this.tipo = tipo; }
}
```

- `fromEntity(...)` → converte uma entidade em DTO para a resposta;
- `toEntity()` → converte o DTO (vindo do cliente) em entidade;
- As anotações `@NotBlank`, `@Size`, `@NotNull` validam os dados **antes** de chegar ao Service (detalhe na seção Validation).

### Passo 7 — Criar as exceções e o tratamento de erros

`backend/src/main/java/com/financeiro/exception/ResourceNotFoundException.java`:

```java
package com.financeiro.exception;

public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

`backend/src/main/java/com/financeiro/exception/DuplicateResourceException.java`:

```java
package com.financeiro.exception;

public class DuplicateResourceException extends RuntimeException {
    public DuplicateResourceException(String message) {
        super(message);
    }
}
```

`backend/src/main/java/com/financeiro/dto/ErrorResponse.java`:

```java
package com.financeiro.dto;

import java.time.LocalDateTime;
import java.util.List;

public record ErrorResponse(
        LocalDateTime timestamp,
        int status,
        String error,
        String message,
        String path,
        List<FieldViolation> fieldErrors
) {
    public record FieldViolation(String campo, String mensagem) {}
}
```

`backend/src/main/java/com/financeiro/exception/GlobalExceptionHandler.java`:

```java
package com.financeiro.exception;

import com.financeiro.dto.ErrorResponse;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.context.request.WebRequest;

import java.time.LocalDateTime;
import java.util.List;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ResourceNotFoundException ex, WebRequest request) {
        return build(HttpStatus.NOT_FOUND, ex.getMessage(), request);
    }

    @ExceptionHandler(DuplicateResourceException.class)
    public ResponseEntity<ErrorResponse> handleDuplicate(DuplicateResourceException ex, WebRequest request) {
        return build(HttpStatus.CONFLICT, ex.getMessage(), request);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex, WebRequest request) {
        List<ErrorResponse.FieldViolation> errors = ex.getBindingResult()
                .getFieldErrors()
                .stream()
                .map(field -> new ErrorResponse.FieldViolation(field.getField(), field.getDefaultMessage()))
                .toList();

        ErrorResponse body = new ErrorResponse(
                LocalDateTime.now(),
                HttpStatus.BAD_REQUEST.value(),
                "Bad Request",
                "Dados inválidos",
                request.getDescription(false),
                errors
        );
        return ResponseEntity.badRequest().body(body);
    }

    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<ErrorResponse> handleDataIntegrity(DataIntegrityViolationException ex, WebRequest request) {
        return build(HttpStatus.CONFLICT, "Conflito com os dados existentes.", request);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGeneric(Exception ex, WebRequest request) {
        return build(HttpStatus.INTERNAL_SERVER_ERROR, "Erro interno do servidor.", request);
    }

    private ResponseEntity<ErrorResponse> build(HttpStatus status, String message, WebRequest request) {
        ErrorResponse body = new ErrorResponse(
                LocalDateTime.now(),
                status.value(),
                status.getReasonPhrase(),
                message,
                request.getDescription(false),
                List.of()
        );
        return ResponseEntity.status(status).body(body);
    }
}
```

**Como funciona:** com `@RestControllerAdvice`, o Spring redireciona as exceções para os métodos correspondentes. Assim o Controller fica limpo — não repete `try/catch` em cada endpoint — e **toda** resposta de erro tem o mesmo formato.

### Passo 8 — Configurar o CORS

`backend/src/main/java/com/financeiro/config/CorsConfig.java`:

```java
package com.financeiro.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class CorsConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("http://localhost:3000")
                .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
                .allowedHeaders("*");
    }
}
```

**O que é CORS?** O navegador bloqueia requisições para um domínio diferente do da página atual. Como o Front-end roda em `localhost:3000` e a API em `localhost:8080`, liberamos aqui a origem do nosso Front-end. Sem isso, o React receberia erro de CORS. A configuração de produção será diferente (Fase 12).

### Passo 9 — Criar o Service de Categoria

`backend/src/main/java/com/financeiro/service/CategoriaService.java`:

```java
package com.financeiro.service;

import com.financeiro.entity.Categoria;
import com.financeiro.exception.ResourceNotFoundException;
import com.financeiro.repository.CategoriaRepository;
import org.springframework.data.domain.Sort;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class CategoriaService {

    private final CategoriaRepository repository;

    public CategoriaService(CategoriaRepository repository) {
        this.repository = repository;
    }

    public List<Categoria> listar() {
        return repository.findAll(Sort.by("nome"));
    }

    public Categoria buscar(Long id) {
        return repository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Categoria não encontrada"));
    }

    public Categoria criar(Categoria categoria) {
        return repository.save(categoria);
    }

    public Categoria atualizar(Long id, Categoria dados) {
        Categoria categoria = buscar(id);
        categoria.setNome(dados.getNome());
        categoria.setTipo(dados.getTipo());
        return repository.save(categoria);
    }

    public void excluir(Long id) {
        Categoria categoria = buscar(id);
        repository.delete(categoria);
    }
}
```

Explicações:

- `@Service` → marca a classe como camada de negócio;
- **Injeção de dependência:** o Spring cria o `CategoriaRepository` e entrega no construtor (`private final` + construtor). Não usamos `new`. Isso facilita testes (Fase 11);
- `orElseThrow(...)` → se o registro não existir, lança a exceção que o `GlobalExceptionHandler` converte em `404`.

### Passo 10 — Criar o Controller de Categoria

`backend/src/main/java/com/financeiro/controller/CategoriaController.java`:

```java
package com.financeiro.controller;

import com.financeiro.dto.CategoriaDTO;
import com.financeiro.entity.Categoria;
import com.financeiro.service.CategoriaService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/categorias")
public class CategoriaController {

    private final CategoriaService service;

    public CategoriaController(CategoriaService service) {
        this.service = service;
    }

    @GetMapping
    public ResponseEntity<List<CategoriaDTO>> listar() {
        List<CategoriaDTO> categorias = service.listar()
                .stream()
                .map(CategoriaDTO::fromEntity)
                .toList();
        return ResponseEntity.ok(categorias);
    }

    @GetMapping("/{id}")
    public ResponseEntity<CategoriaDTO> buscar(@PathVariable Long id) {
        CategoriaDTO dto = CategoriaDTO.fromEntity(service.buscar(id));
        return ResponseEntity.ok(dto);
    }

    @PostMapping
    public ResponseEntity<CategoriaDTO> criar(@Valid @RequestBody CategoriaDTO dto) {
        CategoriaDTO criada = CategoriaDTO.fromEntity(service.criar(dto.toEntity()));
        return ResponseEntity.status(HttpStatus.CREATED).body(criada);
    }

    @PutMapping("/{id}")
    public ResponseEntity<CategoriaDTO> atualizar(@PathVariable Long id, @Valid @RequestBody CategoriaDTO dto) {
        CategoriaDTO atualizada = CategoriaDTO.fromEntity(service.atualizar(id, dto.toEntity()));
        return ResponseEntity.ok(atualizada);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> excluir(@PathVariable Long id) {
        service.excluir(id);
        return ResponseEntity.noContent().build();
    }
}
```

Explicações:

- `@RestController` + `@RequestMapping("/api/categorias")` → base de todas as rotas de categoria;
- `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping` → mapeiam cada método HTTP;
- `@PathVariable Long id` → pega o `{id}` da URL;
- `@RequestBody` → converte o JSON recebido no DTO;
- `@Valid` → ativa as validações do DTO (Passo 6);
- `ResponseEntity` → controla o status HTTP da resposta.

## Código

Todos os arquivos criados nesta fase e seus caminhos:

```text
backend/src/main/java/com/financeiro/
├── entity/TipoLancamento.java
├── entity/Categoria.java
├── entity/Usuario.java
├── entity/Lancamento.java
├── repository/CategoriaRepository.java
├── repository/UsuarioRepository.java
├── repository/LancamentoRepository.java
├── dto/CategoriaDTO.java
├── dto/ErrorResponse.java
├── exception/ResourceNotFoundException.java
├── exception/DuplicateResourceException.java
├── exception/GlobalExceptionHandler.java
├── config/CorsConfig.java
├── service/CategoriaService.java
└── controller/CategoriaController.java
```

## Como testar

Rode a aplicação:

```bash
cd backend
./mvnw spring-boot:run
```

O Spring Boot irá **validar** o banco automaticamente na inicialização (`ddl-auto=validate` apenas no perfil prod; no dev, `none`). Verifique se o console mostra a conexão sem erros.

Agora teste a API com o **Thunder Client** (VS Code), **Postman** ou `curl`:

```bash
# Listar categorias (deve trazer os inserts da Fase 3)
curl http://localhost:8080/api/categorias

# Buscar categoria 1
curl http://localhost:8080/api/categorias/1

# Criar uma categoria
curl -X POST http://localhost:8080/api/categorias \
  -H "Content-Type: application/json" \
  -d '{"nome":"Saúde","tipo":"DESPESA"}'

# Testar validação (deve retornar 400)
curl -X POST http://localhost:8080/api/categorias \
  -H "Content-Type: application/json" \
  -d '{"nome":"","tipo":"DESPESA"}'

# Testar erro 404
curl http://localhost:8080/api/categorias/999
```

Respostas esperadas:

```json
// GET /api/categorias
[{"id":1,"nome":"Salário","tipo":"RECEITA"}, ...]

// POST inválido → 400
{
  "timestamp": "...",
  "status": 400,
  "error": "Bad Request",
  "message": "Dados inválidos",
  "path": "/api/categorias",
  "fieldErrors": [{"campo":"nome","mensagem":"O nome é obrigatório"}]
}

// GET /api/categorias/999 → 404
{"timestamp":"...","status":404,"error":"Not Found","message":"Categoria não encontrada","path":"/api/categorias/999","fieldErrors":[]}
```

## Erros comuns

| Erro                                                | Causa e solução                                                          |
| --------------------------------------------------- | ------------------------------------------------------------------------ |
| `Failed to determine a suitable driver`             | Falta a dependência `postgresql` no `pom.xml`                            |
| `Connection refused ... 5432`                        | PostgreSQL não está rodando; inicie com `brew services start postgresql@16` ou o serviço do Windows |
| `password authentication failed`                    | Senha errada; exporte `DB_PASSWORD` correto (Passo 2)                    |
| `relation "categoria" does not exist`               | Script da Fase 3 não foi executado no banco `gestao_financeira`          |
| `value "DESPESA" is not of type tipo_lancamento`     | O ENUM não foi criado; rode o `02-criar-tabelas.sql`                     |
| `Invalid property 'createdAt'`/`Failed to convert`   | Datas/coleções não mapeadas; confira as anotações das entidades          |
| `401/403` ao chamar qualquer rota                   | Você adicionou Spring Security na criação do projeto. Remova a dependência até a Fase 8 |
| JSON com enum como número (`0`, `1`)                | Falta `@Enumerated(EnumType.STRING)`; JSON deve trazer `"RECEITA"`       |

## Boas práticas

- **Nunca** exponha a entity diretamente na resposta — sempre use DTO;
- Coloque **validação** no DTO (`@NotBlank`, `@Email`) e **regras de negócio** no Service;
- `Controller` fino, `Service` com regras, `Repository` só com acesso a dados;
- Use **injeção por construtor** (`private final` + construtor) — testável e clara;
- Use **`BigDecimal`** para dinheiro, nunca `double`;
- Configure o banco por **profiles** (dev/prod) e variáveis de ambiente;
- Deixe `show-sql=true` apenas em desenvolvimento.

## Critérios de conclusão

Ao finalizar esta fase, eu devo conseguir:

- [ ] Explicar o papel de Entity, Repository, Service, Controller e DTO;
- [ ] Explicar o caminho de uma requisição através das camadas;
- [ ] Criar uma entidade mapeada com JPA a partir de uma tabela existente;
- [ ] Criar um repository sem escrever consultas manuais;
- [ ] Explicar por que usamos DTO em vez de retornar a entity;
- [ ] Configurar o banco com profiles e variáveis de ambiente;
- [ ] Explicar como o `GlobalExceptionHandler` padroniza erros;
- [ ] Explicar por que o CORS é necessário;
- [ ] Chamar os endpoints de categoria e interpretar as respostas.

## Checklist

- [ ] `pom.xml` com as dependências corretas;
- [ ] `application.properties` + profiles dev/prod criados;
- [ ] Enum `TipoLancamento` criado;
- [ ] Entidades `Usuario`, `Categoria`, `Lancamento` criadas;
- [ ] Repositories criados;
- [ ] `CategoriaDTO` com validações criado;
- [ ] Exceções e `GlobalExceptionHandler` criados;
- [ ] `CorsConfig` criado;
- [ ] `CategoriaService` e `CategoriaController` criados;
- [ ] API responde GET/POST/PUT/DELETE de categorias;
- [ ] Validação e erros testados (400, 404);
- [ ] Checklist marcado no `PROGRESSO.md`.

---

**Próxima fase:** [05-crud.md](05-crud.md) — vamos completar o CRUD de `Usuario` e `Lancamento` e detalhar todos os endpoints.

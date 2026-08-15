# Fase 8 — Autenticação e Autorização

> **Objetivo:** proteger o sistema com cadastro, login, hash de senha e **JWT**, usando **Spring Security** no Back-end e rotas protegidas no Front-end.

---

## Objetivo

Até aqui qualquer pessoa podia criar lançamentos e ver todos os dados da API. Nesta fase implementamos o controle de acesso: o usuário se cadastra, faz login, recebe um **token JWT**, e todas as rotas passam a exigir esse token. Além disso, vamos garantir que cada usuário só acesse o sistema com credenciais válidas — a regra "cada usuário vê só seus dados" será reforçada na Fase 9.

## O que vamos aprender

- O que é **Spring Security** e como ele protege as rotas;
- O que é **JWT** e por que é ideal para APIs stateless;
- Como gerar **hash** de senha e verificar com BCrypt;
- Como criar um **filter** de autenticação que valida o token em cada requisição;
- O que são **roles** e como usar autorização com `@PreAuthorize`;
- Como o **Front-end** armazena o token, protege rotas e trata sessão;
- Diferença entre autenticação (quem é você) e autorização (o que você pode fazer).

## Pré-requisitos

- Fases 4 a 7 concluídas (Back-end + Front-end funcionando);
- Banco com a coluna `role` na tabela `usuario` (ver nota na Fase 3).

## Conceitos

### Autenticação vs Autorização

- **Autenticação:** provar **quem** você é (login com e-mail e senha);
- **Autorização:** o que você pode fazer depois de autenticado (ex.: só o `ADMIN` exclui usuários).

### O que é JWT?

JWT (**JSON Web Token**) é um token que carrega dados (claims) assinados digitalmente. Ele tem três partes separadas por ponto:

```text
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhbmFAZW1haWwuY29tIn0.xxxxxxxx
└──────┬─────┘ └────────┬─────────┘  └──────┬──────┘
   header           payload           assinatura
```

- **Header:** algoritmo usado (`HS256`);
- **Payload:** os dados (subject = e-mail, id, nome, role, expiração);
- **Assinatura:** garante que o token **não foi adulterado** — só quem tem o segredo consegue criá-la.

Como a assinatura usa o **segredo** do servidor, o Back-end pode confiar no conteúdo do token sem consultar o banco a cada requisição. Isso torna a API **stateless** (não guarda sessão no servidor).

### O fluxo de autenticação

```text
1. Usuário envia e-mail + senha  →  POST /api/auth/login
2. Back-end confere a senha (hash) e gera um JWT
3. Back-end responde: { token, id, nome, email }
4. Front-end guarda o token
5. Toda requisição seguinte envia:  Authorization: Bearer <token>
6. Um filter do Spring valida o token e "loga" o usuário na requisição
```

### Por que JWT e não sessão?

- APIs usadas por múltiplos clientes (web, mobile) precisam de autenticação **sem estado**;
- O Front-end guarda o token e o envia em cada chamada — o servidor não guarda sessão em memória (ótimo para escalar).

> **Logout:** como não há sessão no servidor, "logout" no JWT significa simplesmente **descartar o token no cliente**. É por isso que usamos tokens com tempo de expiração curto.

### O que é o Spring Security?

É o framework de segurança padrão do Spring. Ele intercepta as requisições HTTP e decide quem pode acessar cada rota. Vamos usá-lo de forma personalizada: em vez do formulário de login padrão, validaremos o **JWT** em um filter.

> Com o Spring Boot 4, o projeto usa o **Spring Security 7**. As classes que usaremos aqui (`SecurityFilterChain`, `@EnableWebSecurity`, `@EnableMethodSecurity`, `BadCredentialsException`) permanecem as mesmas da versão 6.

### O que são roles?

Roles são papéis que definem permissões. No MVP temos:

- `USER` — padrão de todo cadastro;
- `ADMIN` — acesso administrativo (ex.: excluir usuários).

Elas são usadas na **autorização**: determinadas rotas exigem um papel específico.

---

## Estrutura

Arquivos **Back-end** (novos/modificados):

```text
backend/src/main/java/com/financeiro/
├── config/SecurityConfig.java          ← novo
├── security/JwtService.java            ← novo
├── security/JwtAuthenticationFilter.java ← novo
├── entity/Role.java                    ← novo (enum)
├── entity/Usuario.java                 ← modificado (campo role)
├── dto/RegistrarDTO.java               ← novo
├── dto/LoginDTO.java                   ← novo
├── dto/AuthResponseDTO.java            ← novo
├── service/AuthService.java            ← novo
├── controller/AuthController.java      ← novo
└── exception/GlobalExceptionHandler.java ← modificado (401)

backend/pom.xml                          ← + spring-boot-starter-security + jjwt
backend/src/main/resources/application.properties ← + app.jwt.*
```

Arquivos **Front-end**:

```text
frontend/src/
├── services/api.ts                     ← modificado (interceptor de token + 401)
├── services/authService.ts             ← novo
├── utils/jwt.ts                        ← novo
├── context/AuthContext.tsx             ← novo
├── components/ProtectedRoute.tsx       ← novo
├── components/Sidebar.tsx              ← modificado (nome + logout)
├── app/layout.tsx                      ← modificado (envolve com AuthProvider)
├── app/(auth)/login/page.tsx           ← novo (tela de login)
├── app/(auth)/registrar/page.tsx       ← novo (tela de cadastro)
├── app/(app)/layout.tsx                ← modificado (protege com ProtectedRoute)
├── app/(app)/lancamentos/page.tsx      ← modificado (usa usuario.id)
└── styles/global.css                   ← modificado (estilos do formulário de login)
```

## Passo a passo

### Passo 1 — Adicionar as dependências no Back-end

No **`backend/pom.xml`**:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.5</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.5</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.5</version>
    <scope>runtime</scope>
</dependency>
```

- `spring-boot-starter-security` → traz o framework de segurança;
- `jjwt-api`/`jjwt-impl`/`jjwt-jackson` → biblioteca para gerar e validar JWTs.

### Passo 2 — Configurar o segredo e a expiração do JWT

No **`backend/src/main/resources/application.properties`**, adicione:

```properties
app.jwt.secret=${JWT_SECRET:desenvolvimento_segredo_temporario_com_pelo_menos_32_caracteres!}
app.jwt.expiration=3600000
```

- `app.jwt.expiration=3600000` → 1 hora em milissegundos;
- O segredo vem da variável de ambiente `JWT_SECRET`. Gere um segredo forte:

```bash
openssl rand -base64 64
export JWT_SECRET="valor_gerado_acima"
```

> **Segurança:** o segredo JWT é como uma assinatura digital — se vazar, qualquer um pode forjar tokens. **Nunca** o coloque no Git. Em produção (Fase 12), ele será uma variável de ambiente obrigatória.

### Passo 3 — Criar o enum Role e atualizar a entidade Usuario

**`entity/Role.java`**:

```java
package com.financeiro.entity;

public enum Role {
    USER,
    ADMIN
}
```

Adicione o campo à **`entity/Usuario.java`**:

```java
import com.financeiro.entity.Role;
...
    @Column(nullable = false, length = 20)
    private Role role = Role.USER;
...
    public Role getRole() { return role; }
    public void setRole(Role role) { this.role = role; }
```

### Passo 4 — Criar o JwtService

**`security/JwtService.java`**:

```java
package com.financeiro.security;

import com.financeiro.entity.Usuario;
import io.jsonwebtoken.JwtException;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.io.Decoders;
import io.jsonwebtoken.security.Keys;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

import javax.crypto.SecretKey;
import java.util.Date;

@Service
public class JwtService {

    @Value("${app.jwt.secret}")
    private String secret;

    @Value("${app.jwt.expiration}")
    private long expiration;

    private SecretKey getSigningKey() {
        byte[] keyBytes = Decoders.BASE64.decode(secret);
        return Keys.hmacShaKeyFor(keyBytes);
    }

    public String generateToken(Usuario usuario) {
        Date agora = new Date();
        Date expira = new Date(agora.getTime() + expiration);

        return Jwts.builder()
                .subject(usuario.getEmail())
                .claim("id", usuario.getId())
                .claim("nome", usuario.getNome())
                .claim("role", usuario.getRole().name())
                .issuedAt(agora)
                .expiration(expira)
                .signWith(getSigningKey())
                .compact();
    }

    public String extractEmail(String token) {
        return Jwts.parser()
                .verifyWith(getSigningKey())
                .build()
                .parseSignedClaims(token)
                .getPayload()
                .getSubject();
    }

    public boolean isValid(String token) {
        try {
            Jwts.parser().verifyWith(getSigningKey()).build().parseSignedClaims(token);
            return true;
        } catch (JwtException | IllegalArgumentException e) {
            return false;
        }
    }
}
```

Explicação:

- `generateToken` monta o JWT com os dados do usuário e a **expiração**;
- `extractEmail` lê o e-mail (subject) do token validado;
- `isValid` tenta validar a assinatura — se o token foi adulterado ou expirou, retorna `false`.

### Passo 5 — Criar o filtro de autenticação

**`security/JwtAuthenticationFilter.java`**:

```java
package com.financeiro.security;

import com.financeiro.entity.Usuario;
import com.financeiro.repository.UsuarioRepository;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.util.List;

@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UsuarioRepository usuarioRepository;

    public JwtAuthenticationFilter(JwtService jwtService, UsuarioRepository usuarioRepository) {
        this.jwtService = jwtService;
        this.usuarioRepository = usuarioRepository;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        String header = request.getHeader("Authorization");

        if (header == null || !header.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        String token = header.substring(7);

        if (jwtService.isValid(token)) {
            String email = jwtService.extractEmail(token);
            usuarioRepository.findByEmail(email).ifPresent(usuario -> {
                var authentication = new UsernamePasswordAuthenticationToken(
                        usuario,
                        null,
                        List.of(new SimpleGrantedAuthority("ROLE_" + usuario.getRole().name()))
                );
                SecurityContextHolder.getContext().setAuthentication(authentication);
            });
        }

        filterChain.doFilter(request, response);
    }
}
```

Este filter roda **antes** de cada requisição:

1. Lê o header `Authorization: Bearer <token>`;
2. Se o token é válido, busca o usuário no banco;
3. Coloca o usuário no **SecurityContext** (o "quem está logado" da requisição);
4. `SimpleGrantedAuthority("ROLE_USER")` → é isso que habilita o `hasRole('USER')` da autorização.

### Passo 6 — Criar a configuração de segurança

**`config/SecurityConfig.java`**:

```java
package com.financeiro.config;

import com.financeiro.security.JwtAuthenticationFilter;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtAuthenticationFilter;

    public SecurityConfig(JwtAuthenticationFilter jwtAuthenticationFilter) {
        this.jwtAuthenticationFilter = jwtAuthenticationFilter;
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .cors(Customizer.withDefaults())
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers(HttpMethod.OPTIONS, "/**").permitAll()
                .anyRequest().authenticated()
            )
            .exceptionHandling(ex -> ex.authenticationEntryPoint((request, response, authException) -> {
                response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
                response.setContentType("application/json");
                response.getWriter().write("{\"message\":\"Não autenticado. Informe o token.\"}");
            }))
            .addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }
}
```

Explicando cada parte:

- `csrf().disable()` → CSRF protege contra ataques usando **cookies**; com JWT no header (e sem cookies), não é necessário no MVP;
- `cors(Customizer.withDefaults())` → reaproveita o `CorsConfig` da Fase 4 (a origem `localhost:3000`);
- `STATELESS` → não cria sessão HTTP (coerente com JWT);
- `/api/auth/**` é **público** (cadastro e login); todo o resto exige autenticação;
- `OPTIONS` liberado → o navegador envia um "preflight" antes de requisições cross-origin;
- `authenticationEntryPoint` → devolve **401** quando o token está ausente/inválido;
- `addFilterBefore(...)` → nosso filter roda antes do filtro padrão de autenticação.

### Passo 7 — Criar os DTOs de autenticação

**`dto/RegistrarDTO.java`**:

```java
package com.financeiro.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public class RegistrarDTO {

    @NotBlank(message = "O nome é obrigatório")
    @Size(max = 100, message = "O nome deve ter no máximo 100 caracteres")
    private String nome;

    @NotBlank(message = "O e-mail é obrigatório")
    @Email(message = "E-mail inválido")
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

**`dto/LoginDTO.java`**:

```java
package com.financeiro.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;

public class LoginDTO {

    @NotBlank(message = "O e-mail é obrigatório")
    @Email(message = "E-mail inválido")
    private String email;

    @NotBlank(message = "A senha é obrigatória")
    private String senha;

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public String getSenha() { return senha; }
    public void setSenha(String senha) { this.senha = senha; }
}
```

**`dto/AuthResponseDTO.java`**:

```java
package com.financeiro.dto;

public record AuthResponseDTO(String token, Long id, String nome, String email) {}
```

### Passo 8 — Criar o AuthService

**`service/AuthService.java`**:

```java
package com.financeiro.service;

import com.financeiro.dto.AuthResponseDTO;
import com.financeiro.dto.LoginDTO;
import com.financeiro.dto.RegistrarDTO;
import com.financeiro.entity.Role;
import com.financeiro.entity.Usuario;
import com.financeiro.exception.DuplicateResourceException;
import com.financeiro.repository.UsuarioRepository;
import com.financeiro.security.JwtService;
import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

@Service
public class AuthService {

    private final UsuarioRepository usuarioRepository;
    private final PasswordEncoder passwordEncoder;
    private final JwtService jwtService;

    public AuthService(UsuarioRepository usuarioRepository,
                       PasswordEncoder passwordEncoder,
                       JwtService jwtService) {
        this.usuarioRepository = usuarioRepository;
        this.passwordEncoder = passwordEncoder;
        this.jwtService = jwtService;
    }

    public AuthResponseDTO registrar(RegistrarDTO dto) {
        if (usuarioRepository.existsByEmail(dto.getEmail())) {
            throw new DuplicateResourceException("Já existe um usuário com este e-mail");
        }

        Usuario usuario = new Usuario(dto.getNome(), dto.getEmail(), passwordEncoder.encode(dto.getSenha()));
        usuario.setRole(Role.USER);

        return toResponse(usuarioRepository.save(usuario));
    }

    public AuthResponseDTO login(LoginDTO dto) {
        Usuario usuario = usuarioRepository.findByEmail(dto.getEmail())
                .orElseThrow(() -> new BadCredentialsException("E-mail ou senha inválidos"));

        if (!passwordEncoder.matches(dto.getSenha(), usuario.getSenha())) {
            throw new BadCredentialsException("E-mail ou senha inválidos");
        }

        return toResponse(usuario);
    }

    private AuthResponseDTO toResponse(Usuario usuario) {
        return new AuthResponseDTO(
                jwtService.generateToken(usuario),
                usuario.getId(),
                usuario.getNome(),
                usuario.getEmail()
        );
    }
}
```

Pontos de segurança:

- **`passwordEncoder.matches`** compara a senha digitada com o hash **sem nunca comparar textos puros**;
- Mensagem de erro idêntica para "usuário não existe" e "senha errada" → **não entregamos** ao atacante qual parte estava errada;
- `BadCredentialsException` será convertida em **401**.

### Passo 9 — Criar o AuthController

**`controller/AuthController.java`**:

```java
package com.financeiro.controller;

import com.financeiro.dto.AuthResponseDTO;
import com.financeiro.dto.LoginDTO;
import com.financeiro.dto.RegistrarDTO;
import com.financeiro.service.AuthService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/auth")
public class AuthController {

    private final AuthService service;

    public AuthController(AuthService service) {
        this.service = service;
    }

    @PostMapping("/registrar")
    public ResponseEntity<AuthResponseDTO> registrar(@Valid @RequestBody RegistrarDTO dto) {
        return ResponseEntity.status(HttpStatus.CREATED).body(service.registrar(dto));
    }

    @PostMapping("/login")
    public ResponseEntity<AuthResponseDTO> login(@Valid @RequestBody LoginDTO dto) {
        return ResponseEntity.ok(service.login(dto));
    }
}
```

### Passo 10 — Tratar o 401 no GlobalExceptionHandler

Adicione este método ao **`exception/GlobalExceptionHandler.java`**:

```java
@ExceptionHandler(BadCredentialsException.class)
public ResponseEntity<ErrorResponse> handleBadCredentials(BadCredentialsException ex, WebRequest request) {
    return build(HttpStatus.UNAUTHORIZED, ex.getMessage(), request);
}
```

E o import:

```java
import org.springframework.security.authentication.BadCredentialsException;
```

### Passo 11 — Usar autorização com roles (exemplo)

Para demonstrar **autorização**, proteja a exclusão de usuários exigindo o papel `ADMIN`. No **`controller/UsuarioController.java`**:

```java
@PreAuthorize("hasRole('ADMIN')")
@DeleteMapping("/{id}")
public ResponseEntity<Void> excluir(@PathVariable Long id) {
    service.excluir(id);
    return ResponseEntity.noContent().build();
}
```

Com o import `org.springframework.security.access.prepost.PreAuthorize`.

**Como testar roles:** crie um segundo usuário e, no banco, promova um deles a ADMIN:

```sql
UPDATE usuario SET role = 'ADMIN' WHERE email = 'admin@email.com';
```

Depois compare: o token de um `USER` recebe **403** ao tentar `DELETE /api/usuarios/{id}`; o token de um `ADMIN` consegue.

---

### Passo 12 — Front-end: token no Axios

Atualize **`frontend/src/services/api.ts`** para guardar o token, enviá-lo em toda requisição e reagir a 401:

```ts
import axios from 'axios';

const TOKEN_KEY = 'token';

export function getToken(): string | null {
  return localStorage.getItem(TOKEN_KEY);
}

export function setToken(token: string | null) {
  if (token) {
    localStorage.setItem(TOKEN_KEY, token);
  } else {
    localStorage.removeItem(TOKEN_KEY);
  }
}

const api = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL ?? 'http://localhost:8080/api'
});

api.interceptors.request.use((config) => {
  const token = getToken();
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      setToken(null);
      window.location.href = '/login';
    }
    const mensagem = error.response?.data?.message ?? 'Erro inesperado. Tente novamente.';
    return Promise.reject(new Error(mensagem));
  }
);

export default api;
```

- **Interceptor de requisição:** injeta `Authorization: Bearer <token>` em **todas** as chamadas automaticamente (por isso escolhemos Axios na Fase 7);
- **401:** token ausente/expirado → limpa o token e manda para o login.

> **Sobre armazenamento:** usamos `localStorage` por simplicidade, com token de **curta duração** (1h) e HTTPS em produção. Um cookie `httpOnly` é mais seguro contra XSS, porém exige lidar com CSRF — melhoria documentada no fim da fase.

### Passo 13 — Front-end: utilitário para ler o JWT

**`frontend/src/utils/jwt.ts`**:

```ts
export interface TokenPayload {
  sub: string;   // e-mail
  id: number;
  nome: string;
  role: string;
  exp: number;
}

export function decodificarToken(token: string): TokenPayload | null {
  try {
    const payload = token.split('.')[1];
    const base64 = payload.replace(/-/g, '+').replace(/_/g, '/');
    return JSON.parse(atob(base64));
  } catch {
    return null;
  }
}
```

Só usamos isso para **restaurar a interface** (nome/email) ao recarregar a página. A **validação de verdade** é sempre do Back-end.

### Passo 14 — Front-end: contexto de autenticação

**`frontend/src/context/AuthContext.tsx`**:

```tsx
import { createContext, useContext, useEffect, useState, type ReactNode } from 'react';
import { authService, type AuthResponse } from '../services/authService';
import { getToken, setToken } from '../services/api';
import { decodificarToken } from '../utils/jwt';

interface AuthContextType {
  usuario: AuthResponse | null;
  carregando: boolean;
  login: (email: string, senha: string) => Promise<void>;
  registrar: (nome: string, email: string, senha: string) => Promise<void>;
  logout: () => void;
}

const AuthContext = createContext<AuthContextType | null>(null);

export function AuthProvider({ children }: { children: ReactNode }) {
  const [usuario, setUsuario] = useState<AuthResponse | null>(null);
  const [carregando, setCarregando] = useState(true);

  useEffect(() => {
    const token = getToken();
    if (token) {
      const payload = decodificarToken(token);
      if (payload) {
        setUsuario({ token, id: payload.id, nome: payload.nome, email: payload.sub });
      } else {
        setToken(null);
      }
    }
    setCarregando(false);
  }, []);

  async function login(email: string, senha: string) {
    const dados = await authService.login({ email, senha });
    setToken(dados.token);
    setUsuario(dados);
  }

  async function registrar(nome: string, email: string, senha: string) {
    const dados = await authService.registrar({ nome, email, senha });
    setToken(dados.token);
    setUsuario(dados);
  }

  function logout() {
    setToken(null);
    setUsuario(null);
  }

  return (
    <AuthContext.Provider value={{ usuario, carregando, login, registrar, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth(): AuthContextType {
  const contexto = useContext(AuthContext);
  if (!contexto) {
    throw new Error('useAuth deve ser usado dentro de AuthProvider');
  }
  return contexto;
}
```

O **contexto** é a forma "oficial" do React de compartilhar dados entre componentes sem repassar por props. Aqui ele guarda o usuário logado e as ações `login`/`logout`.

### Passo 15 — Front-end: service de autenticação

**`frontend/src/services/authService.ts`**:

```ts
import api from './api';

export interface LoginInput {
  email: string;
  senha: string;
}

export interface RegistrarInput {
  nome: string;
  email: string;
  senha: string;
}

export interface AuthResponse {
  token: string;
  id: number;
  nome: string;
  email: string;
}

export const authService = {
  async registrar(input: RegistrarInput): Promise<AuthResponse> {
    const { data } = await api.post<AuthResponse>('/auth/registrar', input);
    return data;
  },

  async login(input: LoginInput): Promise<AuthResponse> {
    const { data } = await api.post<AuthResponse>('/auth/login', input);
    return data;
  }
};
```

### Passo 16 — Front-end: rota protegida

No Next.js as rotas são pastas. Para proteger um grupo de rotas, criamos um componente `ProtectedRoute` e o usamos dentro do layout do grupo `(app)`. Em vez de `<Navigate>` (React Router), usamos `useRouter` do Next.js.

**`frontend/src/components/ProtectedRoute.tsx`**:

```tsx
'use client';

import { type ReactNode, useEffect } from 'react';
import { useRouter } from 'next/navigation';
import { useAuth } from '../context/AuthContext';
import { Loading } from './Loading';

export function ProtectedRoute({ children }: { children: ReactNode }) {
  const { usuario, carregando } = useAuth();
  const router = useRouter();

  useEffect(() => {
    if (!carregando && !usuario) {
      router.replace('/login');
    }
  }, [carregando, usuario, router]);

  if (carregando) return <Loading />;
  if (!usuario) return null;

  return <>{children}</>;
}
```

Sem token, o usuário é redirecionado ao login. Protegemos no Front-end para a experiência de uso; a **segurança real** é do Back-end.

### Passo 17 — Front-end: páginas de Login e Cadastro

As telas de login/cadastro ficam no **route group** `(auth)` — sem sidebar, e sem URL nova (`/login` e `/registrar`).

**`frontend/src/app/(auth)/login/page.tsx`**:

```tsx
'use client';

import { useState, type FormEvent } from 'react';
import Link from 'next/link';
import { useRouter } from 'next/navigation';
import { useAuth } from '../../../context/AuthContext';

export default function Login() {
  const { login } = useAuth();
  const router = useRouter();
  const [email, setEmail] = useState('');
  const [senha, setSenha] = useState('');
  const [erro, setErro] = useState<string | null>(null);

  async function handleSubmit(event: FormEvent) {
    event.preventDefault();
    setErro(null);
    try {
      await login(email, senha);
      router.replace('/');
    } catch (err) {
      setErro((err as Error).message);
    }
  }

  return (
    <form className="auth-form" onSubmit={handleSubmit}>
      <h1>Entrar</h1>
      {erro && <p className="erro">{erro}</p>}
      <input
        type="email"
        placeholder="E-mail"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        required
      />
      <input
        type="password"
        placeholder="Senha"
        value={senha}
        onChange={(e) => setSenha(e.target.value)}
        required
      />
      <button type="submit">Entrar</button>
      <p>Não tem conta? <Link href="/registrar">Cadastre-se</Link></p>
    </form>
  );
}
```

**`frontend/src/app/(auth)/registrar/page.tsx`** (mesmo padrão, com campo nome):

```tsx
'use client';

import { useState, type FormEvent } from 'react';
import Link from 'next/link';
import { useRouter } from 'next/navigation';
import { useAuth } from '../../../context/AuthContext';

export default function Register() {
  const { registrar } = useAuth();
  const router = useRouter();
  const [nome, setNome] = useState('');
  const [email, setEmail] = useState('');
  const [senha, setSenha] = useState('');
  const [erro, setErro] = useState<string | null>(null);

  async function handleSubmit(event: FormEvent) {
    event.preventDefault();
    setErro(null);
    try {
      await registrar(nome, email, senha);
      router.replace('/');
    } catch (err) {
      setErro((err as Error).message);
    }
  }

  return (
    <form className="auth-form" onSubmit={handleSubmit}>
      <h1>Criar conta</h1>
      {erro && <p className="erro">{erro}</p>}
      <input placeholder="Nome" value={nome} onChange={(e) => setNome(e.target.value)} required />
      <input type="email" placeholder="E-mail" value={email} onChange={(e) => setEmail(e.target.value)} required />
      <input type="password" placeholder="Senha (mínimo 6)" value={senha} onChange={(e) => setSenha(e.target.value)} required />
      <button type="submit">Criar conta</button>
      <p>Já tem conta? <Link href="/login">Entrar</Link></p>
    </form>
  );
}
```

> `router.replace('/')` envia para o Dashboard após o login; `Link` (de `next/link`) navega sem recarregar a página.

### Passo 18 — Front-end: layout protegido e Sidebar com usuário

Modifique o **`frontend/src/app/(app)/layout.tsx`** (criado na Fase 6) para proteger todo o grupo e envolver com `ProtectedRoute`:

```tsx
'use client';

import { Sidebar } from '../../components/Sidebar';
import { Header } from '../../components/Header';
import { ProtectedRoute } from '../../components/ProtectedRoute';

export default function AppLayout({ children }: { children: React.ReactNode }) {
  return (
    <ProtectedRoute>
      <div className="app">
        <Sidebar />
        <div className="main">
          <Header />
          <main className="content">{children}</main>
        </div>
      </div>
    </ProtectedRoute>
  );
}
```

Atualize **`frontend/src/components/Sidebar.tsx`** para mostrar o usuário e o logout (mantendo `Link` + `usePathname` da Fase 6):

```tsx
'use client';

import Link from 'next/link';
import { usePathname } from 'next/navigation';
import { useAuth } from '../context/AuthContext';
import './Sidebar.css';

const links = [
  { href: '/', label: 'Dashboard' },
  { href: '/lancamentos', label: 'Lançamentos' },
  { href: '/categorias', label: 'Categorias' }
];

export function Sidebar() {
  const { usuario, logout } = useAuth();
  const pathname = usePathname();

  return (
    <aside className="sidebar">
      <h1 className="sidebar-logo">Finanças</h1>
      <nav className="sidebar-nav">
        {links.map((link) => (
          <Link
            key={link.href}
            href={link.href}
            className={`sidebar-link ${pathname === link.href ? 'ativo' : ''}`}
          >
            {link.label}
          </Link>
        ))}
      </nav>
      <div className="sidebar-footer">
        <span>{usuario?.nome}</span>
        <button onClick={logout}>Sair</button>
      </div>
    </aside>
  );
}
```

### Passo 19 — Front-end: prover o AuthContext globalmente

No Next.js **não existe `App.tsx` com rotas** — o roteamento é por pastas. O `AuthProvider` é adicionado no **layout raiz**, que envolve todas as rotas (login, cadastro e área protegida).

Modifique **`frontend/src/app/layout.tsx`**:

```tsx
import type { Metadata } from 'next';
import { AuthProvider } from '../context/AuthContext';
import '../styles/global.css';

export const metadata: Metadata = {
  title: 'Sistema de Gestão Financeira',
  description: 'Controle suas receitas e despesas'
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="pt-BR">
      <body>
        <AuthProvider>{children}</AuthProvider>
      </body>
    </html>
  );
}
```

Mapa das rotas final:

```text
src/app/layout.tsx                     → envolve tudo com AuthProvider
src/app/(auth)/login/page.tsx          → /login      (sem autenticação)
src/app/(auth)/registrar/page.tsx      → /registrar  (sem autenticação)
src/app/(app)/layout.tsx               → protegido (ProtectedRoute + sidebar)
src/app/(app)/page.tsx                 → /           (Dashboard)
src/app/(app)/lancamentos/page.tsx     → /lancamentos
src/app/(app)/categorias/page.tsx      → /categorias
```

O grupo `(app)` fica protegido; o grupo `(auth)` fica público.

### Passo 20 — Front-end: usar o usuário logado nos lançamentos

Na **`frontend/src/app/(app)/lancamentos/page.tsx`**, substitua a constante `USUARIO_ATUAL` pelo id do usuário autenticado:

```tsx
'use client';

import { useAuth } from '../../../context/AuthContext';
...
export default function Lancamentos() {
  const { usuario } = useAuth();
  ...
  async function salvar(dados: { descricao: string; valor: number; tipo: 'RECEITA' | 'DESPESA'; data: string; categoriaId: number }) {
    const payload = { ...dados, usuarioId: usuario?.id };
    ...
  }
}
```

## Como testar

**Back-end:**

```bash
cd backend
export JWT_SECRET="$(openssl rand -base64 64)"
./mvnw spring-boot:run
```

Teste com `curl`:

```bash
# 1. Registrar
curl -X POST http://localhost:8080/api/auth/registrar \
  -H "Content-Type: application/json" \
  -d '{"nome":"Ana","email":"ana@email.com","senha":"123456"}'

# 2. Login (guarde o token da resposta)
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"ana@email.com","senha":"123456"}'

# 3. Sem token → 401
curl http://localhost:8080/api/categorias

# 4. Com token → 200
curl http://localhost:8080/api/categorias \
  -H "Authorization: Bearer SEU_TOKEN"

# 5. Senha errada → 401
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"ana@email.com","senha":"errada"}'
```

**Front-end:**

1. Rode `npm run dev`;
2. Acesse `/` → deve ser redirecionado para `/login`;
3. Crie uma conta, faça login;
4. Crie/edite/exclua categorias e lançamentos (agora autenticados);
5. Recarregue a página → a sessão é restaurada pelo token;
6. Clique em "Sair" → volta para o login;
7. Abra o DevTools → aba Network → confira o header `Authorization: Bearer ...` nas requisições.

## Erros comuns

| Erro                                            | Causa e solução                                              |
| ----------------------------------------------- | ------------------------------------------------------------ |
| `401` em todas as rotas após adicionar o Security | Esperado! As rotas agora exigem token; use `/api/auth/login` primeiro |
| `403 Forbidden` (token válido, sem permissão)    | Falta a role; é a diferença entre autenticação e autorização |
| `502 Bad Gateway`/`HS256 key too short`          | Segredo do JWT menor que 32 bytes; gere com `openssl rand -base64 64` |
| `401` com senha correta                          | `JWT_SECRET` mudou entre as requisições (token antigo inválido) — reinicie e gere novamente |
| `Failed to decode JWT`/`JWT expired`             | Token expirado (1h); faça login novamente                    |
| Filtro nunca executado                           | Confira `addFilterBefore(jwtAuthenticationFilter, ...)` no `SecurityConfig` |
| Login no React e nada acontece                   | Verifique se `AuthProvider` envolve as rotas no `App.tsx`     |
| Redireciona para `/login` em loop                | Token inválido armazenado; limpe o `localStorage` ou corrija o `decodificarToken` |

## Refresh token (conceito — melhoria futura)

O **access token** de 1 hora é suficiente para o MVP. Em aplicações maiores usa-se também um **refresh token**:

- Access token: curto (15–60 min);
- Refresh token: longo (ex.: 7 dias), pode ser revogado pelo servidor;
- Quando o access expira, o cliente chama `POST /api/auth/refresh` com o refresh token e recebe um novo access, sem o usuário redigitar a senha.

Custos: mais código, armazenamento/revogação do refresh token e mais superfície de ataque. Fica como **pós-MVP**.

## Boas práticas de segurança

- **Nunca** use senha em texto puro — sempre BCrypt;
- **Nunca** coloque `JWT_SECRET` no Git — só variável de ambiente;
- Use tokens de **curta duração** e exija **HTTPS** em produção;
- Não revele em mensagens de erro qual parte (e-mail/senha) falhou;
- O Front-end protege **rotas**, mas o **Back-end é a autoridade** final;
- Valide o token em **toda** requisição (nosso filter faz isso);
- `localStorage` + XSS: nunca renderize conteúdo não confiável como HTML;
- Revogue acesso excluindo/desativando o usuário no banco (o token expira em até 1h).

## Critérios de conclusão

Ao finalizar esta fase, eu devo conseguir:

- [ ] Explicar autenticação vs autorização;
- [ ] Explicar o que é um JWT e suas 3 partes;
- [ ] Explicar por que a API é stateless com JWT;
- [ ] Explicar o papel do `JwtAuthenticationFilter`;
- [ ] Explicar o que é role e como `@PreAuthorize` funciona;
- [ ] Explicar por que o logout com JWT é só descartar o token;
- [ ] Explicar os riscos do `localStorage` e as mitigações;
- [ ] Implementar registro, login e rotas protegidas no Front-end;
- [ ] Testar 401 sem token, 200 com token e 403 sem a role certa.

## Checklist

- [ ] Dependências de segurança e jjwt no `pom.xml`;
- [ ] `app.jwt.secret` e `app.jwt.expiration` configurados;
- [ ] `Role` e campo `role` na entidade `Usuario`;
- [ ] `JwtService` e `JwtAuthenticationFilter` criados;
- [ ] `SecurityConfig` com rotas públicas/protegidas;
- [ ] `AuthService`, `AuthController` e DTOs criados;
- [ ] `401` tratado no `GlobalExceptionHandler`;
- [ ] `@PreAuthorize` demonstrado com role ADMIN;
- [ ] `api.ts` com interceptor de token e 401;
- [ ] `AuthContext`, `ProtectedRoute`, Login e Register criados;
- [ ] Rotas protegidas no `App.tsx`;
- [ ] Logout funcionando;
- [ ] Testes do fluxo completo (registrar → login → CRUD → logout) realizados;
- [ ] Checklist marcado no `PROGRESSO.md`.

---

**Próxima fase:** [09-regras-de-negocio.md](09-regras-de-negocio.md) — vamos implementar as regras: usuário só vê os próprios dados, valor positivo, categoria compatível e mais.

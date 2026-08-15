# Fase 7 — Integração Front-end + Back-end

> **Objetivo:** conectar o React (Fase 6) à API Spring Boot (Fases 4 e 5) usando **Axios**, com uma camada de `services` e `hooks` que substitui os dados de exemplo por dados reais.

---

## Objetivo

Nesta fase o Front-end deixa de usar dados fictícios e passa a buscar, criar, editar e excluir dados **de verdade**, gravando no PostgreSQL através da API. A interface da Fase 6 continua a mesma — apenas a **origem dos dados** muda. Essa separação entre "tela" e "dados" é o coração de uma boa arquitetura Front-end.

## O que vamos aprender

- O que é um **client HTTP** e por que escolhemos **Axios** (em vez de `fetch`);
- Como criar um **API client** centralizado e os **services** por recurso;
- Como criar **hooks** (`useCategorias`, `useLancamentos`) que encapsulam estado, carregamento e erros;
- Como lidar com **headers**, **JSON** e **CORS**;
- Como tratar **erros** e mostrar **loading** na interface;
- Como usar **variáveis de ambiente** para configurar a URL da API.

## Pré-requisitos

- Fase 6 concluída (interface com componentes e páginas);
- Back-end rodando em `http://localhost:8080` (Fases 4 e 5);
- Banco `gestao_financeira` com dados (Fase 3).

## Conceitos

### O que é um client HTTP?

É o código que faz as requisições ao servidor. Temos duas opções principais em JavaScript:

- **`fetch`** — nativo do navegador. Funciona, mas exige mais código para coisas comuns (transformar JSON, tratar erros, cancelar requisições).
- **Axios** — biblioteca popular. Embrulha o `fetch` e oferece:
  - configuração centralizada (`baseURL`);
  - **interceptors** (injetar token de autenticação automaticamente na Fase 8);
  - transformação automática de JSON;
  - tratamento uniforme de erros.

**Por que Axios?** Porque os **interceptors** nos permitirão adicionar o token JWT em todas as requisições com uma única configuração (Fase 8) — algo muito mais limpo que repetir o `fetch` em cada chamada.

Instale:

```bash
cd frontend
npm install axios
```

### O que são services?

Uma camada que **isola** as chamadas HTTP do resto da aplicação. As páginas/hooks não sabem se os dados vêm da API, de um arquivo ou de um mock — eles só chamam `categoriaService.listar()`. Se a URL mudar, só o service muda.

### O que são hooks customizados?

Hooks são funções que usam os hooks do React (`useState`, `useEffect`) para encapsular lógica reutilizável. Vamos criar `useCategorias` e `useLancamentos` que concentram: dados + carregando + erro + operações (criar/editar/excluir). Qualquer página pode usar com poucas linhas.

### O fluxo da requisição

```text
Componente (página)
      │
      ▼
hook (useCategorias)
      │
      ▼
service (categoriaService.listar)
      │
      ▼
api (axios, baseURL = NEXT_PUBLIC_API_URL)
      │  GET /api/categorias   (JSON + headers)
      ▼
Spring Boot (Controller → Service → Repository)
      │
      ▼
PostgreSQL
```

---

## Estrutura

Arquivos criados nesta fase:

```text
frontend/
├── .env.example                     ← NEXT_PUBLIC_API_URL
└── src/
    ├── services/
    │   ├── api.ts                   ← cliente Axios centralizado
    │   ├── categoriaService.ts
    │   └── lancamentoService.ts
    └── hooks/
        ├── useCategorias.ts
        └── useLancamentos.ts
```

## Passo a passo

### Passo 1 — Configurar a URL da API (variável de ambiente)

Crie **`frontend/.env.example`**:

```text
NEXT_PUBLIC_API_URL=http://localhost:8080/api
```

Copie para `.env` (este arquivo **não** vai para o Git — está no `.gitignore`):

```bash
cp .env.example .env
```

No Next.js, variáveis que começam com `NEXT_PUBLIC_` ficam disponíveis no código via `process.env.NEXT_PUBLIC_API_URL` (as `NEXT_PUBLIC_*` são as únicas visíveis no navegador).

> **Atenção:** ao alterar o `.env`, **reinicie** o servidor de desenvolvimento (`npm run dev`) — as variáveis são lidas na inicialização.

### Passo 2 — Criar o cliente Axios (api.ts)

**`frontend/src/services/api.ts`**:

```ts
import axios from 'axios';

const api = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL ?? 'http://localhost:8080/api'
});

api.interceptors.response.use(
  (response) => response,
  (error) => {
    const mensagem = error.response?.data?.message ?? 'Erro inesperado. Tente novamente.';
    return Promise.reject(new Error(mensagem));
  }
);

export default api;
```

- `baseURL` → evita repetir a URL em cada chamada (`api.get('/categorias')`);
- **Interceptor de resposta:** transforma qualquer erro em um `Error` com a mensagem que o Back-end enviou (o `GlobalExceptionHandler` da Fase 4 devolve `{ message: "..." }`). Assim, onde chamamos a API, capturamos `err.message` legível.

> Na Fase 8 adicionaremos aqui um **interceptor de requisição** para injetar o token JWT no header `Authorization`.

### Passo 3 — Criar o service de categorias

**`frontend/src/services/categoriaService.ts`**:

```ts
import api from './api';
import type { Categoria, TipoLancamento } from '../types/categoria';

export interface CategoriaInput {
  nome: string;
  tipo: TipoLancamento;
}

export const categoriaService = {
  async listar(): Promise<Categoria[]> {
    const { data } = await api.get<Categoria[]>('/categorias');
    return data;
  },

  async criar(input: CategoriaInput): Promise<Categoria> {
    const { data } = await api.post<Categoria>('/categorias', input);
    return data;
  },

  async atualizar(id: number, input: CategoriaInput): Promise<Categoria> {
    const { data } = await api.put<Categoria>(`/categorias/${id}`, input);
    return data;
  },

  async excluir(id: number): Promise<void> {
    await api.delete(`/categorias/${id}`);
  }
};
```

O Axios converte o objeto `input` em **JSON** automaticamente (header `Content-Type: application/json`) e transforma a resposta JSON em objeto JavaScript. Os tipos genéricos (`api.get<Categoria[]>`) garantem que o retorno seja tipado.

### Passo 4 — Criar o service de lançamentos

**`frontend/src/services/lancamentoService.ts`**:

```ts
import api from './api';
import type { Lancamento, TipoLancamento } from '../types/lancamento';

export interface LancamentoInput {
  descricao: string;
  valor: number;
  tipo: TipoLancamento;
  data: string;
  categoriaId: number;
}

export const lancamentoService = {
  async listar(): Promise<Lancamento[]> {
    const { data } = await api.get<Lancamento[]>('/lancamentos');
    return data;
  },

  async criar(input: LancamentoInput): Promise<Lancamento> {
    const { data } = await api.post<Lancamento>('/lancamentos', input);
    return data;
  },

  async atualizar(id: number, input: LancamentoInput): Promise<Lancamento> {
    const { data } = await api.put<Lancamento>(`/lancamentos/${id}`, input);
    return data;
  },

  async excluir(id: number): Promise<void> {
    await api.delete(`/lancamentos/${id}`);
  }
};
```

> O Back-end ainda exige `usuarioId` no corpo (Fase 5). Na Fase 8, ele virá do token de autenticação — o service acima ficará **sem** `usuarioId`.

### Passo 5 — Criar o hook de categorias

**`frontend/src/hooks/useCategorias.ts`**:

```ts
import { useCallback, useEffect, useState } from 'react';
import { categoriaService, type CategoriaInput } from '../services/categoriaService';
import type { Categoria } from '../types/categoria';

export function useCategorias() {
  const [categorias, setCategorias] = useState<Categoria[]>([]);
  const [carregando, setCarregando] = useState(true);
  const [erro, setErro] = useState<string | null>(null);

  const buscar = useCallback(async () => {
    setCarregando(true);
    setErro(null);
    try {
      const dados = await categoriaService.listar();
      setCategorias(dados);
    } catch (err) {
      setErro((err as Error).message);
    } finally {
      setCarregando(false);
    }
  }, []);

  useEffect(() => {
    buscar();
  }, [buscar]);

  async function criar(input: CategoriaInput) {
    const criada = await categoriaService.criar(input);
    setCategorias((atual) => [...atual, criada]);
  }

  async function atualizar(id: number, input: CategoriaInput) {
    const atualizada = await categoriaService.atualizar(id, input);
    setCategorias((atual) => atual.map((c) => (c.id === id ? atualizada : c)));
  }

  async function excluir(id: number) {
    await categoriaService.excluir(id);
    setCategorias((atual) => atual.filter((c) => c.id !== id));
  }

  return { categorias, carregando, erro, buscar, criar, atualizar, excluir };
}
```

Pontos-chave:

- `carregando` inicia como `true` e vira `false` no `finally` (funciona para sucesso e erro);
- `erro` guarda a mensagem amigável vinda do interceptor;
- `useEffect` dispara `buscar` quando o hook é montado;
- As operações **atualizam o estado após a resposta do servidor** — assim a interface mostra exatamente o que o banco gravou (o `id` real, por exemplo).

### Passo 6 — Criar o hook de lançamentos

**`frontend/src/hooks/useLancamentos.ts`**:

```ts
import { useCallback, useEffect, useState } from 'react';
import { lancamentoService, type LancamentoInput } from '../services/lancamentoService';
import type { Lancamento } from '../types/lancamento';

export function useLancamentos() {
  const [lancamentos, setLancamentos] = useState<Lancamento[]>([]);
  const [carregando, setCarregando] = useState(true);
  const [erro, setErro] = useState<string | null>(null);

  const buscar = useCallback(async () => {
    setCarregando(true);
    setErro(null);
    try {
      const dados = await lancamentoService.listar();
      setLancamentos(dados);
    } catch (err) {
      setErro((err as Error).message);
    } finally {
      setCarregando(false);
    }
  }, []);

  useEffect(() => {
    buscar();
  }, [buscar]);

  async function criar(input: LancamentoInput) {
    const criado = await lancamentoService.criar(input);
    setLancamentos((atual) => [criado, ...atual]);
  }

  async function atualizar(id: number, input: LancamentoInput) {
    const atualizado = await lancamentoService.atualizar(id, input);
    setLancamentos((atual) => atual.map((l) => (l.id === id ? atualizado : l)));
  }

  async function excluir(id: number) {
    await lancamentoService.excluir(id);
    setLancamentos((atual) => atual.filter((l) => l.id !== id));
  }

  return { lancamentos, carregando, erro, buscar, criar, atualizar, excluir };
}
```

### Passo 7 — Conectar a página de Categorias à API

Substitua o conteúdo de **`src/app/(app)/categorias/page.tsx`** (a UI da Fase 6 permanece, só os dados mudam):

```tsx
'use client';

import { useState } from 'react';
import { Modal } from '../../../components/Modal';
import { Loading } from '../../../components/Loading';
import { EmptyState } from '../../../components/EmptyState';
import { CategoriaForm } from '../../../components/CategoriaForm';
import { CategoriaTable } from '../../../components/CategoriaTable';
import { useCategorias } from '../../../hooks/useCategorias';
import type { Categoria } from '../../../types/categoria';

export default function Categorias() {
  const { categorias, carregando, erro, criar, atualizar, excluir } = useCategorias();
  const [modalAberta, setModalAberta] = useState(false);
  const [emEdicao, setEmEdicao] = useState<Categoria | null>(null);

  async function salvar(dados: { nome: string; tipo: 'RECEITA' | 'DESPESA' }) {
    try {
      if (emEdicao) {
        await atualizar(emEdicao.id, dados);
      } else {
        await criar(dados);
      }
      setModalAberta(false);
    } catch (err) {
      alert((err as Error).message);
    }
  }

  async function handleExcluir(categoria: Categoria) {
    if (confirm(`Excluir a categoria "${categoria.nome}"?`)) {
      try {
        await excluir(categoria.id);
      } catch (err) {
        alert((err as Error).message);
      }
    }
  }

  if (carregando) {
    return <Loading />;
  }

  if (erro) {
    return <EmptyState message={erro} />;
  }

  return (
    <div>
      <div className="page-header">
        <h1>Categorias</h1>
        <button onClick={() => { setEmEdicao(null); setModalAberta(true); }}>Nova categoria</button>
      </div>

      {categorias.length === 0 ? (
        <EmptyState message="Nenhuma categoria cadastrada." />
      ) : (
        <CategoriaTable categorias={categorias} onEdit={(c) => { setEmEdicao(c); setModalAberta(true); }} onDelete={handleExcluir} />
      )}

      {modalAberta && (
        <Modal
          title={emEdicao ? 'Editar categoria' : 'Nova categoria'}
          onClose={() => setModalAberta(false)}
        >
          <CategoriaForm initial={emEdicao ?? undefined} onSubmit={salvar} />
        </Modal>
      )}
    </div>
  );
}
```

Repare no **tratamento de estados**:

- `carregando` → mostra `<Loading />` enquanto a API responde;
- `erro` (falha ao carregar) → mostra a mensagem com `<EmptyState />`;
- erro em uma ação (criar/editar/excluir) → `alert` com a mensagem do Back-end;
- lista vazia → `EmptyState` ("Nenhuma categoria cadastrada.").

### Passo 8 — Conectar a página de Lançamentos à API

**`src/app/(app)/lancamentos/page.tsx`** — mesmo padrão. Enquanto não há autenticação, enviamos `usuarioId` fixo (usuário 1 do banco):

```tsx
'use client';

import { useState } from 'react';
import { Modal } from '../../../components/Modal';
import { Loading } from '../../../components/Loading';
import { EmptyState } from '../../../components/EmptyState';
import { LancamentoForm } from '../../../components/LancamentoForm';
import { LancamentoTable } from '../../../components/LancamentoTable';
import { useCategorias } from '../../../hooks/useCategorias';
import { useLancamentos } from '../../../hooks/useLancamentos';
import type { Lancamento } from '../../../types/lancamento';

const USUARIO_ATUAL = 1; // provisório: a Fase 8 removerá isso (usuário vem do token)

export default function Lancamentos() {
  const { categorias } = useCategorias();
  const { lancamentos, carregando, erro, criar, atualizar, excluir } = useLancamentos();
  const [modalAberta, setModalAberta] = useState(false);
  const [emEdicao, setEmEdicao] = useState<Lancamento | null>(null);

  async function salvar(dados: {
    descricao: string;
    valor: number;
    tipo: 'RECEITA' | 'DESPESA';
    data: string;
    categoriaId: number;
  }) {
    const payload = { ...dados, usuarioId: USUARIO_ATUAL };
    try {
      if (emEdicao) {
        await atualizar(emEdicao.id, payload);
      } else {
        await criar(payload);
      }
      setModalAberta(false);
    } catch (err) {
      alert((err as Error).message);
    }
  }

  async function handleExcluir(lancamento: Lancamento) {
    if (confirm(`Excluir o lançamento "${lancamento.descricao}"?`)) {
      try {
        await excluir(lancamento.id);
      } catch (err) {
        alert((err as Error).message);
      }
    }
  }

  if (carregando) return <Loading />;
  if (erro) return <EmptyState message={erro} />;

  return (
    <div>
      <div className="page-header">
        <h1>Lançamentos</h1>
        <button onClick={() => { setEmEdicao(null); setModalAberta(true); }}>Novo lançamento</button>
      </div>

      {lancamentos.length === 0 ? (
        <EmptyState message="Nenhum lançamento cadastrado." />
      ) : (
        <LancamentoTable lancamentos={lancamentos} onEdit={(l) => { setEmEdicao(l); setModalAberta(true); }} onDelete={handleExcluir} />
      )}

      {modalAberta && (
        <Modal
          title={emEdicao ? 'Editar lançamento' : 'Novo lançamento'}
          onClose={() => setModalAberta(false)}
        >
          <LancamentoForm
            categorias={categorias}
            initial={emEdicao ?? undefined}
            onSubmit={salvar}
          />
        </Modal>
      )}
    </div>
  );
}
```

As categorias agora vêm da API (via `useCategorias`) e alimentam o `select` do formulário.

## Como testar

1. **Back-end rodando:** `cd backend && ./mvnw spring-boot:run`;
2. **Front-end rodando:** `cd frontend && npm run dev`;
3. Abra `http://localhost:3000` e verifique:
   - A lista de **categorias** carrega com os inserts da Fase 3 (Salário, Alimentação...);
   - Criar/editar/excluir uma categoria **persiste** no banco (reinicie a página e veja que continua lá);
   - O formulário de **lançamento** mostra as categorias reais;
   - Desligue o Back-end e recarregue a página → deve aparecer a mensagem de erro amigável em vez de tela branca.

Confirme no banco após uma criação:

```sql
SELECT * FROM categoria ORDER BY id;
```

## Erros comuns

| Erro                                                          | Causa e solução                                                        |
| ------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `Access to XMLHttpRequest ... blocked by CORS policy`          | O `CorsConfig` da Fase 4 não está ativo ou a origem não é `localhost:3000`; reinicie o Back-end após criá-lo |
| `NEXT_PUBLIC_API_URL is undefined` / URL antiga               | `.env` criado após o `npm run dev` iniciar; reinicie o servidor         |
| `401 Unauthorized`                                            | Você já adicionou o Spring Security; espere a Fase 8 ou remova a dependência |
| `409` ao excluir categoria                                    | Categoria possui lançamentos (RESTRICT da Fase 3) — comportamento correto |
| Tela travada em "Carregando..."                               | Back-end fora do ar ou `CorsConfig` ausente; confira o console do navegador |
| `Failed to fetch` / `Network Error`                           | Back-end não está rodando em `localhost:8080`                           |
| `valor` vem como string e não soma                            | O JSON numérico vira número automaticamente; se veio string, verifique o envio (`Number(valor)` no form) |

## Boas práticas

- **Centralize a URL** em `NEXT_PUBLIC_API_URL` (nunca hardcode);
- Separe **client (api.ts)**, **services** e **hooks** — cada um com uma responsabilidade;
- Trate **loading**, **erro** e **lista vazia** em toda página que busca dados;
- Depois de criar/editar/excluir, **atualize o estado com a resposta do servidor** (não recarregue a página);
- Use o **interceptor** para padronizar mensagens de erro;
- Não mostre detalhes técnicos de erro ao usuário — apenas a mensagem amigável;
- Commite o `.env.example`, **nunca** o `.env`.

## Critérios de conclusão

Ao finalizar esta fase, eu devo conseguir:

- [ ] Explicar a diferença entre `fetch` e Axios e por que usamos Axios;
- [ ] Explicar o papel de `api.ts`, `services` e `hooks`;
- [ ] Criar um service para cada recurso (categoria, lançamento);
- [ ] Explicar como o interceptor padroniza erros;
- [ ] Explicar o que é `baseURL` e como o `NEXT_PUBLIC_API_URL` é lido;
- [ ] Criar um hook com estado `carregando`, `erro` e dados;
- [ ] Explicar por que o estado é atualizado com a resposta do servidor;
- [ ] Executar as 4 operações (GET/POST/PUT/DELETE) pela interface;
- [ ] Diagnosticar um erro de CORS.

## Checklist

- [ ] `axios` instalado;
- [ ] `frontend/.env` com `NEXT_PUBLIC_API_URL` criado;
- [ ] `services/api.ts` com interceptor criado;
- [ ] `categoriaService.ts` e `lancamentoService.ts` criados;
- [ ] `useCategorias.ts` e `useLancamentos.ts` criados;
- [ ] Página de Categorias usando a API;
- [ ] Página de Lançamentos usando a API (com `usuarioId` provisório);
- [ ] Loading, erro e empty state funcionando;
- [ ] Dados persistem no banco após criar/editar/excluir;
- [ ] Checklist marcado no `PROGRESSO.md`.

---

**Próxima fase:** [08-autenticacao.md](08-autenticacao.md) — vamos proteger o sistema com cadastro, login, JWT e Spring Security.

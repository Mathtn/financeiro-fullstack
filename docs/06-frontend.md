# Fase 6 — Front-end

> **Objetivo:** criar a interface do sistema com **Next.js + TypeScript**: estrutura de pastas, componentes reutilizáveis (layout, tabelas, formulários, modal), páginas e organização do código — usando dados de exemplo até conectarmos na API (Fase 7).

---

## Objetivo

Nesta fase construímos a **estrutura visual** do sistema. O foco é aprender a **componentizar** a interface, gerenciar **estado local** e organizar o código de forma profissional. Ainda não vamos falar com o Back-end: usaremos dados de exemplo. Isso separa duas preocupações — construir a tela e buscar dados — e torna a Fase 7 (integração) muito mais simples.

## O que vamos aprender

- Criar um projeto com **Next.js** (o framework React mais usado) e TypeScript;
- Entender o **App Router**: rotas criadas por pastas, layouts e a diretiva `'use client'`;
- Organizar o código em **componentes, páginas, layouts, types e utils**;
- Criar componentes reutilizáveis: `Modal`, `Loading`, `EmptyState`, `Card`, tabelas e formulários;
- Gerenciar **estado** com `useState` e atualizar listas de forma imutável;
- Tipar componentes e dados com **TypeScript**;
- Navegar entre páginas com o componente `Link` do Next.js;
- Lidar com **responsividade** e organização de CSS.

## Pré-requisitos

- Fase 2 (projeto Next.js criado em `frontend/`);
- Entender os dados da API (Fase 4/5): `Categoria` e `Lancamento`;
- Noções básicas de JavaScript (funções, objetos, arrays) e de HTML/CSS.

## Conceitos

### O que é React?

React é uma biblioteca JavaScript para construir interfaces a partir de **componentes**. Um componente é uma função que recebe **props** (dados de entrada) e devolve HTML (JSX). O React atualiza a tela automaticamente quando o **estado** muda.

### O que é Next.js?

**Next.js** é um framework construído sobre o React que já resolve coisas que o React puro deixa por nossa conta:

- **Roteamento** por pastas (App Router);
- **Layouts** reutilizáveis entre páginas;
- Build otimizado para produção;
- Servidor de desenvolvimento com recarga instantânea.

Neste projeto usamos o **App Router** (padrão atual do Next.js), no qual **cada pasta vira uma rota** e o código da interface fica em `src/app/`.

### Como funcionam as rotas no Next.js (App Router)

```text
src/app/page.tsx                    →  /          (Dashboard)
src/app/lancamentos/page.tsx        →  /lancamentos
src/app/categorias/page.tsx         →  /categorias
src/app/(app)/layout.tsx            →  layout (sem URL) que envolve essas rotas
```

- Cada `page.tsx` é uma **página**;
- Um `layout.tsx` é um **contêiner** que envolve as páginas filhas (ex.: sidebar + header que ficam em todas as telas);
- **Route groups** são pastas entre parênteses — `(app)` não aparece na URL, serve apenas para **organizar** e aplicar um layout comum.

### O que é `'use client'`?

No Next.js, a maioria dos componentes roda no **servidor** por padrão. Quando um componente precisa de `useState`, `useEffect` ou eventos (como nossos formulários e tabelas), adicionamos **`'use client'`** no topo do arquivo — isso o marca como **componente cliente** (roda no navegador).

### Componentes, props e estado

- **Componente:** função que devolve JSX. Ex.: `<CategoriaTable />`;
- **Props:** dados que o pai passa para o filho (como argumentos);
- **Estado (`useState`):** dados que o componente guarda e que, quando mudam, redesenham a tela.

Regra de ouro: **quem possui o estado é quem decide como alterá-lo**. O componente pai guarda a lista de categorias; o filho (tabela) só recebe a lista e os callbacks.

### O que é TypeScript?

TypeScript adiciona **tipos** ao JavaScript. Se a API devolver `Categoria`, o TS garante que o código só use os campos existentes — erros são encontrados na digitação, antes de rodar.

### JSX

JSX é a sintaxe parecida com HTML que o React usa. Expressões vão entre chaves `{}`; atributos usam camelCase (`onClick`).

---

## Estrutura

Estrutura de pastas do Front-end:

```text
frontend/src/
├── app/
│   ├── layout.tsx                    ← layout global (html/body)
│   └── (app)/
│       ├── layout.tsx                ← layout do app (sidebar + header)
│       ├── page.tsx                  ← Dashboard ("/")
│       ├── lancamentos/
│       │   └── page.tsx              ← "/lancamentos"
│       └── categorias/
│           └── page.tsx              ← "/categorias"
├── components/                       ← componentes reutilizáveis
│   ├── Header.tsx / Header.css
│   ├── Sidebar.tsx / Sidebar.css
│   ├── Card.tsx / Card.css
│   ├── Modal.tsx / Modal.css
│   ├── Loading.tsx / Loading.css
│   ├── EmptyState.tsx / EmptyState.css
│   ├── CategoriaTable.tsx / CategoriaTable.css
│   ├── CategoriaForm.tsx / CategoriaForm.css
│   ├── LancamentoTable.tsx / LancamentoTable.css
│   └── LancamentoForm.tsx / LancamentoForm.css
├── types/
│   ├── categoria.ts                  ← tipos da API (Categoria)
│   └── lancamento.ts                 ← tipos da API (Lancamento)
├── utils/
│   └── format.ts                     ← formatar moeda e data
└── styles/
    └── global.css                    ← estilos base
```

> `services/`, `hooks/` e `context/` serão criados nas Fases 7 e 8.

## Passo a passo

### Passo 1 — Conferir o projeto criado na Fase 2

O `create-next-app` (Fase 2) já deixou pronto o esqueleto. Limpe os arquivos de exemplo:

```bash
cd frontend
rm -f src/app/page.module.css
```

> Os arquivos gerados (`src/app/layout.tsx`, `src/app/globals.css`, `src/app/page.tsx`) serão reescritos. Vamos usar um CSS global próprio em `src/styles/global.css`, então depois da limpeza você pode remover o `globals.css` gerado.

> **Como limpar de vez:** apague o conteúdo de `src/app/page.tsx` (página inicial de exemplo) — vamos substituí-lo pelo Dashboard.

### Passo 2 — Criar o layout global

O `layout.tsx` da raiz define a estrutura **comum a todas as páginas** (a tag `<html>` e o `<body>`).

**`src/app/layout.tsx`**:

```tsx
import type { Metadata } from 'next';
import '../styles/global.css';

export const metadata: Metadata = {
  title: 'Sistema de Gestão Financeira',
  description: 'Controle suas receitas e despesas'
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="pt-BR">
      <body>{children}</body>
    </html>
  );
}
```

O `children` é cada página renderizada pelo Next.js. O `metadata` alimenta o título e a descrição do navegador.

### Passo 3 — Criar os tipos TypeScript

Esses tipos espelham os DTOs do Back-end (Fase 5). Em **`src/types/categoria.ts`**:

```ts
export type TipoLancamento = 'RECEITA' | 'DESPESA';

export interface Categoria {
  id: number;
  nome: string;
  tipo: TipoLancamento;
}
```

Em **`src/types/lancamento.ts`**:

```ts
import type { TipoLancamento } from './categoria';

export interface Lancamento {
  id: number;
  descricao: string;
  valor: number;
  tipo: TipoLancamento;
  data: string; // formato yyyy-MM-dd (ISO)
  usuarioId: number;
  categoriaId: number;
  categoriaNome: string;
  createdAt: string;
}
```

### Passo 4 — Criar utilitários de formatação

Em **`src/utils/format.ts`**:

```ts
export function formatCurrency(valor: number): string {
  return new Intl.NumberFormat('pt-BR', {
    style: 'currency',
    currency: 'BRL'
  }).format(valor);
}

export function formatDate(data: string): string {
  const [ano, mes, dia] = data.split('-');
  return `${dia}/${mes}/${ano}`;
}
```

### Passo 5 — Criar os componentes de estrutura (Header e Sidebar)

**`src/components/Header.tsx`**:

```tsx
import './Header.css';

export function Header() {
  return (
    <header className="header">
      <h2>Sistema de Gestão Financeira</h2>
    </header>
  );
}
```

**`src/components/Sidebar.tsx`** — usa `Link` (do Next.js) e `usePathname` para destacar a rota atual:

```tsx
'use client';

import Link from 'next/link';
import { usePathname } from 'next/navigation';
import './Sidebar.css';

const links = [
  { href: '/', label: 'Dashboard' },
  { href: '/lancamentos', label: 'Lançamentos' },
  { href: '/categorias', label: 'Categorias' }
];

export function Sidebar() {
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
    </aside>
  );
}
```

- `Link` navega **sem recarregar a página** (navegação client-side);
- `usePathname()` devolve a rota atual — usamos para marcar o link ativo.

### Passo 6 — Criar os componentes genéricos

**`src/components/Modal.tsx`** (janela de diálogo):

```tsx
import type { ReactNode } from 'react';
import './Modal.css';

interface ModalProps {
  title: string;
  onClose: () => void;
  children: ReactNode;
}

export function Modal({ title, onClose, children }: ModalProps) {
  return (
    <div className="modal-overlay" onClick={onClose}>
      <div className="modal" onClick={(event) => event.stopPropagation()}>
        <div className="modal-header">
          <h2>{title}</h2>
          <button className="modal-close" onClick={onClose}>×</button>
        </div>
        <div className="modal-body">{children}</div>
      </div>
    </div>
  );
}
```

O clique no fundo escuro (overlay) fecha o modal; `stopPropagation()` evita que o clique dentro do modal também feche.

**`src/components/Loading.tsx`**:

```tsx
import './Loading.css';

export function Loading() {
  return (
    <div className="loading">
      <span className="spinner" aria-hidden="true" />
      <p>Carregando...</p>
    </div>
  );
}
```

**`src/components/EmptyState.tsx`**:

```tsx
import './EmptyState.css';

interface EmptyStateProps {
  message: string;
}

export function EmptyState({ message }: EmptyStateProps) {
  return (
    <div className="empty-state">
      <p>{message}</p>
    </div>
  );
}
```

**`src/components/Card.tsx`**:

```tsx
import './Card.css';

interface CardProps {
  title: string;
  value: string;
  variant?: 'receita' | 'despesa' | 'saldo';
}

export function Card({ title, value, variant }: CardProps) {
  return (
    <div className={`card ${variant ?? ''}`}>
      <span className="card-title">{title}</span>
      <strong className="card-value">{value}</strong>
    </div>
  );
}
```

### Passo 7 — Criar a tabela de categorias

**`src/components/CategoriaTable.tsx`**:

```tsx
import type { Categoria } from '../types/categoria';
import './CategoriaTable.css';

interface CategoriaTableProps {
  categorias: Categoria[];
  onEdit: (categoria: Categoria) => void;
  onDelete: (categoria: Categoria) => void;
}

export function CategoriaTable({ categorias, onEdit, onDelete }: CategoriaTableProps) {
  return (
    <table className="table">
      <thead>
        <tr>
          <th>ID</th>
          <th>Nome</th>
          <th>Tipo</th>
          <th>Ações</th>
        </tr>
      </thead>
      <tbody>
        {categorias.map((categoria) => (
          <tr key={categoria.id}>
            <td>{categoria.id}</td>
            <td>{categoria.nome}</td>
            <td>{categoria.tipo}</td>
            <td>
              <button onClick={() => onEdit(categoria)}>Editar</button>
              <button onClick={() => onDelete(categoria)}>Excluir</button>
            </td>
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

Repare que a tabela **não guarda dados** — ela só recebe via props e avisa o pai pelos callbacks `onEdit`/`onDelete`. Isso mantém o componente simples e reutilizável.

### Passo 8 — Criar o formulário de categoria

**`src/components/CategoriaForm.tsx`**:

```tsx
'use client';

import { useState, type FormEvent } from 'react';
import type { Categoria, TipoLancamento } from '../types/categoria';
import './CategoriaForm.css';

interface CategoriaFormProps {
  initial?: Categoria;
  onSubmit: (dados: { nome: string; tipo: TipoLancamento }) => void;
}

export function CategoriaForm({ initial, onSubmit }: CategoriaFormProps) {
  const [nome, setNome] = useState(initial?.nome ?? '');
  const [tipo, setTipo] = useState<TipoLancamento>(initial?.tipo ?? 'DESPESA');

  function handleSubmit(event: FormEvent) {
    event.preventDefault();
    onSubmit({ nome, tipo });
  }

  return (
    <form className="form" onSubmit={handleSubmit}>
      <div className="field">
        <label htmlFor="nome">Nome</label>
        <input
          id="nome"
          value={nome}
          onChange={(event) => setNome(event.target.value)}
          required
        />
      </div>

      <div className="field">
        <label htmlFor="tipo">Tipo</label>
        <select
          id="tipo"
          value={tipo}
          onChange={(event) => setTipo(event.target.value as TipoLancamento)}
        >
          <option value="RECEITA">Receita</option>
          <option value="DESPESA">Despesa</option>
        </select>
      </div>

      <button type="submit">{initial ? 'Salvar' : 'Criar'}</button>
    </form>
  );
}
```

O formulário é **controlado**: o valor de cada campo vem do estado (`value={nome}`) e muda via `onChange`. `initial` serve para **editar** (pré-preenche) — se não vier, é criação.

### Passo 9 — Criar a página de Categorias (estado local + dados de exemplo)

Cada página do App Router é um arquivo `page.tsx` dentro da pasta da rota.

**`src/app/(app)/categorias/page.tsx`**:

```tsx
'use client';

import { useState } from 'react';
import { Modal } from '../../../components/Modal';
import { EmptyState } from '../../../components/EmptyState';
import { CategoriaForm } from '../../../components/CategoriaForm';
import { CategoriaTable } from '../../../components/CategoriaTable';
import type { Categoria, TipoLancamento } from '../../../types/categoria';

const CATEGORIAS_INICIAIS: Categoria[] = [
  { id: 1, nome: 'Salário', tipo: 'RECEITA' },
  { id: 2, nome: 'Alimentação', tipo: 'DESPESA' },
  { id: 3, nome: 'Transporte', tipo: 'DESPESA' }
];

export default function Categorias() {
  const [categorias, setCategorias] = useState<Categoria[]>(CATEGORIAS_INICIAIS);
  const [modalAberta, setModalAberta] = useState(false);
  const [emEdicao, setEmEdicao] = useState<Categoria | null>(null);

  function abrirCriacao() {
    setEmEdicao(null);
    setModalAberta(true);
  }

  function abrirEdicao(categoria: Categoria) {
    setEmEdicao(categoria);
    setModalAberta(true);
  }

  function salvar(dados: { nome: string; tipo: TipoLancamento }) {
    if (emEdicao) {
      setCategorias((atual) =>
        atual.map((c) => (c.id === emEdicao.id ? { ...c, ...dados } : c))
      );
    } else {
      setCategorias((atual) => [...atual, { id: Date.now(), ...dados }]);
    }
    setModalAberta(false);
  }

  function excluir(categoria: Categoria) {
    setCategorias((atual) => atual.filter((c) => c.id !== categoria.id));
  }

  return (
    <div>
      <div className="page-header">
        <h1>Categorias</h1>
        <button onClick={abrirCriacao}>Nova categoria</button>
      </div>

      {categorias.length === 0 ? (
        <EmptyState message="Nenhuma categoria cadastrada." />
      ) : (
        <CategoriaTable categorias={categorias} onEdit={abrirEdicao} onDelete={excluir} />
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

Os três estados controlam a tela:

- `categorias` → a lista exibida;
- `modalAberta` → mostra/oculta o modal;
- `emEdicao` → quando `null`, é criação; quando preenchido, é edição.

As atualizações usam **imutabilidade**: em vez de alterar o array, criamos um novo (`map`, `filter`, `...atual`). É assim que o React detecta mudanças.

### Passo 10 — Criar formulário e tabela de lançamentos

**`src/components/LancamentoForm.tsx`**:

```tsx
'use client';

import { useState, type FormEvent } from 'react';
import type { Categoria } from '../types/categoria';
import type { Lancamento, TipoLancamento } from '../types/lancamento';
import './LancamentoForm.css';

interface LancamentoFormProps {
  categorias: Categoria[];
  initial?: Lancamento;
  onSubmit: (dados: {
    descricao: string;
    valor: number;
    tipo: TipoLancamento;
    data: string;
    categoriaId: number;
  }) => void;
}

export function LancamentoForm({ categorias, initial, onSubmit }: LancamentoFormProps) {
  const [descricao, setDescricao] = useState(initial?.descricao ?? '');
  const [valor, setValor] = useState(initial ? String(initial.valor) : '');
  const [tipo, setTipo] = useState<TipoLancamento>(initial?.tipo ?? 'DESPESA');
  const [data, setData] = useState(initial?.data ?? new Date().toISOString().slice(0, 10));
  const [categoriaId, setCategoriaId] = useState(initial?.categoriaId ?? 0);

  const categoriasFiltradas = categorias.filter((c) => c.tipo === tipo);

  function handleSubmit(event: FormEvent) {
    event.preventDefault();
    onSubmit({
      descricao,
      valor: Number(valor),
      tipo,
      data,
      categoriaId
    });
  }

  return (
    <form className="form" onSubmit={handleSubmit}>
      <div className="field">
        <label htmlFor="descricao">Descrição</label>
        <input
          id="descricao"
          value={descricao}
          onChange={(event) => setDescricao(event.target.value)}
          required
        />
      </div>

      <div className="field">
        <label htmlFor="valor">Valor</label>
        <input
          id="valor"
          type="number"
          step="0.01"
          min="0.01"
          value={valor}
          onChange={(event) => setValor(event.target.value)}
          required
        />
      </div>

      <div className="field">
        <label htmlFor="tipo">Tipo</label>
        <select
          id="tipo"
          value={tipo}
          onChange={(event) => setTipo(event.target.value as TipoLancamento)}
        >
          <option value="RECEITA">Receita</option>
          <option value="DESPESA">Despesa</option>
        </select>
      </div>

      <div className="field">
        <label htmlFor="data">Data</label>
        <input
          id="data"
          type="date"
          value={data}
          onChange={(event) => setData(event.target.value)}
          required
        />
      </div>

      <div className="field">
        <label htmlFor="categoriaId">Categoria</label>
        <select
          id="categoriaId"
          value={categoriaId}
          onChange={(event) => setCategoriaId(Number(event.target.value))}
          required
        >
          <option value={0} disabled>Selecione...</option>
          {categoriasFiltradas.map((c) => (
            <option key={c.id} value={c.id}>{c.nome}</option>
          ))}
        </select>
      </div>

      <button type="submit">{initial ? 'Salvar' : 'Criar'}</button>
    </form>
  );
}
```

> **Detalhe importante:** quando o tipo muda de `DESPESA` para `RECEITA`, a lista de categorias é **filtrada** (`categoriasFiltradas`), mostrando só categorias compatíveis. Isso é um reflexo da regra de negócio "categoria compatível" (Fase 9) já na interface.

**`src/components/LancamentoTable.tsx`**:

```tsx
import type { Lancamento } from '../types/lancamento';
import { formatCurrency, formatDate } from '../utils/format';
import './LancamentoTable.css';

interface LancamentoTableProps {
  lancamentos: Lancamento[];
  onEdit: (lancamento: Lancamento) => void;
  onDelete: (lancamento: Lancamento) => void;
}

export function LancamentoTable({ lancamentos, onEdit, onDelete }: LancamentoTableProps) {
  return (
    <table className="table">
      <thead>
        <tr>
          <th>Data</th>
          <th>Descrição</th>
          <th>Categoria</th>
          <th>Tipo</th>
          <th>Valor</th>
          <th>Ações</th>
        </tr>
      </thead>
      <tbody>
        {lancamentos.map((lancamento) => (
          <tr key={lancamento.id}>
            <td>{formatDate(lancamento.data)}</td>
            <td>{lancamento.descricao}</td>
            <td>{lancamento.categoriaNome}</td>
            <td>{lancamento.tipo}</td>
            <td className={lancamento.tipo === 'RECEITA' ? 'valor-receita' : 'valor-despesa'}>
              {formatCurrency(lancamento.valor)}
            </td>
            <td>
              <button onClick={() => onEdit(lancamento)}>Editar</button>
              <button onClick={() => onDelete(lancamento)}>Excluir</button>
            </td>
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

### Passo 11 — Criar a página de Lançamentos

**`src/app/(app)/lancamentos/page.tsx`** (mesmo padrão da página de Categorias, com dados de exemplo):

```tsx
'use client';

import { useState } from 'react';
import { Modal } from '../../../components/Modal';
import { EmptyState } from '../../../components/EmptyState';
import { LancamentoForm } from '../../../components/LancamentoForm';
import { LancamentoTable } from '../../../components/LancamentoTable';
import type { Categoria } from '../../../types/categoria';
import type { Lancamento } from '../../../types/lancamento';

const CATEGORIAS_EXEMPLO: Categoria[] = [
  { id: 1, nome: 'Salário', tipo: 'RECEITA' },
  { id: 4, nome: 'Alimentação', tipo: 'DESPESA' }
];

const LANCAMENTOS_EXEMPLO: Lancamento[] = [
  {
    id: 1,
    descricao: 'Salário',
    valor: 3000,
    tipo: 'RECEITA',
    data: '2026-01-05',
    usuarioId: 1,
    categoriaId: 1,
    categoriaNome: 'Salário',
    createdAt: '2026-01-05T10:00:00'
  },
  {
    id: 2,
    descricao: 'Mercado',
    valor: 350,
    tipo: 'DESPESA',
    data: '2026-01-08',
    usuarioId: 1,
    categoriaId: 4,
    categoriaNome: 'Alimentação',
    createdAt: '2026-01-08T18:30:00'
  }
];

export default function Lancamentos() {
  const [lancamentos, setLancamentos] = useState<Lancamento[]>(LANCAMENTOS_EXEMPLO);
  const [modalAberta, setModalAberta] = useState(false);
  const [emEdicao, setEmEdicao] = useState<Lancamento | null>(null);

  function salvar(dados: {
    descricao: string;
    valor: number;
    tipo: 'RECEITA' | 'DESPESA';
    data: string;
    categoriaId: number;
  }) {
    const categoria = CATEGORIAS_EXEMPLO.find((c) => c.id === dados.categoriaId);

    if (emEdicao) {
      setLancamentos((atual) =>
        atual.map((l) =>
          l.id === emEdicao.id
            ? { ...l, ...dados, categoriaNome: categoria?.nome ?? '' }
            : l
        )
      );
    } else {
      setLancamentos((atual) => [
        ...atual,
        {
          id: Date.now(),
          ...dados,
          usuarioId: 1,
          categoriaNome: categoria?.nome ?? '',
          createdAt: new Date().toISOString()
        }
      ]);
    }
    setModalAberta(false);
  }

  function excluir(lancamento: Lancamento) {
    setLancamentos((atual) => atual.filter((l) => l.id !== lancamento.id));
  }

  return (
    <div>
      <div className="page-header">
        <h1>Lançamentos</h1>
        <button onClick={() => { setEmEdicao(null); setModalAberta(true); }}>Novo lançamento</button>
      </div>

      {lancamentos.length === 0 ? (
        <EmptyState message="Nenhum lançamento cadastrado." />
      ) : (
        <LancamentoTable
          lancamentos={lancamentos}
          onEdit={(l) => { setEmEdicao(l); setModalAberta(true); }}
          onDelete={excluir}
        />
      )}

      {modalAberta && (
        <Modal
          title={emEdicao ? 'Editar lançamento' : 'Novo lançamento'}
          onClose={() => setModalAberta(false)}
        >
          <LancamentoForm
            categorias={CATEGORIAS_EXEMPLO}
            initial={emEdicao ?? undefined}
            onSubmit={salvar}
          />
        </Modal>
      )}
    </div>
  );
}
```

### Passo 12 — Criar o layout do app (sidebar + header)

Um `layout.tsx` no grupo `(app)` envolve **todas** as rotas de dentro dele — é aqui que colocamos a sidebar e o header que devem aparecer em todas as telas do sistema.

**`src/app/(app)/layout.tsx`**:

```tsx
import { Sidebar } from '../../components/Sidebar';
import { Header } from '../../components/Header';

export default function AppLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="app">
      <Sidebar />
      <div className="main">
        <Header />
        <main className="content">{children}</main>
      </div>
    </div>
  );
}
```

> O `(app)` entre parênteses é um **route group**: não vira URL, só organiza as rotas que compartilham esse layout. As rotas continuam `/`, `/lancamentos` e `/categorias`.

### Passo 13 — Criar a página Dashboard (versão inicial)

A versão completa do Dashboard é a **Fase 10**. Aqui criamos apenas o esqueleto com `Card`s e dados de exemplo.

**`src/app/(app)/page.tsx`**:

```tsx
import { Card } from '../../components/Card';
import { formatCurrency } from '../../utils/format';

export default function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <div className="cards">
        <Card title="Saldo" value={formatCurrency(2000)} variant="saldo" />
        <Card title="Receitas" value={formatCurrency(3000)} variant="receita" />
        <Card title="Despesas" value={formatCurrency(1000)} variant="despesa" />
      </div>
    </div>
  );
}
```

Esta página não usa `'use client'` — ela não tem estado, então pode ser renderizada no servidor.

### Passo 14 — Criar os estilos

Crie **`src/styles/global.css`** com os estilos base do projeto (o `layout.tsx` já o importa):

```css
:root {
  --primary: #2563eb;
  --success: #16a34a;
  --danger: #dc2626;
  --bg: #f1f5f9;
  --card-bg: #ffffff;
  --text: #0f172a;
  --muted: #64748b;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: system-ui, -apple-system, sans-serif;
  background: var(--bg);
  color: var(--text);
}

.app {
  display: flex;
  min-height: 100vh;
}

.main {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.content {
  padding: 2rem;
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
}

.table {
  width: 100%;
  border-collapse: collapse;
  background: var(--card-bg);
  border-radius: 8px;
  overflow: hidden;
}

.table th,
.table td {
  padding: 0.75rem 1rem;
  text-align: left;
  border-bottom: 1px solid #e2e8f0;
}

.valor-receita { color: var(--success); }
.valor-despesa { color: var(--danger); }

button {
  background: var(--primary);
  color: #fff;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  cursor: pointer;
}

button:hover {
  filter: brightness(1.1);
}

.field {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  margin-bottom: 1rem;
}

.field input,
.field select {
  padding: 0.5rem;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
}

/* Responsividade: telas pequenas */
@media (max-width: 768px) {
  .app { flex-direction: column; }
  .content { padding: 1rem; }
  .page-header { flex-direction: column; align-items: flex-start; gap: 0.5rem; }
}
```

E um CSS por componente, como exemplo — **`src/components/Modal.css`**:

```css
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
}

.modal {
  background: #fff;
  border-radius: 8px;
  padding: 1.5rem;
  width: min(90vw, 420px);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}
```

Os demais componentes (`Sidebar`, `Header`, `Card`, `Loading`, `EmptyState`, tabelas, formulários) seguem o mesmo padrão: um arquivo `.css` com o mesmo nome, usando as variáveis de cor do CSS global.

## Como testar

Rode o Front-end:

```bash
cd frontend
npm run dev
```

Abra `http://localhost:3000` e teste:

1. **Navegação:** clique em Dashboard, Lançamentos e Categorias no menu lateral (a URL muda, a página não recarrega);
2. **Categorias:** crie, edite e exclua categorias (os dados são de exemplo — recarregar a página volta ao estado inicial);
3. **Lançamentos:** crie um lançamento e observe o valor formatado em R$;
4. **Filtro:** no formulário, mude o tipo para ver a lista de categorias mudar;
5. **Responsividade:** diminua a janela e observe o menu e o conteúdo se ajustarem;
6. **Rotas diretas:** acesse `http://localhost:3000/categorias` direto na barra de endereço — o Next.js resolve a rota pela pasta.

> Como ainda não há Back-end conectado, tudo funciona apenas em memória. Na Fase 7 os dados virão da API.

## Erros comuns

| Erro                                              | Causa e solução                                              |
| ------------------------------------------------- | ------------------------------------------------------------ |
| `useState can only be used in a Client Component` | Falta `'use client'` no topo do arquivo que usa hooks        |
| `ReferenceError: window is not defined`           | Código de navegador rodando no servidor; adicione `'use client'` no componente |
| `Property 'nome' does not exist on type 'never'`  | TypeScript inferindo tipo errado; declare o tipo (`useState<Categoria[]>([])`) |
| Página não encontrada (404)                       | O arquivo não está em `pasta-da-rota/page.tsx`               |
| `Failed to compile` com erro de import            | Caminho relativo errado; confira `../../`/`../../../` ou use o alias `@/components/...` |
| Botão dentro do form enviando página              | Falta `event.preventDefault()` no `handleSubmit`             |
| Modal fecha ao clicar dentro                      | Falta `stopPropagation()` no `onClick` do conteúdo           |
| `key` duplicada na lista                          | O `key` precisa ser único — use o `id`, nunca o índice       |

## Boas práticas

- **Componentes pequenos e reutilizáveis** — um componente, uma responsabilidade;
- **Estado no lugar certo** — páginas guardam dados; componentes de exibição só recebem props;
- **Imutabilidade** — sempre crie novos arrays/objetos com `map`, `filter`, `...spread`;
- **Tipos espelhando a API** — mantenha `types/` igual aos DTOs do Back-end;
- **Separar apresentação e dados** — os componentes não sabem de onde os dados vêm (facilita a Fase 7);
- Use `'use client'` **apenas** onde houver estado/eventos; o resto pode ser server component;
- Nomes claros em português para as funções de interação (`salvar`, `excluir`);
- Use `key={id}` nas listas para o React renderizar com eficiência.

## Critérios de conclusão

Ao finalizar esta fase, eu devo conseguir:

- [ ] Explicar o que é um componente, props e estado;
- [ ] Explicar como o App Router cria rotas por pastas e o que é um route group;
- [ ] Explicar quando usar `'use client'`;
- [ ] Explicar por que separamos `components`, `app`, `types` e `utils`;
- [ ] Criar um componente controlado de formulário;
- [ ] Explicar a diferença entre componente de apresentação e página que guarda estado;
- [ ] Usar `useState` para criar, editar e excluir itens de uma lista;
- [ ] Tipar dados e props com TypeScript;
- [ ] Navegar entre páginas com `Link` e destacar a rota ativa com `usePathname`;
- [ ] Explicar o motivo do `event.preventDefault()` em formulários.

## Checklist

- [ ] Projeto Next.js criado e limpo dos exemplos;
- [ ] `src/app/layout.tsx` (layout global) configurado;
- [ ] Tipos (`categoria.ts`, `lancamento.ts`) criados;
- [ ] `utils/format.ts` criado;
- [ ] Componentes de estrutura (Header, Sidebar) criados;
- [ ] Componentes genéricos (Modal, Loading, EmptyState, Card) criados;
- [ ] Formulários e tabelas de Categoria e Lançamento criados;
- [ ] Layout `(app)` e páginas Dashboard, Lançamentos e Categorias criados;
- [ ] Navegação funcionando em `http://localhost:3000`;
- [ ] CSS global criado com responsividade;
- [ ] Aplicação roda sem erros;
- [ ] Checklist marcado no `PROGRESSO.md`.

---

**Próxima fase:** [07-integracao.md](07-integracao.md) — vamos conectar o Next.js à API Spring Boot.
